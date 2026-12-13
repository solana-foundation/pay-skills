---
name: rpc
title: "Holosol"
description: "Zero-signup 14-chain Solana and EVM JSON-RPC, WebSocket, Yellowstone gRPC, and 10G snapshot gateway with dynamic break-even pricing and auto-chunked 100x+ limits over x402 v2."
use_case: "Use for Solana mainnet and 13 EVM chain JSON-RPC reads, transaction submission, large auto-chunked getMultipleAccounts or eth_getLogs queries, and pay-per-call x402 RPC without API keys."
category: compute
service_url: https://holosol.xyz
openapi:
  path: openapi.json
---

Zero-signup 14-chain JSON-RPC gateway serving Solana Mainnet (`POST /rpc`) and 13
EVM chains (`POST /evm/{chain}`: `base`, `ethereum`, `arbitrum`, `optimism`,
`polygon`, `avalanche`, `bnb`, `monad`, `sei`, `xlayer`, `hyperevm`, `elysium`,
`robinhood`).

Free probe methods (`getHealth`, `getVersion`, `eth_chainId`) return HTTP 200 at
zero cost. Paid JSON-RPC calls return HTTP 402 with a base64 `PAYMENT-REQUIRED`
header using x402 v2 dynamic break-even pricing (starting at $0.0001 per standard
read in USDC on Solana or EVM). Supports 100x+ auto-chunked limits (10k
`getMultipleAccounts`, 10k `getSignaturesForAddress`, 500k `eth_getLogs`, 500-call
JSON-RPC batches).

## Spend-aware usage

- Use `getHealth`, `getVersion`, or `eth_chainId` for free liveness checks before
  sending paid reads.
- Combine multiple account lookups into a single `getMultipleAccounts` call or
  JSON-RPC batch instead of looping single-account requests.
- Pass `dataSlice` or narrow block ranges on `eth_getLogs` and
  `getProgramAccounts` to keep auto-chunk counts minimal.
- Reuse session vouchers when making repeated high-frequency calls from the same
  agent workflow.
