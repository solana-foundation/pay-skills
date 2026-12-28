---
name: data
title: "Birdeye Data"
description: "Pay-per-request onchain market data, token analytics, and wallet intelligence. Covers token prices, OHLCV, liquidity, trades, holders, smart money, meme tokens, token security, and wallet PnL across Solana and major EVM chains, with no API key."
use_case: "Use for fetching token prices, OHLCV candles, liquidity history, holder distribution, top traders, first buyers, smart money tokens, token security checks, meme token lists, new listings, trade history, and wallet PnL or balances."
category: finance
service_url: https://public-api.birdeye.so
openapi:
  path: openapi.json
---

Birdeye Data serves onchain market data, token analytics, and wallet intelligence over x402. It covers price feeds, OHLCV, liquidity, holders, smart money, meme tokens, trade history, token security, and wallet PnL without an API key.

Every request costs a flat $0.003, batch endpoints included. Payment is in USDC on Solana mainnet. WebSocket streams need a standard Birdeye Data API key and are not available over x402.

## Spend-aware usage

- Use batch endpoints such as `/x402/defi/multi_price` for several tokens. One batch call costs the same as one single-token call.
- Use `/x402/defi/token_overview` for a full token snapshot in one call instead of chaining price, volume, and metadata calls.
- Use `/x402/defi/v3/search` to resolve an unknown name or symbol to an address before calling token endpoints.
- Use `/x402/defi/v3/price/stats/single` for price changes over several timeframes instead of repeated historical price calls.
- Use `/x402/defi/token_trending` and `/x402/defi/v2/tokens/new_listing` for discovery, then switch to direct lookups once the address is known.
