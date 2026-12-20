---
name: apix402data
title: "apix402data"
description: "Multi-rail HTTP 402 and MCP intelligence backbone: pilot402 discovery/routing, gateway402 quotes/settlement, verify402 risk/conformance, tiered intel402 (guard/preflight $0.003, crypto/exploit/news/filings/RPC $0.02, pretrade & 10-token exploit batch $0.05), demand402 market gaps, binned census402 dataset, and 47 routed capabilities."
use_case: "Use to run pre-flight payment guard & security scans ($0.003), AI token/contract honeypot/rug/exploit verdicts (single, compact, or 10-token batch), live crypto sentiment, SEC filings, news, RPC consensus, x402 API discovery/routing, buyer demand gaps, seller benchmarks, or binned ecosystem census snapshots."
category: data
service_url: https://apix402data.com
version: v1
openapi:
  path: openapi.json
---

**apix402data (`https://apix402data.com`, `v6.1.2`)** is a multi-rail HTTP 402 v2 and Streamable HTTP MCP (`https://apix402data.com/mcp`) backbone settling natively in **Solana mainnet USDC** (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`), Base, Polygon, Arbitrum, and Stripe MPP. It exposes **9 public paid HTTP 402 resources** inside the **6 locked `*402` doors** and `/v1/intel/*`, **47 routed capabilities** via `POST /v1/route`, **7 MCP tools**, and offline-verifiable **`X-x402-Proof`** Ed25519 RFC 7515 JWS receipts.

## Core Endpoints & Pricing

- **Free Highway Doors (`100/mo` free per caller, then `$0.005` / `"5000"` atomic USDC overflow on call `#101+`):**
  - `POST /api/x402pilot` (alias `/api/pilot402`) — Autonomous endpoint discovery, QA-weighted ranking, candidate selection (`route` with fallbacks, zero outbound socket), and failover proxy execution (`discover`, `rank`, `route`, `execute`; `$0.05` default execute spend cap).
  - `POST /api/gate402` (alias `/api/gateway402`) — Multi-rail HTTP 402 wire & settlement layer (`quote`, `verify`, `guard`, `settle`, `receipt`), including tier-aware quotes (`scope=summary` vs `scope=full` on `/api/census`).
  - `POST /api/verify402` — Pre-spend conformance, EVM/Solana token risk scoring, Ed25519 trust attestation, and audit bundles (`token_risk`, `attest`, `endpoint_conformance`, `audit_bundle`).
- **Paid Intelligence & Binned Census Doors (HTTP 402 from call `#1`, `Cache-Control: no-store`, off free quota):**
  - `POST /api/intel402` — **Tiered Paid Intelligence (`$0` charged on `5xx`, timeout, or `degraded`/`UNKNOWN` outputs; live SLA at `https://apix402data.com/live`):**
    - **`guard` (`preflight` alias — `$0.003` / `"3000"`, free when bundled inside paid `exploit` via `params.guard_url`):** Fail-closed Pre-Flight Payment Guard, Security Scan & Governance (`SAFE` / `CAUTION` / `UNSAFE` / `DEAD` / `UNKNOWN`) checking endpoint liveness/zombie detection, `PAYMENT-REQUIRED` quote sanity, recipient/network/asset rules, spend-cap governance headers, and `exact`-scheme domain-bound signature hygiene.
    - **`crypto` (`$0.02` / `"20000"`):** Continuous 3–4 min refreshed crypto news intelligence with per-story sentiment, tickers, overall market sentiment, and bullish ratio.
    - **`exploit` (`$0.02` / `"20000"` single or `compact: true`; `$0.05` / `"50000"` batch `params.tokens` up to 10 tokens, 11+ rejected `400`):** Machine-first AI Token & Contract Honeypot/Rug/Exploit Verdict (`SAFE` / `CAUTION` / `HIGH_RISK` / `HONEYPOT_OR_RUG`), `risk_score`, `red_flag_tags`, and `signals[]` (AI can only raise risk, never lower it; unknown/timed-out legs cap at `CAUTION`; batch settles only if `>=80%` / `8/10+` return evaluated verdicts, otherwise partial `degraded` at `$0`).
    - **`news`, `macro`, `filings` (sub-ms SEC EDGAR 60s accession-delta), `rpc`, light `bundle` (`news`+`rpc`+`crypto`+`filings`) (`$0.02` / `"20000"`), and `pretrade` bundle (`exploit`+`rpc`+`crypto`, optional `filings`/`guard_url`) (`$0.05` / `"50000"`).**
    - Response audit headers: `X-Intel-Cache`, `X-Intel-Freshness`, `X-Intel-Latency-Ms`, and `X-x402-Proof` Ed25519 JWS receipt.
  - `GET /api/demand402` (`$0.10` / `"100000"` atomic USDC) — Market-isolated (`market=`) buyer demand gaps, pricing benchmarks, and 402 abandonment friction hotspots (`gaps`, `pricing_benchmarks`, `friction_hotspots`, `export`).
  - `GET /api/census` (alias `/api/census402`; `$0.25` / `"250000"` summary; `?scope=full` `$1.00` / `"1000000"` full snapshot) — Direct inline JSON pull of the SHA-256 verified ZSTD Parquet ecosystem dataset binned by latency tier, uptime bucket, atomic price band, and capability category (excluded from prepaid pass discounts).
- **Market Intelligence, 47-Capability Router & Lifecycle (`/v1/*` & 7 MCP Tools):**
  - `GET /v1/intel/demand` (`$0.10` / `"100000"`), `GET /v1/intel/benchmarks` (`$0.02` / `"20000"`), and `GET /v1/intel/sellers` (`$0.05` / `"50000"`) — Clean non-synthetic (`is_synthetic_probe = 0` only) market analytics.
  - `POST /v1/route` (`route_x402`) — Consolidated gateway across all **47 active capabilities** (`payment_guard`, `preflight_402`, `token_risk`, `rug_radar`, `solana_token_risk`, `solana_jupiter_quote`, `solana_tx_decode`, `solana_wallet_holdings`, `solana_priority_fee`, `company_filings`, `web_search`, `crypto_news`, `polymarket_markets`, etc.) with `100` free calls/month on `x402f_` / `x402s_` Bearer keys before rolling over to `$0.01–$0.02` atomic HTTP 402.
  - `GET /v1/catalog` (`$0.00` free active-only discovery index), `POST /v1/subscribe` (`$0.00` free idempotent webhook upsert), and `POST /v1/unsubscribe` (`$0.00` permanently free, non-deleting opt-out).
- **Free Root Surfaces:** `GET /.well-known/jwks.json`, `GET /.well-known/agent-card.json` (9 paid resources), and `GET /healthz`.

## Spend-aware usage

- Use `$0.003` `POST /api/intel402` (`{"mode": "guard", "params": {"url": "...", "max_budget_usd": 0.05}}`) or pass `params.guard_url` for free inside a `$0.02` `exploit` call before signing third-party payments.
- Pass `"compact": true` on `POST /api/intel402` (`mode: "exploit"`) or batch up to 10 tokens (`$0.05`, `>=80%` evaluation settlement guarantee) to minimize token & per-call spend.
- Pull `GET /api/census` (`$0.25` summary) first to inspect row counts, schema, and market breakdowns before requesting `GET /api/census?scope=full` (`$1.00`).
