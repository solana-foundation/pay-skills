---
name: lfgbot
title: "LFGBot"
description: "Solana wallet forensics, token scans, and market data for agents. 19 REST tools: free wallet PnL, token prices, trades, holders, bundler overlap, wallet dossiers, and multi-wallet confluence, paid per call in USDC over x402."
use_case: "Use for Solana wallet PnL and wallet profiling, token screening and risk triage, holder concentration, bundler overlap, multi-wallet mint overlap, trade feeds, OHLCV candles, and transaction summaries."
category: finance
service_url: https://lfgbot.humbledigital.net
version: v1.5.5
openapi:
  path: openapi.json
---

LFGBot is a hosted MCP server and REST API for Solana wallet forensics and token scans. Each of the 19 tools has a REST route at POST /api/tools/{tool}, and MCP clients connect to /mcp over StreamableHTTP. Results are raw data and evaluation metrics, with no buy or sell recommendations.

wallet_pnl is free and needs no payment. The other 18 tools cost $0.003 to $0.05 per call in USDC on Solana mainnet over x402 v2. There is no account and no API key.

Docs for agents: https://lfgbot.humbledigital.net/llms.txt

## Spend-aware usage

- Start with free wallet_pnl to check a wallet before paying for anything.
- Use a narrow lookup such as token_price ($0.005) or tx_summary ($0.003) when one field answers the task.
- Use token_scan ($0.02) when you need token info, price, 15m candles, top holders, and recent trades together. It covers five separate lookups in one call.
- Call token_bundlers ($0.01) only when first buyer and top trader overlap matters. token_scan does not include it.
- Reuse mint and wallet addresses across calls instead of repeating the same paid lookup.
