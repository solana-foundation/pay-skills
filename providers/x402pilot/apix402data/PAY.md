---
name: apix402data
title: "x402Pilot"
description: "77 live AI-agent data, crypto security, and x402 Trust Oracle endpoints returning structured JSON: web search, SEC EDGAR filings, Polymarket odds, whale flows, Solana/EVM Rug Radar, and 135k+ probed x402 APIs."
use_case: "Use when an agent needs live web search, SEC company intelligence, Solana or EVM honeypot and rug-pull audits, DeFi yields, whale flows, Polymarket markets, or pre-flight x402 endpoint verification."
category: data
service_url: https://apix402data.com
version: v1
openapi:
  path: openapi.json
---

**x402Pilot (`apix402data.com`)** is a multi-chain x402 v2 AI-agent data, crypto security, and Trust Oracle platform with 54 paid endpoints settling USDC natively on **Solana mainnet** (via PayAI) as well as Base, Polygon, and Arbitrum.

## Key Capabilities

- **Web, News & Company Intelligence:** Live multi-engine web search (`/api/search`), 75+ RSS news aggregation (`/api/news`, `/api/crypto/news`), SEC EDGAR company financials & filings (`/api/company`), and clean markdown URL extraction (`/api/clean-url`).
- **Solana & EVM Token Security:** AI-powered Honeypot & Rug-Pull Radar (`/api/security/rug-radar`, `$0.005`), Solana SPL token risk (`/api/solana/token-risk`), wallet holdings (`/api/solana/wallet-holdings`, `/api/evm/wallet-holdings`), and priority fee telemetry (`/api/solana/priority-fee`).
- **DeFi, Prediction Markets & RPC:** Polymarket live odds (`/api/markets/polymarket`), DeFi yield matrix (`/api/defi/yield-matrix`), whale flows (`/api/crypto/whale-flows`), trending/newest pools, and multi-chain RPC (`/api/rpc`).
- **x402 Trust Oracle:** Pre-flight verification across 135,000+ probed x402 endpoints (103,000+ verified alive, 31,000+ dead or bad actors quarantined) with Ed25519 JWKS attestations (`/.well-known/x402pilot-jwks.json`).

## Spend-aware usage

- Use free `/api/*/check` endpoints and `GET /health` before spending on paid lookups.
- Batch up to 20 queries/tickers in a single `/api/search` or `/api/company` call instead of making sequential single requests.
- Pass `limit` and `fields` to request only the fields needed for your task.
- All paid calls settle only on HTTP `< 400` responses (zero charge on errors).
