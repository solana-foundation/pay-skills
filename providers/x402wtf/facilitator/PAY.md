---
name: facilitator
title: "x402.wtf"
description: "x402.wtf facilitator hub for payable Solana HTTP tools. Discovery lives at /.well-known/x402 and /openapi.json. Paid POST /v1/tools/{name} calls accept Solana exact USDC or USDT and return JSON tool results after settlement."
use_case: "Use when an agent needs payable Solana HTTP tools, x402 discovery, OpenAPI routes, facilitator verify and settle, or USDC/USDT exact payment challenges from x402.wtf."
category: finance
service_url: https://x402.wtf
openapi:
  path: openapi.json
---

x402.wtf is the public hub for payable Solana tool calls and facilitator
verify/settle. Read `GET /.well-known/x402` for the resource list and
`GET /openapi.json` for the OpenAPI 3.1 document. `GET /.well-known/x402-facilitator`
remains the hub's existing facilitator descriptor.

Paid calls are `POST /v1/tools/{name}`. An unpaid request returns HTTP 402 with
Solana exact payment requirements. Present a signed payment and retry the same
request. Free discovery routes omit pricing.

The on-chain credit-provider program is a separate MPP v2 hook target.
`GET /.well-known/x402` advertises its devnet program ID
`FUHtErJXQgt9uX7txjkzy14PSaAy22cMy83HXaFuzXTW`; the mainnet program ID is
`null` because the program is not deployed on mainnet yet.
Backing tokens for that program sit in the ledger vault ATA, which is distinct
from the hub's off-chain prepaid-voucher ledger.

## Spend-aware usage

- Fetch `GET /v1/tools` once and reuse tool names instead of probing every path.
- Call `POST /v1/tools/{name}` only after reading the 402 challenge amount and mint.
- Prefer one settled call over polling unpaid challenges.
- Use `GET /supported` before selecting a network or scheme.
