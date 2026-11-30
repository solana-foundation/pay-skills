---
name: call402
title: "Call402"
description: "Pay-per-call data tools for AI agents: 22 lookups behind one x402 gateway — company, jobs, SEO, domains, patents and more, paid in USDC per successful call."
use_case: "An agent needs company, hiring, SEO, domain, patent or market data on demand and pays per successful lookup in USDC. Pay-per-call needs no account; optional prepaid API keys are available (POST /v1/prepaid/keys)."
category: data
service_url: https://api.call402.dev
openapi:
  path: openapi.json
---

# Call402 by SteadyScrape

Pay-per-call data tools for AI agents. 22 lookup tools behind one x402 gateway, with no subscriptions. Pay-per-call needs no account. Optional prepaid API keys are available (POST /v1/prepaid/keys). An agent calls an endpoint, gets a 402 with payment terms, pays in USDC, and receives the result with a signed receipt. Failed, timed-out, or empty calls are never charged.

## Provider

- **Name:** SteadyScrape
- **Product:** Call402
- **Operator:** SteadyScrape S.R.L. (Flamingo, Santa Cruz, Guanacaste, Costa Rica)
- **Website:** https://call402.dev
- **API base:** https://api.call402.dev
- **OpenAPI:** [openapi.json](openapi.json) (committed copy of https://api.call402.dev/openapi.json)
- **MCP server:** https://api.call402.dev/mcp
- **Machine-readable price list:** https://steadyscrape.dev/prices.json
- **Contact:** hello@steadyscrape.dev
- **Category:** data

## Payment

- **Protocol:** x402 (HTTP 402)
- **Asset:** USDC
- **Networks:** Base (eip155:8453) and Solana (solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp)
- **Pricing model:** flat price per successful call; failed, timed-out, or empty calls are never settled
- **Accounts:** pay-per-call needs no account. Optional prepaid API keys can be created at POST /v1/prepaid/keys
- **Receipts:** every settled result carries a signed provenance receipt; verification endpoint at /v1/receipts/verify
- **Watches:** 14 tools can also run as scheduled daily/weekly watches, billed per successful check at the same price

## Tools (22)

| Endpoint | What it returns | Price (USD) |
|---|---|---|
| /v1/agent-readiness | Agent-readiness check of a site | 0.005 |
| /v1/company-profile | Company profile from its website | 0.01 |
| /v1/jobs | Open jobs at a company | 0.01 |
| /v1/hiring-summary | Company hiring summary | 0.02 |
| /v1/job-search | Job search across career sites | 0.02 |
| /v1/remote-jobs | Remote jobs by title and worker location | 0.03 |
| /v1/uk-company | UK company record (Companies House) | 0.01 |
| /v1/form-d-filings | SEC Form D funding rounds | 0.02 |
| /v1/domain-expiry | Domain expiry and registration (RDAP) | 0.01 |
| /v1/keyword-suggestions | Keyword suggestions (autocomplete) | 0.01 |
| /v1/seo-audit | Technical SEO audit of a page | 0.01 |
| /v1/geo-page-changes | GEO page changes from your AI answers | 0.04 |
| /v1/patents | Google Patents search and details | 0.01 |
| /v1/pdf-to-markdown | PDF text to markdown | 0.01 |
| /v1/screenshot | Website screenshot | 0.01 |
| /v1/product-price | Product price and stock check | 0.01 |
| /v1/prediction-markets | Polymarket prediction market odds | 0.01 |
| /v1/tiktok-top-ads | Top TikTok ads (Creative Center) | 0.02 |
| /v1/str-profit-calculator | STR profit calculator | 0.01 |
| /v1/guest-message-script | Guest message script | 0.01 |
| /v1/content-calendar | 90-day content calendar | 0.02 |
| /v1/welcome-book | Welcome book sections | 0.01 |
