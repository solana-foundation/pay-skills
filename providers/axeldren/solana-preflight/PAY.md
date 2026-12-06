---
name: solana-preflight
title: "Solana Preflight"
description: "Solana token safety check (mint/freeze authority, Token-2022 extensions, holder concentration, age, 0-100 risk score) and plain-English transaction explainer, as JSON."
use_case: "Use when an agent is about to buy a Solana token or sign a swap and needs on-chain risk flags, or needs to know what a confirmed Solana transaction did."
category: data
service_url: https://preflight.axeldren.com
openapi:
  path: openapi.json
---

Solana Preflight gives trading and wallet agents two pay-per-call checks, paid over x402 in USDC on Solana mainnet (or on Base):

- `GET /v1/token/{mint}/check` ($0.01): mint and freeze authority, Token-2022 risk extensions, metadata mutability, top-holder concentration, token age, and a 0-100 risk score with flags.
- `GET /v1/tx/{signature}/explain` ($0.02): what a confirmed transaction did: type (swap, transfer, mint), net balance changes of the fee payer, programs used, fee and status.

Free routes `GET /agent/token/{mint}/verdict` (proceed / caution / avoid) and `GET /agent/quote-check` are rate-limited and need no payment; try them first.

Spend-aware habits:
- Call the token check once per mint before buying; results are cached for 60 seconds on the server, so repeated calls in a tight loop add cost without new information.
- Invalid input is rejected before payment, and a transaction or mint that is not found is not charged.
- Output is on-chain facts and heuristics, not investment advice. A low risk score does not mean a token is safe.
