---
name: commerce-data
title: "Overload Studio Commerce Data API"
description: "Official US public-record lookups for agentic commerce: OFAC SDN sanctions screening, FDIC banks, SEC EDGAR companies, CMS NPI providers, openFDA, CPSC and NHTSA recalls, USITC HTS tariffs, and FEMA flood zones."
use_case: "Use for counterparty sanctions screening, bank and company verification, healthcare provider NPI lookup, product, drug, or vehicle recall checks, import tariff (HTS) lookup, and property flood zone checks."
category: data
service_url: https://os-agent-data-api.mechatomic1.workers.dev
version: v1
openapi:
  path: openapi.json
---

The Overload Studio Agentic Commerce Data API serves official US public-domain
government data as stateless JSON lookups, operated by Overload Studio
(Alberta, Canada). Each paid route costs $0.05 USDC per call via x402 (PayAI),
settling in USDC on Solana mainnet or Base.

- `GET /api/v1/ofac-sanctions` - fuzzy name screening against the US Treasury OFAC SDN list and aliases.
- `GET /api/v1/fdic-bank` - FDIC BankFind institution lookup by name, certificate number, or state.
- `GET /api/v1/sec-company` - SEC EDGAR company lookup by ticker, CIK, or name.
- `GET /api/v1/npi-provider` - CMS NPI Registry provider lookup.
- `GET /api/v1/fda-recalls` - openFDA drug, device, and food recall lookup.
- `GET /api/v1/hts-tariff` - USITC Harmonized Tariff Schedule lookup.
- `GET /api/v1/cpsc-recalls` - CPSC consumer product recall lookup.
- `GET /api/v1/nhtsa-recalls` - NHTSA vehicle recall lookup by make, model, and year.
- `GET /api/v1/fema-flood` - FEMA National Flood Hazard Layer flood zone lookup by latitude/longitude.

Parameters are validated and the official upstream is resolved before any HTTP
402 challenge, so invalid requests (400), unknown identifiers (404), and
upstream outages (502) are never charged. Free routes: `/`, `/health`,
`/api/v1/catalog`, `/llms.txt`, `/openapi.json`, `/.well-known/x402.json`.

## Spend-aware usage

- Read the free `GET /api/v1/catalog` first to pick the right route and parameters.
- Send valid required parameters (see the examples in `openapi.json`); invalid
  requests return 400 before payment, but a correct, narrow query avoids retries.
- Look up by identifier (FDIC cert, SEC CIK/ticker, NPI) when you have one
  instead of broad name searches, and keep `limit` small.
