---
name: solana
title: "x402 Bazaar: Solana token safety, wallet checks and safe swaps"
description: "Pay-per-call safety checks for Solana agents: SAFE/CAUTION/AVOID verdicts on any SPL mint, a GO/HOLD/STOP pre-trade gate, honeypot and LP-lock checks, wallet delegate audit, stablecoin payment check and a guarded Jupiter swap. No API keys."
use_case: "Use before an agent buys a Solana token, signs a swap or accepts a payment: rug, honeypot and authority checks, sellability, LP lock, holders, price, wallet delegate audit, real-or-fake USDC, and a policy-checked unsigned Jupiter swap (or STOP)."
category: finance
service_url: https://402.com.tr
openapi:
  path: openapi.json
---

x402 Bazaar checks Solana tokens, wallets and incoming stablecoin payments before an agent acts on them. Every endpoint is a single GET, paid per call over x402 in USDC on Solana mainnet (Base USDC is also accepted). Calls that cannot read their primary source fail with an error and are not charged.

Start with `sol-token-verdict` ($0.03): one SAFE / CAUTION / AVOID verdict for any SPL mint, combining mint and freeze authority, Token-2022 extensions (permanent delegate, transfer hook, default-frozen, transfer fee), sellability through Jupiter, RugCheck and LP lock.

`sol-safe-swap` ($0.04) checks and then swaps in one call: it runs the verdict on the token you buy, applies your policy (`minVerdict`, `maxTradeUsd`, `maxSlippageBps`, `allowTokens`), and on GO returns Jupiter's best route as an unsigned transaction after decoding it (you pay the fee, only Jupiter and system programs run, exactly the amount and mints you asked). On STOP it names the rule that failed and returns nothing to sign. We never hold funds. `amount` is in whole tokens of the token you sell (`sell=USDC&buy=SOL&amount=10` sells 10 USDC), not base units.

`sol-wallet-audit` ($0.03) lists every address that can move a wallet's tokens without a new signature (SPL and Token-2022 delegates, foreign close authorities), with the revoke command for each. `sol-stablecoin-accept-check` ($0.03) tells an agent whether a payment is real USDC / USDT / PYUSD / USDG / EURC or a lookalike, whether the issuer froze the payer's account, and, with `tx`, whether the transfer landed.

## Spend-aware usage

- Call `sol-token-verdict` first; only call the single-factor endpoints (`sol-token-risk`, `sol-sellability`, `sol-lp-check`, `sol-holder-concentration`) when you need the detail behind a CAUTION.
- Use `sol-pre-trade-gate` for a GO / HOLD / STOP decision with a recommended maximum size, or `sol-pre-trade-bundle` when you want every factor in one paid call instead of four.
- Use `sol-safe-swap` instead of verdict + a separate quote when you intend to trade: it is one call and the transaction it returns is already checked.
- `sol-price` and `sol-liquidity` are the cheapest reads ($0.01–$0.02) when you only need market data.
- For discovery, `sol-new-pairs` lists new pools without a safety screen; run `sol-token-verdict` before buying. `sol-safe-launches` adds a fast mint-level safety screen; run `sol-pre-trade-gate` on candidates before trading.
- Run `sol-wallet-audit` once when an agent starts using a wallet, not before every trade.

## Responses

All paid responses are JSON `{ service, data, ... }` with an Ed25519 signature in the `x-sig` headers.

- `sol-safe-swap` `data`: `decision` (`GO` | `STOP`), `reason`, `checks[]` (`{ rule, ok, detail }`, the failed rule on STOP), and on GO `quote` (`sellAmount`, `buyAmount`, …) plus `transaction` (`{ encoding: "base64", versioned: true, data, lastValidBlockHeight }`, the unsigned transaction for the `taker` to sign); `transaction` is `null` on STOP.
- `sol-token-verdict` `data`: `verdict` (`SAFE` | `CAUTION` | `AVOID`, or `UNKNOWN` when a key source cannot be read, which is not charged), `confidence`, the `reasons`, and `recommendedMaxSizeUsd`.
- `sol-pre-trade-gate` `data`: `gate` (`GO` | `HOLD` | `STOP`) with the `verdict`, the `reasons` and `recommendedMaxSizeUsd`. `sol-pre-trade-bundle` uses the same `gate` field and adds `checks` (safety, holders, market).
- `sol-wallet-audit` `data`: `verdict` (`clean` | `review` | `action_required`) and the `grants` behind it.
- `sol-stablecoin-accept-check` `data`: `decision` (`ACCEPT` | `REVIEW` | `REJECT`) with each of the `checks`.
