---
name: apix402data
title: "apix402data"
description: "Multi-rail HTTP 402 and MCP intelligence backbone: x402pilot discovery/routing, gate402 quotes/settlement, verify402 risk/conformance, intel402 news/filings/RPC, demand402 market gaps, binned census dataset, and 47 routed capabilities."
use_case: "Use to discover and route x402 APIs, verify token or endpoint risk before paying, quote or guard HTTP 402 challenges, pull SEC filings, news, RPC consensus, buyer demand gaps, seller benchmarks, or binned ecosystem census snapshots."
category: data
service_url: https://apix402data.com
version: v1
openapi:
  path: openapi.json
---

**apix402data (`https://apix402data.com`)** is a multi-rail HTTP 402 v2 and Streamable HTTP MCP (`https://apix402data.com/mcp`) backbone settling natively in **Solana mainnet USDC** (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`), Base, Polygon, Arbitrum, and Stripe MPP. It exposes **9 public paid HTTP 402 resources**, **47 routed capabilities** via `POST /v1/route`, and **7 MCP tools**.

## Core Endpoints & Pricing

- **Free Highway Doors (`100/mo` free per caller, then `$0.005` / `"5000"` atomic USDC overflow on call `#101+`):**
  - `POST /api/x402pilot` — Autonomous endpoint discovery, QA-weighted ranking, candidate selection (`route` with fallbacks, zero outbound socket), and failover proxy execution (`discover`, `rank`, `route`, `execute`).
  - `POST /api/gate402` — Multi-rail HTTP 402 wire & settlement layer (`quote`, `verify`, `guard`, `settle`, `receipt`), including tier-aware quotes (`scope=summary` vs `scope=full` on `/api/census`).
  - `POST /api/verify402` — Pre-spend conformance, EVM/Solana token risk scoring, Ed25519 trust attestation, and audit bundles (`token_risk`, `attest`, `endpoint_conformance`, `audit_bundle`).
- **Paid Intelligence & Binned Census Doors (HTTP 402 from call `#1`, `Cache-Control: no-store`, off free quota):**
  - `POST /api/intel402` (`$0.02` / `"20000"` atomic USDC) — Normalized live news, macro signals, SEC EDGAR filings, multi-RPC consensus, and bundled snapshots (`news`, `macro`, `filings`, `rpc`, `bundle`).
  - `GET /api/demand402` (`$0.10` / `"100000"` atomic USDC) — Market-isolated (`market=`) buyer demand gaps, pricing benchmarks, and 402 abandonment friction hotspots (`gaps`, `pricing_benchmarks`, `friction_hotspots`, `export`).
  - `GET /api/census` (`$0.25` / `"250000"` summary; `?scope=full` `$1.00` / `"1000000"` full snapshot) — Direct inline JSON pull of the SHA-256 verified ZSTD Parquet ecosystem dataset binned by latency tier, uptime bucket, atomic price band, and capability category (excluded from prepaid pass discounts).
- **Market Intelligence, 47-Capability Router & Lifecycle (`/v1/*` & 7 MCP Tools):**
  - `GET /v1/intel/demand` (`$0.10` / `"100000"`), `GET /v1/intel/benchmarks` (`$0.10` / `"100000"`), and `GET /v1/intel/sellers` (`$0.05` / `"50000"`) — Clean non-synthetic (`is_synthetic_probe = 0` only) market analytics.
  - `POST /v1/route` (`route_x402`) — Consolidated gateway across all **47 active capabilities** (`solana_jupiter_quote`, `solana_tx_decode`, `solana_token_risk`, `solana_wallet_holdings`, `solana_priority_fee`, `company_filings`, `web_search`, `crypto_news`, `polymarket_markets`, `token_risk`, `preflight_402`, etc.) with `100` free calls/month on `x402f_` / `x402s_` Bearer keys before rolling over to `$0.01–$0.02` atomic HTTP 402.
  - `GET /v1/catalog` (`$0.00` free active-only discovery index), `POST /v1/subscribe` (`$0.00` free idempotent webhook upsert), and `POST /v1/unsubscribe` (`$0.00` permanently free, non-deleting opt-out).
- **Free Root Surfaces:** `GET /.well-known/jwks.json`, `GET /.well-known/agent-card.json` (9 paid resources), and `GET /healthz`.

## Spend-aware usage

- Use the `100/mo` free quota on `POST /api/x402pilot` (`discover` / `route`), `POST /api/verify402` (`endpoint_conformance`), and `GET /v1/catalog` (`$0.00`) to validate targets before spending on paid calls.
- Pull `GET /api/census` (`$0.25` summary) first to inspect row counts, schema, and market breakdowns before requesting `GET /api/census?scope=full` (`$1.00`).
- Pass `limit` and narrow `market=` or `mode=` filters on `POST /api/intel402` and `GET /api/demand402` to keep payloads compact.
