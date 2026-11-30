---
name: call402
title: "Call402"
description: "Pay-per-call data tools for AI agents: 22 lookups behind one x402 gateway — company, jobs, SEO, domains, patents and more, paid in USDC per successful call."
use_case: "An agent needs company, hiring, SEO, domain, patent or market data on demand and pays per successful lookup in USDC, with no account or API key."
category: data
service_url: https://api.call402.dev
endpoints:
  - method: POST
    path: v1/agent-readiness
    description: "Check whether a website is ready for AI agents, crawlers and answer engines."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.005
  - method: POST
    path: v1/company-profile
    description: "Build a company profile from its website: what it does, products and positioning."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/jobs
    description: "List the open jobs published on a company's own career board or page."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/hiring-summary
    description: "Summarize a company's current hiring: open roles, teams and growth signals."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.02
  - method: POST
    path: v1/job-search
    description: "Search open jobs across company career sites by keyword, role or location."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.02
  - method: POST
    path: v1/remote-jobs
    description: "Find remote jobs by title and the worker's location, with employer details."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.03
  - method: POST
    path: v1/uk-company
    description: "Look up a UK company record from Companies House by name or number."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/form-d-filings
    description: "Find SEC Form D filings to track private funding rounds and raises."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.02
  - method: POST
    path: v1/domain-expiry
    description: "Check a domain's expiry and registration details from RDAP records."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/keyword-suggestions
    description: "Get keyword suggestions from search autocomplete for an SEO seed term."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/seo-audit
    description: "Run a technical SEO audit of a web page and get the issues found."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/geo-page-changes
    description: "Track how a page appears in AI answers and what changed over time."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.04
  - method: POST
    path: v1/patents
    description: "Search Google Patents and return matching patent details and inventors."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/pdf-to-markdown
    description: "Convert the text of a PDF document into clean, structured markdown."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/screenshot
    description: "Capture a screenshot of a website as it renders in a real browser."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/product-price
    description: "Check a product's current price and stock status on its sales page."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/prediction-markets
    description: "Get current odds and prices from Polymarket prediction markets."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/tiktok-top-ads
    description: "List top-performing TikTok ads from the TikTok Creative Center."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.02
  - method: POST
    path: v1/str-profit-calculator
    description: "Estimate the profit of a short-term rental property from its inputs."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/guest-message-script
    description: "Generate a guest message script for a short-term rental host."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
  - method: POST
    path: v1/content-calendar
    description: "Generate a 90-day content calendar for a brand or short-term rental."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.02
  - method: POST
    path: v1/welcome-book
    description: "Generate welcome book sections for a short-term rental property."
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.01
---

# Call402 by SteadyScrape

Pay-per-call data tools for AI agents. 22 lookup tools behind one x402 gateway — no accounts, no API keys, no subscriptions. An agent calls an endpoint, gets a 402 with payment terms, pays in USDC, and receives the result with a signed receipt. Failed, timed-out, or empty calls are never charged.

## Provider

- **Name:** SteadyScrape
- **Product:** Call402
- **Operator:** SteadyScrape S.R.L. (Flamingo, Santa Cruz, Guanacaste, Costa Rica)
- **Website:** https://call402.dev
- **API base:** https://api.call402.dev
- **OpenAPI:** https://api.call402.dev/openapi.json
- **MCP server:** https://api.call402.dev/mcp
- **Machine-readable price list:** https://steadyscrape.dev/prices.json
- **Contact:** hello@steadyscrape.dev
- **Category:** data

## Payment

- **Protocol:** x402 (HTTP 402)
- **Asset:** USDC
- **Networks:** Base (eip155:8453) and Solana (solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp)
- **Pricing model:** flat price per successful call; failed, timed-out, or empty calls are never settled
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
