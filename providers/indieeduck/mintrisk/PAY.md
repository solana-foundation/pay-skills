---
name: mintrisk
title: "MintRisk"
description: "MintRisk returns Solana token risk data: risk score with flags, mint and freeze authorities, top holder concentration, DEX liquidity, and dev launch history. Paid per request in USDC on Base or Solana mainnet via x402; free tier included."
use_case: "Use for Solana token risk checks, rug and scam screening, mint or freeze authority lookups, holder concentration, DEX liquidity, and dev launch history before buying or swapping a token."
category: finance
service_url: https://mintrisk.netlify.app
openapi:
  path: openapi.json
---

MintRisk is an x402 API for Solana token risk. Each endpoint takes a `mint` query parameter (base58 Solana mint address) and returns JSON.

- `GET /api/mint-risk` — full report (risk score + flags, authorities, holders, liquidity, dev history), $0.005 USDC.
- `GET /api/risk` — risk score and flags, $0.001 USDC.
- `GET /api/holders` — top holder concentration, $0.001 USDC.
- `GET /api/liquidity` — DEX liquidity and pools, $0.001 USDC.
- `GET /api/dev` — dev wallet balance and launch history, $0.001 USDC.
- `GET /api/authority` — mint/freeze authority state, $0.001 USDC.

Payment: x402 v2, USDC on two rails — Base (`eip155:8453`) and Solana mainnet (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`). The 402 challenge offers both in `accepts`; pick either one.

- Base: USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, payTo `0xfC9b2aDFa0105CB6B3DA8E5EFA51191a2458C008`, EIP-3009 `TransferWithAuthorization` payload.
- Solana mainnet: SPL USDC mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, payTo `BKkiUb59rTc6UoJgQWfGnynPLEe2kDP8vwDr43VHu54g`, `extra.feePayer` (and `transactionVersions`) provided in the challenge; payload is `{"transaction": "<base64 signed transaction>"}`.

A free tier (2 requests per 10 minutes per IP) is available on `/api/mint-risk`, and paid callers receive a 402 challenge with `PAYMENT-REQUIRED` that can be settled without an account. Data comes from Solana RPC and Jupiter; no API key is required.

## Spend-aware usage

- Use `GET /api/mint-risk` for a single full screening of a token.
- Use `GET /api/authority` or `GET /api/liquidity` when only one check is needed — cheaper than the full report.
- Check `/api/risk` first when screening several tokens and fetch the full report only for the ones that look risky.
- Calls are idempotent per mint; cache results for a few minutes.
