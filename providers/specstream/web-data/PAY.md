---
name: web-data
title: "SpecStream"
description: "Live web search, page extraction, company enrichment, sanctions screening, EU DORA subprocessor lookups, link graph intelligence, and structured B2B dataset queries paid per call via x402 v2."
use_case: "Use for cited web search, clean page extraction, company enrichment, OFAC and global sanctions checks, EU DORA subprocessor lookups, domain authority and backlink checks, and structured B2B registry queries paid per call in USDC."
category: data
service_url: https://api.specstream.ai
openapi:
  path: openapi.json
---

SpecStream is the live web data engine for teams and AI agents. Every route in this catalog accepts x402 v2 exact payments in USDC on Base (`eip155:8453`), Arbitrum (`eip155:42161`), and Polygon (`eip155:137`) with no account or API key required.

## Available x402 endpoints

All 23 routes return HTTP 402 with a `PAYMENT-REQUIRED` header describing the exact USDC price and supported EVM networks, and accept the signed authorization in `PAYMENT-SIGNATURE`:

* Web search (`GET /v1/web-search`, $0.007) and page extraction (`POST /v1/extract`, $0.002)
* Link graph intelligence: `POST /v1/x402/authority` ($0.002), `/v1/x402/backlinks` ($0.01), `/v1/x402/anchors` ($0.01), and `/v1/x402/site-intel` ($0.025)
* Company and compliance intelligence: `POST /v1/x402/enrich-company` ($0.05), `/v1/x402/sanctions-screen` ($0.05), `/v1/x402/subprocessors` ($0.05), and `GET /v1/data/dora/subprocessors` ($0.05)
* Structured B2B registry queries ($0.10 per call, up to 25 sourced rows): `/v1/x402/find-companies`, `/v1/x402/companies-using`, `/v1/x402/commercial-permits`, `/v1/x402/funded-startups`, `/v1/x402/fda-letters`, `/v1/x402/trucking-carriers`, `/v1/x402/public-tenders`, `/v1/x402/global-sanctions`, `/v1/x402/investors`, `/v1/x402/manufacturers`, `/v1/x402/store-locations`, `/v1/x402/fda-510k-predicates`, plus `GET /v1/x402/data-page` ($0.002)

Machine discovery metadata is published at https://api.specstream.ai/.well-known/x402 and full documentation lives at https://specstream.ai/x402.

## Spend aware usage

* Use `GET /v1/web-search?speed=fast` when low latency matters and you do not need full page passages.
* Pass up to 100 domains in a single `POST /v1/x402/authority` call instead of making one call per domain.
* For EU DORA lookups (`GET /v1/data/dora/subprocessors?domain=...`), domains with no tracked subprocessor list return 404 before any payment is requested.
* Cap `limit` on backlink and dataset queries to only the rows your agent needs.

## Payment rails note

All 23 endpoints currently settle x402 v2 exact payments in USDC on Base, Arbitrum, and Polygon (EVM networks). Solana rails are not yet enabled on these endpoints.
