---
name: vault
title: "Ratum Vault"
description: "Stateless Solana SPL Token vault discovery, unsigned atomic Init/Withdraw transaction builder, and live on-chain SHA-256 verification for Ratum immutable Lean 4 vaults."
use_case: "Use when an agent needs provably safe Solana SPL Token custody, time-locked treasuries, unsigned vault init or withdraw transactions, live vault balances, or on-chain program SHA-256 verification."
category: finance
service_url: https://api.ratum.xyz
version: v1
openapi:
  path: openapi.json
---

Ratum (`raTm2F2agsf3k66D9daJbbF65LcdYvopt166dasnWGe`) is an immutable, formally verified SPL Token vault on Solana Mainnet written in Lean 4 and compiled directly to certified sBPF v3 (`9,880 B`, 7/7 theorems, `0 sorry`).

This API is completely stateless and non-custodial: write endpoints return unsigned base64 Solana transactions that the agent signs and broadcasts locally.

## Spend-aware usage

- Call `GET /v1/verify` (free) once to confirm on-chain SHA-256 (`52063ab9e9f1ffcdba172453d20193ca8aa9329f1ac941c3a1529a2f75f08b81`) and immutability before funding vaults.
- Cache vault PDA addresses returned by `POST /v1/tx/init` or `GET /v1/vaults/{authority}` rather than polling on every turn.
- Use `unlockSlot: "0"` for standard operating vaults and a future slot for time-locked escrow payouts; never use `18446744073709551615` (`u64::MAX`) for recoverable funds (proven permanently unwithdrawable).
