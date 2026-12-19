---
name: rpc
title: "Holosol x402 SuperRPC"
description: "Pay-per-call Solana and EVM JSON-RPC plus Yellowstone gRPC, bridge quote and arena allocation tools over x402 v2 across 14 chains, settled per request in USDC on Solana or Base with no account or API key."
use_case: "Use for Solana or EVM JSON-RPC reads, getSlot, getAccountInfo, eth_blockNumber, eth_getLogs, archival queries, gRPC access, cross-chain bridge quotes, and LP arena allocation previews with per-call USDC payment."
category: compute
service_url: https://holosol.xyz
openapi:
  path: openapi.json
---

Holosol x402 SuperRPC exposes JSON-RPC and x402 tool routes for Solana and 13 EVM
chains: `/rpc`, `/evm/ethereum`, `/evm/base`, `/evm/arbitrum`, `/evm/optimism`,
`/evm/polygon`, `/evm/avalanche`, `/evm/bnb`, `/evm/monad`, `/evm/sei`,
`/evm/xlayer`, `/evm/hyperevm`, `/evm/elysium`, `/evm/robinhood`, `/grpc`,
`/api/x402/arena/allocate` and `/api/x402/bridge/quote`.

Every paid route answers with an x402 v2 402 challenge. Base64 PAYMENT-REQUIRED
advertises USDC on Solana mainnet (and Base plus other EVM chains), so the `pay`
CLI can settle calls on Solana. Pricing starts at $0.0001 per call. Routing,
method weights and discovery metadata are published at
https://holosol.xyz/.well-known/x402.json and https://holosol.xyz/openapi.json.

## Spend-aware usage

- Send one JSON-RPC call per request; avoid polling loops.
- Prefer narrow reads such as eth_blockNumber or getSlot before larger queries.
- Use the bridge quote and arena allocate routes only when the task needs them.
- Preflight with an unpaid POST to read the live 402 price before signing.
