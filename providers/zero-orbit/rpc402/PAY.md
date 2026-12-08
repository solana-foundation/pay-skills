---
name: rpc402
title: "RPC402"
description: "Composed multi-chain read APIs for 15 chains: chain status, wallet balances, token balance and supply, transaction and block lookups, event logs, contract info, ENS resolution, and address profiles."
use_case: "Use for reading live chain state without running nodes: wallet and token balances, transaction receipts, block data, event logs, contract metadata, and ENS lookups across EVM chains and Solana."
category: compute
service_url: https://rpc.zero-orbit.online
version: v1
openapi:
  path: openapi.json
---

RPC402 by Zero Orbit composes raw node reads into single-call JSON answers
across 15 read chains: ethereum, solana, base, polygon, arbitrum, optimism,
bsc, avalanche, robinhood, monad, sonic, berachain, sei, hyperevm, and
megaeth. Each chain was admitted through a ground-truth accuracy benchmark;
the methodology and per-field results are published on the service's
benchmark page.

Payment is x402 USDC per call with no accounts or API keys: $0.002 on
Solana for every standard endpoint and $0.005 on Solana for the composed
address-profile bundle (Base and Polygon settlement also accepted at the
prices in the 402 challenge). USDC on Solana settles to the operator wallet
AfRirTZ1gpb8W6Vfgx8vifFTovQhTLkUq7z1s8QsfNZg.

Endpoints (GET and POST forms of each):

- `/api/chain-status` — block height/number, chain id, gas price, health (a limited free trial is available per IP).
- `/api/token-balance` — one ERC-20 or SPL token balance for an address (a limited free trial is available per IP).
- `/api/wallet-balances` — native plus token balances for a wallet.
- `/api/token-supply` — total and circulating supply figures for a token.
- `/api/tx-lookup` — transaction status, receipt, and decoded summary.
- `/api/block-lookup` — block header and contents by number or hash.
- `/api/event-logs` — contract event logs for an address and range.
- `/api/contract-info` — contract metadata: bytecode presence, proxy and verification signals.
- `/api/ens-resolve` — ENS name resolution and reverse checks (Ethereum reads).
- `/api/address-profile` — composed bundle: balances, token positions, and identity signals for one address in a single call.

If all upstream RPC sources fail, the endpoint returns an honest error
rather than fabricated data; a payment that settled before such a failure
carries a single-use compensating credit for the same request, valid 24
hours.

## Spend-aware usage

- Prefer `/api/address-profile` ($0.005) over separate balance and token calls when you need a full picture of one address — it is cheaper than the parts.
- Ask for the exact chain and address; broad event-log ranges cost the same per call but return truncated data, so page narrowly.
- Cache chain-status and token-supply briefly; they change at block cadence, not per second.

Contact: hello@zero-orbit.online
