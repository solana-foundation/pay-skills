---
name: data
title: "MadeOnSol"
description: "Pay-per-request Solana and Robinhood Chain trading intelligence: KOL wallet trades and leaderboards, token risk scores, holders, bundle share, cap tables, top traders, candles, wallet PnL and Pump.fun deployer alerts as JSON."
use_case: "Use for tracking KOL and smart-money wallet trades, hot or trending memecoins, token risk and holder checks, bundle and sniper detection, wallet PnL and positions, Pump.fun almost-bonded tokens and deployer reputation on Solana."
category: finance
service_url: https://madeonsol.com
openapi:
  path: openapi.json
---

MadeOnSol sells 39 x402 endpoints of Solana and Robinhood Chain trading data, without API keys or subscriptions. Coverage includes a live trade feed and PnL leaderboards for 1,000+ tracked KOL wallets, KOL coordination signals, hot and trending tokens, token risk scores with named factors, buyer quality, holder censuses, bundle share, cap tables, top traders, 1-minute candles and order flow, wallet PnL, positions and trades, Pump.fun almost-bonded tokens, deployer alerts and deployer bond-rate trajectories.

USDC prices range from $0.005 to $0.02 per request. Solana routes (`/api/x402/*`) settle in USDC on Solana mainnet. Robinhood Chain routes (`/api/x402/rhc/*`) also accept USDC on Solana, or USDG on Robinhood Chain at $0.04 per request. Every endpoint lists its exact offers in the 402 challenge and in https://madeonsol.com/.well-known/x402.

## Spend-aware usage

- Start with `/api/x402/kol/feed` or `/api/x402/kol/tokens/hot` ($0.005-$0.01) to find active tokens, then call per-token endpoints only for the mints you care about.
- Use `/api/x402/tokens/{mint}/risk` for a single risk verdict before paying for deeper holder, bundle-share or cap-table reads.
- Use `/api/x402/token/{mint}` for a one-call price, market cap and liquidity snapshot instead of chaining candles and flow.
- Keep `limit` query parameters as small as the task allows.
- Solana mints are base58; Robinhood Chain tokens and wallets are 0x addresses on the `/rhc/` routes.
