---
name: apix402data
title: "x402Pilot"
description: "58 paid AI-agent data, Solana DeFi, Veto402 payment firewall, crypto security, and x402 Trust Oracle endpoints: Veto402 pay.sh guard, Jupiter quotes, Solana tx decoder, pre-scored new launches, Rug Radar, web search, SEC EDGAR, and Polymarket."
use_case: "Use when an agent needs Veto402 pre-pay/pre-sign payment security, Solana Jupiter quotes, Solana tx decoding, pre-scored new token launches, EVM/Solana rug-pull audits, live web search, SEC filings, Polymarket odds, or x402 verification."
category: data
service_url: https://apix402data.com
version: v1
openapi:
  path: openapi.json
---

**x402Pilot (`apix402data.com`)** is a multi-chain x402 v2 AI-agent security, Solana DeFi, data, and Trust Oracle platform with **58 paid endpoints** settling USDC natively on **Solana mainnet** (via PayAI) as well as Base, Polygon, and Arbitrum.

## Key Capabilities

- **Veto402 Payment Firewall (`/api/x402/pay-sh-guard`, `$0.002`):** Fail-closed autonomous payment firewall for Solana `pay.sh` agents. Verifies live HTTP 402 price caps and `payTo` wallet pinning, inspects raw base64 Solana SPL transaction bytes before signing (blocking drainer opcodes and non-USDC transfers), and scans paid API responses for indirect prompt injections with Ed25519-signed ALLOW/WARN/BLOCK receipts. Live ecosystem monitor at `https://apix402data.com/veto402`.
- **Solana DeFi & Security Suite:** Keyless Jupiter swap quotes with resolved symbols and UI amounts (`/api/solana/jupiter-quote`, `$0.002`), deterministic Solana transaction decoding with exact Decimal balance math (`/api/solana/tx-decode`, `$0.002`), live Rug-Radar-scored new launches (`/api/solana/new-launches`, `$0.003`), SPL token risk (`/api/solana/token-risk`), wallet holdings (`/api/solana/wallet-holdings`), priority fees (`/api/solana/priority-fee`), and Solana JSON-RPC (`/api/rpc`).
- **Multi-Chain Honeypot & Rug-Pull Radar:** EVM & Solana honeypot detector (`/api/security/rug-radar`, `$0.005`) combining live EVM bytecode/calldata simulation, Solana SPL & Token-2022 mint/authority inspection, DEX liquidity-lock verification, and deterministic risk scoring.
- **Web, News & Company Intelligence:** Live multi-engine web search (`/api/search`), 75+ RSS news aggregation (`/api/news`, `/api/crypto/news`), SEC EDGAR company financials & filings (`/api/company`), and clean markdown extraction (`/api/clean-url`).
- **Prediction Markets & x402 Trust Oracle:** Polymarket live odds (`/api/markets/polymarket`), DeFi yields, whale flows, and 138,000+ probed x402 endpoints with offline-verifiable Ed25519 JWKS attestations (`/.well-known/x402pilot-jwks.json`).

## Spend-aware usage

- Use free `/api/*/check` endpoints, `GET /health`, and `GET /api/public/pay-sh-status` before spending on paid lookups.
- Batch up to 20 queries/tickers in `/api/search` or `/api/company` (`$0.002` per item, up to `$0.04` max per 20-item batch).
- Pass `limit`, `max_risk_score`, and `fields` to keep responses compact.
- All paid calls settle only on HTTP `< 400` responses (zero charge on errors).
