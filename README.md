# AI Gateway Demo

Credit-metered, multi-modal AI API gateway running on Cloudflare Workers, Durable Objects, and D1 with hexagonal (ports-and-adapters) architecture.

Live Demo: [ai-gateway-demo.hawkeye-xb.com](https://ai-gateway-demo.hawkeye-xb.com) · License: [MIT](./LICENSE)

Sits in front of multiple upstream model providers (Chat, Vision, synchronous ASR, and real-time WebSocket streaming ASR), verifies caller identity, enforces per-user rate limits, holds and settles prepaid integer credits via a per-user Durable Object ledger, processes HMAC-verified payment and refund webhooks idempotently, and records full COGS vs. charged-credit audit trails in D1.

---

## Why

Any platform that proxies or resells AI model invocations — whether an OpenRouter-style API gateway or an AI application metering prepaid credits — has to solve the same set of distributed-systems and billing hazards:

1. **Variable and streaming cost**: final token counts or streamed audio durations are unknown when a request begins. Charging after completion allows near-zero accounts to overrun balances across parallel calls; charging a flat upfront fee overbills users.
2. **Asymmetric pricing and floating-point drift**: output tokens routinely cost 4x input tokens, audio bills by duration, and IEEE-754 float accumulation introduces rounding errors in financial balances.
3. **Serverless state eviction**: on edge runtimes, an in-memory counter or hold map disappears whenever a Worker isolate or Durable Object is evicted mid-stream.
4. **Webhook retry hazards**: naive "claim event ID, then credit balance" webhook handlers silently lose customer purchases if the ledger write fails transiently before completion.

This repository isolates solutions to all four problems into a small, dependency-inverted TypeScript codebase running entirely on serverless free tiers (zero fixed monthly infrastructure cost beyond upstream model usage). It is designed as an auditable reference implementation you can read end to end, fork, and adapt.

---

## Supported Modalities & Routes

| Modality | Upstream Provider & Model | Transport | Metering Unit |
| :--- | :--- | :--- | :--- |
| **Chat (LLM)** | DeepSeek — `deepseek-chat` | `POST /api/ai/run` | Input tokens + output tokens (billed at separate rates) |
| **Vision** | Alibaba Bailian — `qwen-vl-max` | `POST /api/ai/run` | Input tokens + output tokens |
| **ASR (Offline)** | Alibaba Bailian — `qwen3-asr-flash` | `POST /api/ai/run` | Audio duration (seconds) |
| **ASR (Realtime)** | Alibaba Bailian — `paraformer-realtime-v2` | `GET /api/asr/stream` (WS) | Streamed PCM16 bytes (`32,000 B/s` at 16 kHz mono) |

### HTTP & WebSocket Surface

| Route | Auth | Purpose |
| :--- | :--- | :--- |
| `GET /` | Public | Single-page dashboard with runtime-injected Supabase public config |
| `POST /api/ai/run` | Bearer JWT | Execute Chat, Vision, or synchronous offline ASR through `AiCallUseCase` |
| `GET /api/asr/stream` | Query JWT (`?token=`) | Bidirectional WebSocket PCM16 relay with pre-authorized credit hold |
| `GET /api/credit/balance` | Bearer JWT | Current integer credit balance, active holds, and rate-limit counters |
| `GET /api/audit/log` | Bearer JWT | Unified `UNION ALL` timeline of `audit_log` spends and `topups` |
| `POST /api/payment/checkout` | Bearer JWT | Create server-priced Creem checkout session by `packageId` |
| `POST /api/payment/webhook` | `creem-signature` HMAC | Idempotent top-up (`checkout.completed`) and clawback (`refund`/`dispute`) |

---

## Architecture

### Hexagonal Ports and Adapters

`AiCallUseCase` (`src/usecase/AiCallUseCase.ts`) depends exclusively on domain port interfaces under `src/domain/`. Every external dependency — authentication, Durable Object ledger, upstream AI providers, price book, rate plan, and D1 audit storage — is injected as a swappable adapter in `src/index.ts`.

```mermaid
flowchart LR
  subgraph inbound ["Inbound Transports"]
    httpReq["HTTP POST /api/ai/run"]
    wsReq["WebSocket GET /api/asr/stream"]
    webhookReq["POST /api/payment/webhook (Creem HMAC)"]
  end

  subgraph core ["Application & Domain Core (src/usecase + src/domain)"]
    usecase["AiCallUseCase (reserve -> invoke -> meter -> settle -> audit)"]
    relay["AsrRelay (pre-auth hold -> PCM16 relay -> byte-duration settle)"]
    ports["Domain Ports: IAuthProvider · ICreditLedger · IAiProviderClient · IPriceBook · IRatePlan · IAuditSink"]
    usecase --> ports
    relay --> ports
  end

  subgraph adapters ["Infrastructure Adapters (src/infra)"]
    auth["SupabaseJwtAuthProvider (Cached jose JWKS)"]
    ledger["CreditLedger Durable Object (Per-User SQLite Storage)"]
    providers["DeepSeekClient + BailianClient"]
    pricebook["ConfigPriceBook (src/config.ts) / D1PriceBook"]
    audit["D1AuditSink (Cloudflare D1 SQLite)"]
  end

  httpReq --> usecase
  wsReq --> relay
  webhookReq -->|"topUp / deduct"| ledger
  webhookReq -->|"recordTopUp"| audit
  ports --> auth
  ports --> ledger
  ports --> providers
  ports --> pricebook
  ports --> audit
```

### `reserve -> settle` Billing Lifecycle (HTTP & Streaming WebSocket)

```mermaid
sequenceDiagram
  participant Client as Browser / API Caller
  participant Worker as Cloudflare Worker
  participant Ledger as CreditLedger (Per-User DO)
  participant Provider as DeepSeek / Bailian
  participant D1 as Cloudflare D1 (Audit)

  Note over Client,D1: Synchronous Multimodal Call (POST /api/ai/run)
  Client->>Worker: POST /api/ai/run (Bearer Supabase JWT)
  Worker->>Worker: Verify JWT signature via cached JWKS
  Worker->>Ledger: reserve(userId, estimatedCredits, requestId)
  Ledger->>Ledger: Idempotency check -> burst/daily rate gate -> persist hold
  Ledger-->>Worker: reservationId (or HTTP 429 / HTTP 402)
  Worker->>Provider: invoke(model, modality, payload)
  alt Provider succeeds
    Provider-->>Worker: Response + raw token/audio usage
    Worker->>Worker: Compute integer credits + raw USD COGS
    Worker->>Ledger: settle(reservationId, exactCredits)
    Worker->>D1: INSERT INTO audit_log (usage, credits_charged, real_cost_usd)
    Worker-->>Client: 200 OK (result + charged credits)
  else PartialFailureError vs Upstream Failure
    Provider--xWorker: Error
    Worker->>Ledger: settle(partialUsage) or release(reservationId)
    Worker-->>Client: Error response (unused hold returned)
  end

  Note over Client,D1: Realtime Streaming ASR (GET /api/asr/stream)
  Client->>Worker: WebSocket Upgrade (?token=JWT)
  Worker->>Ledger: reserve(userId, holdSeconds=180 credits, requestId)
  Worker->>Provider: Connect DashScope Paraformer WebSocket
  loop Live 16 kHz PCM16 audio frames
    Client->>Worker: Binary PCM16 chunk (capped at MAX_BILLED_BYTES)
    Worker->>Provider: Forward audio frame
    Provider-->>Worker: Partial / sentence transcript
    Worker-->>Client: Live transcript + metered seconds
  end
  Client->>Worker: Stop / close socket
  Worker->>Ledger: settleOnce(reservationId, billedBytes / 32000s)
  Worker->>D1: INSERT INTO audit_log
```

---

## Key Engineering Decisions

### 1. Per-User Durable Object `reserve -> settle` Ledger Surviving Eviction
**Files**: `src/infra/ledger/DurableObjectLedger.ts`, `src/usecase/AiCallUseCase.ts`, `src/realtime/AsrRelay.ts`

Each user account maps to a deterministic, single-threaded `CreditLedger` Durable Object (`idFromName(accountId)`), serializing concurrent balance checks and reservations without distributed locks.
- **Pre-authorization holds**: before calling an upstream provider, `AiCallUseCase.estimate()` computes an upper-bound credit hold from `src/config.ts` rates (heuristic token count for Chat/Vision, payload byte floor for offline ASR, and `180s` hold for streaming WebSocket ASR).
- **Eviction-safe persistence**: during long-lived WebSocket ASR streams, no ledger RPC occurs between `reserve()` at handshake and `settle()` at hangup — long enough for Cloudflare to evict an idle Durable Object from memory. Both `balance` and the active `reservations` map are persisted to `this.ctx.storage`, with 1-hour stale reservation TTL pruning so abandoned sessions cannot lock funds indefinitely.

### 2. Chokepoint Rate Limiting & Retry-Safe Quota Accounting
**Files**: `src/infra/ledger/DurableObjectLedger.ts`, `src/index.ts`

Because the public demo runs payment checkouts in test mode, credit balance alone cannot bound real upstream API spend. Rate limiting is enforced inside `CreditLedger.reserve()` — the single chokepoint every billable HTTP and WebSocket request traverses:
- **Two-window throttle**: `20 requests/minute` (burst flood protection) and `500 requests/day` (resets at UTC midnight), persisted in Durable Object storage alongside a `$100` (`100,000,000` credits) hard balance ceiling.
- **Idempotency before throttling**: `reserve()` checks existing `idempotencyKey` entries *before* incrementing rate counters, ensuring network retries never consume extra quota slots.
- **Precise HTTP semantics**: rate-limit rejections map to `HTTP 429` with an exact `Retry-After` header computed to the next minute or UTC-day boundary; insufficient funds map to `HTTP 402`.

### 3. Integer Micro-Credits & Separate Input/Output Token Pricing
**Files**: `src/config.ts`, `src/infra/rateplan/TokenBasedRatePlan.ts`

- **Integer representation**: `1 credit = $0.0001 USD` (`1,000,000 credits = $1.00`). All ledger balances, holds, settlements, and package grants are integers.
- **Unit-accurate billing**: input tokens, output tokens, and audio seconds are priced separately rather than blended (`credits = ceil((inTokens * inRate + outTokens * outRate) * markup / 0.0001)`), reflecting real provider economics where `deepseek-chat` output tokens cost ~4x input tokens.
- **Fail-loud price resolution & COGS tracking**: if a `(provider, model, modality)` entry is missing from the active `IPriceBook`, execution throws rather than silently billing zero or a flat fallback. Every D1 `audit_log` row stores both `credits_charged` and `real_cost_usd` (upstream COGS) so operator margin is queryable directly in SQL.

### 4. Act-Before-Claim Webhook Idempotency & Constant-Time HMAC
**Files**: `src/index.ts`, `src/infra/audit/D1AuditSink.ts`, `migrations/0003_topups.sql`

- **Signature & price integrity**: `/api/payment/checkout` accepts only a server-defined `packageId` from `CONFIG.packages` (clients never submit dollar amounts or credit counts). `/api/payment/webhook` verifies `creem-signature` via Web Crypto `HMAC-SHA256` with constant-time byte comparison (`verifyCreemSignature`) and fails closed on mismatch.
- **Eliminating the claim-then-act money bug**: if a webhook handler records an event ID as processed *before* crediting the ledger, any transient failure during `topUp` causes the payment provider's retry to be dropped as a duplicate — silently losing the user's purchase. Because `CreditLedger.topUp` / `deduct` (keyed on `creem-<eventId>`) and D1 `topups` (`UNIQUE` on `external_event_id`) are themselves idempotent, the gateway executes ledger and audit effects *first* (`checkout.completed` as well as `refund.created` / `dispute.created`, clamped at zero balance).

### 5. Single-File Billing Policy & One-Line Adapter Swaps
**Files**: `src/config.ts`, `src/infra/pricebook/ConfigPriceBook.ts`, `src/infra/pricebook/D1PriceBook.ts`

All billing policy — signup credit grants, balance caps, per-minute/per-day rate limits, streaming ASR pre-auth bounds, per-model rates, markup multipliers, and top-up packages — is consolidated in one typed file (`src/config.ts`), cleanly separated from deployment secrets. Switching from static config pricing to SQL-backed dynamic pricing (`migrations/0001_init.sql`..`0005_drop_unused_paraformer_v2.sql`) is a one-line dependency-injection swap in `src/index.ts` and `src/realtime/AsrRelay.ts`: `new ConfigPriceBook()` to `new D1PriceBook(env.DB)`.

---

## Quick Start

### Prerequisites

- Node.js `>= 18` and a Cloudflare account (`npx wrangler login`)
- A [Supabase](https://supabase.com) project (Email/Password and optional Google OAuth; JWKS verification uses `SUPABASE_JWKS_URL`)
- Upstream API keys for [DeepSeek](https://platform.deepseek.com) and [Alibaba Bailian / DashScope](https://bailian.console.aliyun.com)
- Optional: a [Creem](https://creem.io) account and product ID for checkout/webhook testing

### 1. Install & Provision Cloudflare D1

```bash
npm install

# Create your local Wrangler config and local secrets file (both gitignored)
cp wrangler.toml.example wrangler.toml
cp .dev.vars.example .dev.vars

# Create the D1 database and paste the returned database_id into wrangler.toml
npx wrangler d1 create ai-gateway-demo-db

# Apply SQL migrations locally (and --remote when deploying)
npm run db:migrate:local
```

### 2. Configure Public Variables & Secrets

Edit `wrangler.toml` `[vars]` with your Supabase project URLs, publishable anon key, and Creem product ID:

```toml
[vars]
SUPABASE_JWKS_URL    = "https://YOUR-PROJECT.supabase.co/auth/v1/.well-known/jwks.json"
SUPABASE_PROJECT_URL = "https://YOUR-PROJECT.supabase.co"
SUPABASE_ANON_KEY    = "sb_publishable_YOUR_ANON_KEY"
CREEM_PRODUCT_ID     = "prod_YOUR_PRODUCT_ID"
```

Fill `.dev.vars` for local development, and register production secrets with Wrangler:

```bash
npx wrangler secret put DEEPSEEK_API_KEY
npx wrangler secret put BAILIAN_API_KEY
npx wrangler secret put CREEM_API_KEY          # optional: payments
npx wrangler secret put CREEM_WEBHOOK_SECRET   # optional: webhook HMAC verification
```

### 3. Run Locally & Deploy

```bash
# Start local Cloudflare Worker + Durable Object + D1 on http://localhost:8787
npm run dev

# Run build-time embedded HTML/JS syntax check
npm run check

# Apply remote D1 migrations and deploy to Cloudflare Workers (runs `check` via predeploy)
npx wrangler d1 migrations apply ai-gateway-demo-db --remote
npm run deploy
```

---

## Project Structure

```text
src/
  config.ts               Single source of truth for credit exchange rate, limits, model pricing & packages
  index.ts                Worker entrypoint, DI composition root, cached JWKS auth, Creem checkout & webhooks
  ui.ts                   Zero-build embedded dashboard UI with env-injected Supabase config
  domain/                 Hexagonal port interfaces & value types (zero Cloudflare runtime imports)
    IAiProviderClient.ts    Provider invocation contract
    IAuditSink.ts           Spend & top-up audit persistence contract
    IAuthProvider.ts        Token verification contract
    ICreditLedger.ts        reserve / settle / release / topUp / deduct / snapshot contract
    IRatePlan.ts            Price book & usage-to-credit conversion contracts
    ITransportAdapter.ts    HTTP request/response normalization contract
    IUsageExtractor.ts      Modality-specific token & audio-duration extraction contract
  usecase/
    AiCallUseCase.ts        Core pipeline: reserve -> invoke -> extract usage -> price -> settle -> audit
  realtime/
    AsrRelay.ts             Browser <-> Worker <-> DashScope Paraformer WebSocket relay with hold/settle
  infra/                  Concrete adapters implementing src/domain/*
    auth/                   SupabaseJwtAuthProvider (jose remote JWKS with module-scoped key caching)
    ledger/                 CreditLedger Durable Object + CreditLedgerStub fetch-RPC client
    provider/               DeepSeekClient (chat) & BailianClient (vision + sync ASR)
    pricebook/              ConfigPriceBook (default) & D1PriceBook (SQL-backed alternative)
    rateplan/               TokenBasedRatePlan (integer credit ceil math + raw USD COGS calculation)
    usage/                  TokenUsageExtractor & AudioDurationExtractor
    audit/                  D1AuditSink
    transport/              HttpTransportAdapter
migrations/               D1 SQLite schema & pricing/topup/ASR migrations (0001..0005)
scripts/
  check-html-js.js        Pre-deploy syntax verifier for the embedded dashboard script
```

---

## Production Hardening Checklist

Before adapting this reference into a live commercial gateway:
1. **Adjust `src/config.ts`**: lower `pricing.defaultMarkup` from the `100x` demo visibility multiplier to your target margin (e.g., `1.3`), set `ledger.initialCredits` as appropriate, and tune per-user rate limits.
2. **Add a tenant-wide global circuit breaker**: per-user Durable Object limits stop single-account floods but not distributed multi-account farming; add a singleton Durable Object daily spend cap or Cloudflare WAF rate rule.
3. **Lock down CORS**: replace `Access-Control-Allow-Origin: *` in `src/index.ts` with your frontend origin.
4. **Verify live refund metadata**: confirm Creem's `refund.created` / `dispute.created` payload nesting against a live test refund in your Creem account before accepting production payments.

## License

[MIT](./LICENSE)

---

<details>
<summary><b>中文概述（Chinese Overview）</b></summary>

### AI Gateway Demo — 基于 Cloudflare Workers 与六边形架构的多模态计费 AI 网关

**AI Gateway Demo** 是一个零固定服务器成本的多模态 AI API 网关参考实现，完整运行于 Cloudflare Workers、Durable Objects 与 D1（SQLite）免费额度之上。项目以高可读性的**六边形架构（Ports & Adapters）**实现了商业化 AI 网关最核心的工程闭环：身份验签、按用户限流、预付费额度**预扣与结算（`reserve -> settle`）**、多模型接入（文本对话、视觉理解、离线语音识别、WebSocket 实时流式语音识别）以及充值/退款 Webhook 幂等入账。

**核心工程设计：**
1. **单用户 Durable Object `reserve -> settle` 持久化账本**：每个用户对应独立单线程 Durable Object 实例，串行化所有余额变更；调用前按模型费率冻结预估额度，完成后按实际计量精确结算并释放多余冻结。余额与在途预扣单均持久化至 `ctx.storage`（含 1 小时僵尸单自动清理），确保长连接 WebSocket 实时语音流在经历边缘实例内存驱逐（Eviction）后依然精确结算不丢账。
2. **咽喉点限流与重试免扣配额**：所有计费请求统一经过 `ledger.reserve()`，在单线程账本内强制执行每分钟突发限流（`20 次/分`）、UTC 单日配额（`500 次/天`）与余额上限防刷保护；幂等键短路检查置于限流计数之前，确保客户端网络重试不额外消耗限流额度，并精确返回带 `Retry-After` 的 `HTTP 429` 或 `HTTP 402`。
3. **整数微积分核算与输入/输出分离计价**：以整数存储微积分（`1 credit = $0.0001 USD`，彻底规避浮点数精度漂移），对输入 Token、输出 Token 与音频秒数分别按各自原始单价与倍率计费，同时在 D1 `audit_log` 中双写实收积分与上游真实美元成本（COGS）。
4. **「先执行幂等副作用、后标记事件」的 Webhook 安全入账**：采用恒定时间 `HMAC-SHA256` 校验支付回调签名，套餐价格完全由服务端 `src/config.ts` 决定；利用账本层与 D1 唯一索引的原生幂等性，规避「先标记已处理再加钱」在半途报错时吞掉用户充值的经典资金漏洞。

本地启动只需执行 `npm install`、复制 `wrangler.toml.example` 与 `.dev.vars.example`、执行 `npm run db:migrate:local && npm run dev` 即可在本地完整跑通。

</details>
