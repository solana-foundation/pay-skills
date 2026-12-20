---
name: x402-router
title: "X402 Router"
description: "Live x402 directory and router: 79,700+ live-verified x402 endpoints across 7,200+ hosts, with reliability scores, free search and preflight, and paid best-match routing for $0.01 USDC on Base and Solana."
use_case: "Use when an agent needs to find a live, working x402 API for a task, compare x402 endpoints by price, chain and reliability, check an endpoint before paying, or route to the best match with backups."
category: search
service_url: https://router-production-ab89.up.railway.app
openapi:
  path: openapi.json
---

X402 Router is a live directory and router for x402 (HTTP 402 pay-per-call)
APIs. It tracks 79,700+ live-verified x402 endpoints across 7,200+ hosts,
re-probes them, validates each 402 body and scores reliability from 0 to 100.

Free endpoints (no payment):

- `GET /search`: search live x402 endpoints, most reliable first.
- `GET /route` or `POST /route`: best live x402 API for a task plus the top 3.
- `GET /preflight?url=<endpoint>`: pass / warn / fail / unknown verdict for one
  x402 endpoint before paying.
- `GET /reliability`, `GET /compare`, `GET /status/endpoint?url=<endpoint>`:
  reliability scores and head-to-head comparisons.

Paid endpoints (x402 USDC on Base and Solana mainnet):

- `/route/paid` (GET or POST, $0.01 USDC): full ranked list of live-tested x402
  APIs matching the filters, with a ready-to-pay best pick and backups.
- `GET /check/paid?url=<endpoint>` ($0.002 USDC): live-checks one x402 endpoint
  right now and reports whether it is up and what it really costs.

Free trial: send the header `X-402-Trial: <your wallet>` on `/route/paid` for
up to 3 free calls per wallet and per IP per UTC day, subject to a shared
pool of 100 calls per day.

Hosted MCP server (Streamable HTTP, no auth): `POST https://router-production-ab89.up.railway.app/mcp`.
Graded A (100/100) by Glimind.

## Spend-aware usage

- Start with the free `/search`, `/route` and `/preflight` endpoints; they
  answer most discovery and pre-pay questions at no cost.
- Use the free trial (`X-402-Trial`) before paying for `/route/paid`.
- Call `/route/paid` once with specific filters (`q`, `category`, `chain`,
  `max_price`) and reuse the ranked list and backups it returns instead of
  repeating the call.
- Use `/check/paid` only when you need a fresh live probe of one endpoint;
  `/preflight` and `/status/endpoint` give stored probe history for free.
