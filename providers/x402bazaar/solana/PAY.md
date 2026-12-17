---
name: solana
title: "x402 Bazaar — Solana token safety and safe swaps"
description: "Pay-per-call token safety for Solana agents: SAFE/CAUTION/AVOID verdicts on any SPL mint, a GO/HOLD/STOP pre-trade gate, honeypot and LP-lock checks, holder concentration, new-pair screening, and a guarded Jupiter swap that checks the token and your policy first. No API keys; responses are Ed25519-signed."
use_case: "Use before an agent buys, swaps into or trusts a Solana token: rug and honeypot checks, mint/freeze authority and Token-2022 extension risks, sellability, LP lock, top-holder concentration, price and liquidity, screening new pairs and launches, and getting a checked, unsigned Jupiter swap transaction (or a STOP with the failed rule)."
category: finance
service_url: https://402.com.tr
openapi:
  path: openapi.json
---

x402 Bazaar checks Solana tokens before an agent trades them. Every endpoint is a single GET, paid per call over x402 in USDC on Solana mainnet (Base USDC is also accepted). Calls that cannot read their primary source fail with an error and are not charged.

Start with `sol-token-verdict` ($0.03): one SAFE / CAUTION / AVOID verdict for any SPL mint, combining mint and freeze authority, Token-2022 extensions (permanent delegate, transfer hook, default-frozen, transfer fee), sellability through Jupiter, RugCheck and LP lock.

`sol-safe-swap` ($0.04) checks and then swaps in one call: it runs the verdict on the token you buy, applies your policy (`minVerdict`, `maxTradeUsd`, `maxSlippageBps`, `allowTokens`), and on GO returns Jupiter's best route as an unsigned transaction after decoding it (you pay the fee, only Jupiter and system programs run, exactly the amount and mints you asked). On STOP it names the rule that failed and returns nothing to sign. We never hold funds.

## Spend-aware usage

- Call `sol-token-verdict` first; only call the single-factor endpoints (`sol-token-risk`, `sol-sellability`, `sol-lp-check`, `sol-holder-concentration`) when you need the detail behind a CAUTION.
- Use `sol-pre-trade-gate` for a GO / HOLD / STOP decision at a given trade size, or `sol-pre-trade-bundle` when you want every factor in one paid call instead of four.
- Use `sol-safe-swap` instead of verdict + a separate quote when you intend to trade: it is one call and the transaction it returns is already checked.
- `sol-price` and `sol-liquidity` are the cheapest reads ($0.01–$0.02) when you only need market data.
- For discovery, `sol-new-pairs` and `sol-safe-launches` return already-screened lists; do not verdict every new pair yourself.
