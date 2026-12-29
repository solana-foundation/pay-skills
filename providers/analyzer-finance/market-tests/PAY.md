---
name: market-tests
title: "Analyzer Finance"
description: "31 products & 56 MCP tools for trading agents: risk checks, signals, backtests, 250-combo TP/SL sweeps, 7-venue funding, stocks, Morpho lending, Polymarket & Hyperliquid unsigned orders. From $0.005 over x402 v2 on Solana."
use_case: "Use before swapping a token, lending in Morpho, placing a Hyperliquid perp or Polymarket order, checking stock or crypto indicators, or trusting a trading rule: risk checks, signals, funding, backtests, and TP/SL sweeps."
category: finance
service_url: https://analyzer.finance
openapi:
  path: openapi.json
---

Analyzer Finance provides 31 products & services across 61 OpenAPI HTTP endpoints (28 paid `/x402/*` routes) and 56 MCP tools over x402 v2 — no account and no API key: risk checks (token, wallet, x402 seller), closed-candle signals, 7-venue perp funding, crypto and stock quotes/indicators/correlations, deterministic strategy backtests, 250-combo TP/SL sweeps, Morpho vault deposit/withdraw builders, Polymarket and Hyperliquid unsigned order builders, Relay swap quotes with warnings, and webhook alert plans.

Every paid endpoint returns HTTP `402` with a `PAYMENT-REQUIRED` challenge supporting **gasless SPL USDC on Solana mainnet** (`feePayer`-sponsored, `20,000` CUs, zero buyer SOL required) alongside 8 EVM networks.

Zero custody: Analyzer never holds keys or funds and never submits trades on the caller's behalf.

## Spend-aware usage

- Start free: call `GET /api/v1/agent-sales/catalog`, `GET /api/v1/agent-sales/products`, and `GET /api/v1/agent-sales/samples` to inspect live prices and real delivered outputs before paying.
- Call `POST /api/v1/agent-sales/strategy-preflight` (free) before running a backtest or optimization to verify candle coverage and exact USDC cost.
- Instant lookups start at `$0.005` (`gas`, `stablecoins`, `stock-quote`) and `$0.01` (`funding`, `indicators`, `movers`, `address-risk`, `seller-check`, `yields`, `lend-vaults`, `lend-position`, `prediction-search`, `stock-indicators`).
- Token risk checks, signals, correlations, `stock-correlation`, market regime, and unsigned builders (`lend-deposit`, `lend-withdraw`, `predict-order`) cost `$0.02`; multi-timeframe snapshots, 7-venue derivatives comparisons, and prediction-market price gaps cost `$0.05`.
- A historical backtest costs `$0.02` per day tested — start with a short window (e.g., 5–30 days) before running 1–2 years.
- A TP/SL optimization costs `$0.20` per day tested for 2 to 250 combinations at one flat daily rate — batch combinations into one sweep instead of running single backtests one by one.
- For frequent usage, buy a prepaid credit pack once (`$5`, `$25`, `$100` with +10% to +30% bonus) and send `X-Credit-Token`.