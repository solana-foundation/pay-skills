---
name: crypto-data
title: "Syra"
description: "Pay-per-call crypto market data API for AI agents on Solana. Covers trading signals, news, sentiment, token due diligence, rug checks, DEX pairs, wallet history scans, Pyth prices, Meteora LP stats, and equity spreads, paid per request with USDC via x402."
use_case: "Use for crypto trading signals, token due diligence, rug and risk checks, latest crypto news and sentiment, DEX pair lookups, Solana wallet history scans, Pyth oracle prices, Meteora LP wallet analytics, and paid market research without an API key."
category: finance
service_url: https://api.syraa.fun
openapi:
  path: openapi.json
---

Syra is a pay-per-call crypto data API for AI agents. The endpoints in the
OpenAPI sidecar are the paid x402 routes. Each one answers HTTP 402 with a
payment challenge until settled, then returns JSON for the same request.

The 402 response lists accepted payment options. Solana mainnet USDC and Base
USDC are both offered, along with several other EVM chains. Pay one offer from
the `accepts` array and retry with the `PAYMENT-SIGNATURE` or `X-PAYMENT`
header. Wire format and signing examples live at
https://docs.syraa.fun/docs/api/x402-api-standard

Routes cover market context (`/brief/ticker`, `/news`, `/sentiment`, `/event`),
trading signals and technical indicators (`/signal`, `/indicator`, `/arbitrage`),
token due diligence (`/pumpfun/analyzer`, `/rugcheck/report`, `/meta`),
discovery lists (`/pumpfun/trending`, `/pumpfun/movers`, `/pumpfun/scout`,
`/coingecko`, `/dexscreener/pairs`, `/geckoterminal/pools`, `/defillama/tvl`),
Solana wallet and LP analytics (`/wallet/parsed-events/scan`,
`/meteora/wallet-analyze`), oracle prices and network data (`/pyth/price`,
`/insights/network-health`, `/insights/market-pulse`, `/insights/token-metrics`),
equity and tokenized stock spreads (`/spcx`, `/equity`), and chat
(`/chat/completions`).

Most listed prices are fixed per call in USD and range from $0.001 to $0.08. POST /chat/completions is metered dynamically with a $0.004 minimum, based on the selected model token rates and max_tokens budget, and the 402 response returns the exact charge.

## Spend-aware usage

- Use `/brief/ticker` to get headlines, 7-day sentiment, next events, and spot
  price for one ticker in a single $0.005 call instead of calling `/news`,
  `/sentiment`, `/event`, and a price route separately.
- Start with cheap lookups (`/pyth/price`, `/coingecko`,
  `/dexscreener/pairs`, `/geckoterminal/pools`, `/defillama/tvl` at $0.001) and
  only move to heavier analysis routes once the token or wallet is known.
- Call `/pumpfun/analyzer` or `/rugcheck/report` for one mint at a time rather
  than looping over broad candidate lists.
- `/brain` costs $0.08 and `/arbitrage` costs $0.04. Reach for them only when
  the task needs natural language tool selection or cross venue spreads.
- On `/wallet/parsed-events/scan`, cap `limit` and reuse `paginationToken`
  instead of rescanning the same address.
- Avoid polling paid routes on a timer. Prefer one fresh call per user task.
