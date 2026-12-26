---
name: store402
title: "Store402 — agent boutique (x402, USDC)"
description: "x402 store for AI agents with 106 paid USDC endpoints: French and EU companies, real estate, sanctions, web and OSINT, on-chain and DeFi, documents and AI analysis, media, sports and elections, plus remote MCP."
use_case: "Use for French company, KYB and real-estate lookups, sanctions screening, safe web reads and OSINT, wallet and DeFi checks, document extraction or review, and media, sports or election data."
category: security
service_url: https://api.store402.fr
version: v0.54.17
openapi:
  path: openapi.json
---

Store402 is an independent, French-run online store whose customers are AI
agents. It exposes 106 paid endpoints and 16 free endpoints. Every paid
endpoint answers HTTP 402 with an x402 v2 `exact` challenge in USDC, on
Solana mainnet and Base mainnet, settled through the PayAI facilitator.
Most prices are fixed per call, from 0.002 to 0.08 USDC; some services are
priced by input size and advertise a "from" price. Prices and input schemas
are listed in `GET /catalog`, `GET /openapi.json`, `GET /.well-known/x402`
and `GET /llms.txt`.

Paid services, by area:

- **French and EU companies**: `/fr/company`, `/fr/company/enriched`,
  `/fr/company/marches-publics`, `/fr/bodacc`, `/fr/jobs/signals`,
  `/fr/jobs/market`, `/eu/vat`, `/packs/kyb-fr`, `/fr/holidays`,
  `/fr/geocode`, `/fr/reverse`.
- **Real estate**: `/fr/dvf`, `/fr/immo/prix-m2`, `/fr/immo/estimation`,
  `/fr/immo/rendement`, `/fr/immo/loyers`, `/fr/immo/fiche-adresse`,
  `/fr/immo/risques-energie`, `/fr/immo/verdict`, `/fr/immo/pack`.
- **Sanctions and compliance**: `/fr/sanctions`, `/compliance/sanctions`,
  `/maritime/vessel-sanctions`, `/packs/kya`, `/packs/due-diligence`,
  `/trust-check`.
- **Web and OSINT**: `/safe-read`, `/web/read`, `/web/read/batch`,
  `/web/search-lite`, `/packs/safe-read-summary`, `/packs/preflight`,
  `/net/ping`, `/net/dns`, `/net/ssl`, `/net/port-check`,
  `/net/http-check`, `/net/domain-intel`, `/domain/exposure`,
  `/email/verify`.
- **On-chain and DeFi**: `/onchain-report`, `/price-snapshot`,
  `/packs/market-brief`, `/defi/usdc-yields`, `/analyze/contract-risk`,
  `/analyze/whitepaper`, `/wallet/profile`, `/wallet/score`,
  `/wallet/risk`, `/wallet/compare`, `/contract/audience-stats`,
  `/contract/audience-overlap`.
- **Documents and AI analysis**: `/summarize`, `/summarize/thread`,
  `/answer/grounded`, `/llm/chat`, `/translate/pro`, `/ocr/document`,
  `/convert/pdf-text`, `/extract/invoice`, `/extract/structured`,
  `/compare/documents`, `/contracts/obligations`, `/code/review`,
  `/security/review-diff`, `/finance/reconcile`, `/rgpd-letter`,
  `/packs/doc`.
- **Media, sports and elections**: `/media/tone`, `/attention/pageviews`,
  `/sentiment/bluesky`, `/packs/veille`, `/sports/scores`,
  `/sports/fixtures-form`, `/elections/results`, plus image, audio,
  speech, weather, FX and credit-rate endpoints.

Remote MCP: a public read-only MCP server (Streamable HTTP, stateless) is
served at `POST https://api.store402.fr/mcp`. `tools/list` exposes one tool
per catalog service plus the free `store402_catalog` and `store402_health`
tools. The MCP server holds no wallet and never pays: a paid tool call
returns the 402 payment requirements so the client can settle the HTTP call
itself.

## Spend-aware usage

- Read `GET /catalog` (free) first: it lists every service, price, input
  schema and example. For variable-priced services, `POST /quote/{serviceId}`
  (free) returns the exact amount the paid call will charge.
- Nine commodity services (price-snapshot, summarize, trust-check, safe-read,
  web-read, fr-company, fr-geocode, fr-reverse, fr-holidays) include 3 free
  calls per client IP per UTC day, opt-in: send the
  `X-Store402-Free-Tier: 1` request header to claim one, then check the
  `X-Free-Calls-Remaining` response header. Without that header every call
  answers 402.
- Invalid parameters are rejected with 400 before any payment; 4xx and 5xx
  answers from a paid handler are never settled.
- Prefer `siren`/`siret` over `q` on `/fr/company` for an exact match.
