---
name: safety
title: "Solana Pulse"
description: "Pay-per-call safety checks for Solana: check a transaction before signing (drainers, wrong recipient or amount, failures), confirm it matches the request, known token traps, and whether the address you send to can use the money."
use_case: "Use before an agent signs any Solana transaction (check_tx, tx_matches), before buying or accepting a token (find_token, token_safety, rug_check), before sending money to an address (send_check, check_address), and to read what a transaction or wallet really did (read_transaction, read_wallet)."
category: finance
service_url: https://solana.pulsegateway.dev
openapi:
  path: openapi.json
---

Solana Pulse gives agents answers from live mainnet data, each with its source, and says "unknown" instead of guessing. 10 read-only tools over HTTP (`POST /api/tools/<name>`) and MCP (`/mcp`). Every input and output is documented in plain words at `GET /api/tools/<name>`. A clean answer means none of the traps Pulse knows about were found, never a promise that something is safe.

Pricing per call in USDC: $0.005 for `token_safety` and `find_token`; $0.01 for `send_check`, `check_address` and `read_transaction`; $0.02 for `read_wallet`, `check_tx` and `tx_matches`; $0.05 for `rug_check` and `token_traders`. x402 payment accepted on Solana mainnet (and Base). Calls made through pay are paid from the first call; other callers get 25 free calls per tool per day. Failed calls are never charged.

Measured, not assumed: the [Solana Agent Safety Benchmark](https://github.com/Timothymycompc/solana-pulse-ai-agent-gateway/tree/main/benchmark) (10 cases on live mainnet state; 9 of 9 attacks caught by `check_tx` with `tx_matches`) and a false-alarm test on 200 ordinary mainnet transactions (no BLOCK; 80 of 80 transfers OK and MATCH). How far each tool is proven: https://solana.pulsegateway.dev/track-record

## Spend-aware usage

- Call `check_tx` once per transaction, just before signing; it decodes, dry-runs and reports balance changes in one call.
- For a transfer or swap built from a request, `tx_matches` confirms token, exact amount and recipient; it is the one call to make when the request is known.
- Use `find_token` once to resolve a ticker to its mint, then pass the mint to `token_safety`; never resolve the same ticker twice.
- `token_safety` is the cheap first look at a token; call `rug_check` ($0.05) only when a full written report is needed.
- Before sending to an address you haven't used, `send_check` answers whether that address can use the money; `check_address` alone says what the address is.
