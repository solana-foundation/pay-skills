---
name: apix402data
title: "x402Pilot"
description: "80 live AI-agent data, Solana DeFi, crypto security, and x402 Trust Oracle endpoints: Jupiter quotes, Solana tx decoder, pre-scored new launches, Rug Radar, web search, SEC EDGAR, and Polymarket."
use_case: "Use when an agent needs Solana Jupiter quotes, Solana tx decoding, pre-scored new token launches, EVM/Solana rug-pull audits, live web search, SEC filings, Polymarket odds, or x402 verification."
category: data
service_url: https://apix402data.com
version: v1
openapi:
  path: openapi.json
---

**x402Pilot (`apix402data.com`)** is a multi-chain x402 v2 AI-agent data, Solana DeFi, crypto security, and Trust Oracle platform with **57 paid endpoints** settling USDC natively on **Solana mainnet** (via PayAI) as well as Base, Polygon, and Arbitrum.

## Key Capabilities

- **Solana DeFi & Security Suite:** Keyless Jupiter swap quotes (`/api/solana/jupiter-quote`, `$0.002`), plain-English Solana transaction decoding (`/api/solana/tx-decode`, `$0.002`), live Rug-Radar-scored new launches (`/api/solana/new-launches`, `$0.003`), SPL token risk (`/api/solana/token-risk`), wallet holdings (`/api/solana/wallet-holdings`), priority fees (`/api/solana/priority-fee`), and Solana JSON-RPC (`/api/rpc`).
- **Multi-Chain Honeypot & Rug-Pull Radar:** AI-powered EVM & Solana honeypot detector (`/api/security/rug-radar`, `$0.005`) combining GoPlus, Honeypot.is, RugCheck, DexScreener, and GPU risk tagging.
- **Web, News & Company Intelligence:** Live multi-engine web search (`/api/search`), 75+ RSS news aggregation (`/api/news`, `/api/crypto/news`), SEC EDGAR company financials & filings (`/api/company`), and clean markdown extraction (`/api/clean-url`).
- **Prediction Markets & x402 Trust Oracle:** Polymarket live odds (`/api/markets/polymarket`), DeFi yields, whale flows, and 135,000+ probed x402 endpoints with Ed25519 JWKS attestations.

## Spend-aware usage

- Use free `/api/*/check` endpoints and `GET /health` before spending on paid lookups.
- Batch up to 20 queries/tickers in `/api/search` or `/api/company` (`$0.002` per item, up to `$0.04` max per 20-item batch).
- Pass `limit`, `max_risk_score`, and `fields` to keep responses compact.
- All paid calls settle only on HTTP `< 400` responses (zero charge on errors).
