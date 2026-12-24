---
name: x402search
title: "x402search"
description: "Live-verified search over HTTP 402 (x402/MPP) pay-per-call APIs. Returns matching endpoints with URL, category, price, networks, facilitator, and the latest delivery-verification status and probe timestamp."
use_case: "Use for discovering pay-per-call x402 APIs by keyword, category, network, facilitator, or max price, finding verified 402 endpoints for permits, contracts, sanctions, or market data before paying."
category: search
service_url: https://x402search.com
version: v1
openapi:
  path: openapi.json
---

x402search.com is a delivery-verified search engine and directory of HTTP 402
(x402 / MPP) pay-per-call APIs, operated by Overload Studio (Alberta, Canada).
Every listed endpoint is probed live with a read-only request, and
"Live-Verified 402" means it returned a genuine, parseable HTTP 402 payment
requirement including price, network, and payee.

- `GET /api/v1/search` - $0.01 USDC per call via x402 (PayAI), settling in USDC
  on Solana mainnet or Base. Query parameters: `q`, `verified`, `category`,
  `facilitator`, `network`, `max_price`, `limit`.
- Free discovery: `/api/v1/index` (full index), `/api/v1/stats`,
  `/openapi.json`, `/llms.txt`, and `/.well-known/x402.json`.

## Spend-aware usage

- Start with the free `GET /api/v1/index` or `/api/v1/stats` when you only need
  the catalog or counts; pay for `/api/v1/search` when you need ranked query results.
- Narrow paid searches with `category`, `network`, or `max_price`, and keep
  `verified=true` so results are endpoints that recently answered with a real 402.
- Set a small `limit` to keep responses compact.
