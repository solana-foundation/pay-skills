---
name: trader-data
title: "PNL Trader Data"
description: "Crypto trader data by name: Hyperliquid perps and memecoin leaderboards, one trader's public record, side-by-side comparisons, recent moves and calls, trending memecoins, token prices and OHLCV bars, and Hyperliquid funding and open interest."
use_case: "Use for finding top Hyperliquid or memecoin traders, checking or comparing a trader's PnL, seeing which memecoins are trending or being called and by whom, and reading Solana token prices, candles, launch counts or Hyperliquid funding."
category: finance
service_url: https://pnl.social
openapi:
  path: openapi.json
---

[PNL](https://pnl.social) reads crypto traders and the coins they trade, and
answers by the trader's name instead of a wallet address. Reach for it when a
question is about people ("who are the top Hyperliquid traders this week",
"compare these two traders", "who called this coin") as well as about a market.

Every path is a `GET` and costs $0.01 in USDC per call over x402 v2, paid on
**Solana mainnet** or on Base. A `402` answer carries the terms, so a request
without a payment shows the price first. A read that finds nothing is not
charged.

## Which read answers what

| Question | Path |
|---|---|
| Top Hyperliquid perps traders by PnL; with `market`, the largest open positions in that market first | `/x402/v1/hyperliquid/top-traders` |
| Top memecoin traders, or top pump.fun traders | `/x402/v1/solana/top-traders` |
| One trader's public record | `/x402/v1/traders/{handle}` |
| 2 to 20 traders side by side | `/x402/v1/compare/traders` |
| Which memecoins are trending, or hot right now | `/x402/v1/memecoins/trending`, `/x402/v1/memecoins/hot` |
| The newest memecoin calls, or each coin's share of the calls | `/x402/v1/calls/feed`, `/x402/v1/calls/mindshare` |
| What ranked memecoin traders just bought, sold or called | `/x402/v1/moves/ranked-traders` |
| One Solana memecoin: market, callers, risk flags | `/x402/v1/memecoins/token` |
| A Hyperliquid market's mark price, funding and open interest | `/x402/v1/hyperliquid/quote` |

## Spend-aware usage

- Get a trader's handle from a leaderboard first, then ask for that one trader. Handles are written as PNL's boards show them, with or without the `@`.
- Use `/x402/v1/compare/traders` for two or more traders: one call answers for up to 20 handles.
- Use `/x402/v1/solana/prices` for several tokens: one call takes up to 25 mint addresses.
- Every call costs the same and there are no pages, so ask for the full `limit` at once.
- Use `/x402/v1/memecoins/token` before `/x402/v1/memecoins/history` or `/x402/v1/memecoins/candles` when a snapshot is enough.
