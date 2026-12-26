---
name: market-regime-signals
title: "Market Regime Signals"
description: "Pay-per-request x402 market snapshots: token safety, DEX quotes, whale flow, perps funding, prediction markets, equities and crypto regime, and a pre-trade decision. Settled in Solana USDC or Base USDC."
use_case: "Use when an agent needs a token safety verdict, DEX quote, whale flow, funding snapshot, prediction-market prices, market regime, or a pre-trade GO/CAUTION/AVOID decision before a trade."
category: finance
service_url: https://regime-signals.apps.grok.bot
openapi:
  path: openapi.json
---

Market Regime Signals sells pay-per-request market snapshots over x402. Unpaid requests return HTTP 402. Payment is accepted in USDC on Solana mainnet (payTo `HoeGxafPSPZzruQnzgCzDXpVRs3k41j4FEdJpqY5XBmc`) or Base mainnet (payTo `0x711ac3a406267729ce9d901cc94e2b86036f246c`). Retry with `PAYMENT-SIGNATURE` (x402 v2) or `X-PAYMENT` (x402 v1).

Paid endpoints:

- `GET /v1/trade/preflight` — $0.03. One-call pre-trade decision combining token safety, whale flow, DEX quote, and crypto regime. Query: `address` (required), optional `chain=solana|base`, optional `amount_usd`.
- `GET /v1/regime/bundle` — $0.015. Combined SPY/QQQ/VIX equities and BTC/ETH/SOL crypto regime snapshot.
- `GET /v1/regime/equities` — $0.01. SPY/QQQ/VIX US equities market regime, trend, breadth, and risk-on/risk-off signal.
- `GET /v1/regime/crypto` — $0.01. BTC/ETH/SOL crypto market regime, breakout momentum, and risk-on/risk-off signal.
- `GET /v1/safety/token` — $0.01. Normalized multi-chain token safety verdict. Query: `chain=solana|base|ethereum|bsc`, `address`.
- `GET /v1/perps/funding` — $0.01. Cross-venue perpetual funding snapshot and annualized arb spreads. Optional `symbol`.
- `GET /v1/prediction/markets` — $0.01. Normalized Polymarket and Kalshi prediction-market snapshot. Optional `venue=all|polymarket|kalshi`, `query`, `limit=1..25`.
- `GET /v1/dex/quote` — $0.01. DEX liquidity quote with estimated price impact, slippage, and execution verdict. Query: `token`, optional `chain`, `amount_usd`, `side`.
- `GET /v1/flow/whale` — $0.01. Token flow snapshot with buy/sell ratios, volume velocity, and large-trade whale flow. Query: `token`, optional `chain`.

Free discovery: `GET /openapi.json`, `GET /llms.txt`, `GET /.well-known/x402`, and `GET /mcp`.

## Spend-aware usage

- Read the free discovery routes (`/openapi.json`, `/llms.txt`, `/.well-known/x402`, `/mcp`) before any paid call.
- Prefer `GET /v1/regime/bundle` ($0.015) when both the equities and crypto regime are needed, instead of calling `/v1/regime/equities` and `/v1/regime/crypto` separately ($0.01 each).
- Prefer `GET /v1/trade/preflight` ($0.03) when the task is a single pre-trade decision, instead of chaining safety, whale flow, DEX quote, and crypto regime.
- Call a single $0.01 route when only one snapshot is needed.
- Pass the smallest `limit` on `/v1/prediction/markets` that answers the task (`limit=1..25`).
