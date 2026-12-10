---
name: data
title: "SolEnrich"
description: "Solana onchain intelligence for AI agents: pre-trade token due-diligence, trenches entry/exit signals, cross-venue perps funding and basis, smart-money flows, wallet risk scoring, and StonkFun analytics."
use_case: "Use when an agent needs Solana ground truth before acting: is this token safe to trade, should I enter or exit a position, where is smart money moving, which perps venue has the best funding, or is a wallet risky."
category: finance
service_url: https://api.solenrich.com
version: v1
openapi:
  path: openapi.json
---

SolEnrich enriches Solana tokens, wallets, transactions, protocols, and perps
markets in a single paid call. Every endpoint returns structured JSON
(`format: "json"`), a deterministic natural-language briefing sized for LLM
context windows (`format: "llm"`), or both (`format: "both"`). All endpoints
are `POST /entrypoints/{key}/invoke` with a flat JSON body containing the
parameters in the OpenAPI schema, e.g. `{ "mint": "...", "format": "llm" }`
(a `{ "input": { ... } }` envelope is also accepted). 52 paid endpoints plus
1 free (`stonk-pairs`); prices range $0.001–$0.25 USDC per call.

Payment rails & verification:

- **x402 (default)** — settle per request in USDC on Solana mainnet (fee payer
  covered) or Base.
- **Solana MPP Session Channels** — send `X-Payment-Protocol: mpp-session` on
  any paid route (or inspect `GET /mpp/sessions`) to open a reusable Solana
  payment channel and pay per call via off-chain cumulative vouchers. Also
  powers the metered Position Guard SSE stream (`POST /streams/position-watch`)
  monitoring 1–10 held mints for LP pulls, whale exodus, and exit-signal flips.
- **Ed25519 provenance receipts** — every HTTP 200 response emits
  `X-SolEnrich-Receipt` and `X-SolEnrich-Signature` headers verifiable against
  `GET /.well-known/signing-key.json`.

What it offers, by task:

- **Pre-trade token safety** — `due-diligence` ($0.02) bundles token metadata,
  mint/freeze authority, holder concentration (HHI), whale activity, slippage
  estimates, transfer tax, and risk flags into one SAFE/CAUTION/RISKY verdict.
  `enrich-token-light` ($0.002) and `enrich-token-full` ($0.004) cover lighter
  single-token checks.
- **Trenches (entry & exit)** — one trade lifecycle: `runner-scan` (fresh
  tokens accelerating), `trenches-check` (vet one mint with velocity,
  smart-money, and attention signals), `exit-signal` (EXIT/DERISK/HOLD sell
  verdict for a held token), `trenches-scan` (ranked three-signal composite),
  `attention-momentum` (accelerating agent interest ahead of price), and
  `audace-intent-check` (pre-execution swap intent guard).
- **Cross-venue perps & basis** — `perps-cross-venue-funding`,
  `perps-venue-comparison`, `perps-basis-signal`, and `xstock-basis` normalize
  funding/borrow APR, open interest, skew, and round-trip execution cost across
  Jupiter Perps, Adrena, Flash, Phoenix, Hyperliquid, and dYdX v4.
- **Wallet intelligence & identity** — `enrich-wallet-light`/`-full` return
  holdings, DeFi activity, behavioral labels, and a 7-factor risk score;
  `wallet-link-check` tests whether two wallets share an owner; `wallet-graph`
  maps funding clusters; `copy-trade-signals` scores realized trading PnL, win
  rate, and Sharpe.
- **Smart money & whales** — `whale-watch` (top-holder accumulation vs
  distribution), `smart-money-flow` (spot accumulation by proven winners),
  `smart-money-trenches` (vetted winners buying fresh launches), and
  `hyperliquid-smart-money`.
- **Discovery, signals & alerts** — `new-tokens`, `trending-signals`,
  `consensus-signal`, `feed-latest`, `check-alerts`, `protocol-profile`, and
  `query` (natural-language router).
- **StonkFun reward coins** — `stonk-gems`, `stonk-reward-risk`,
  `stonk-screener`, `stonk-yield`, `stonk-yield-batch`, `stonk-quote`,
  `stonk-alerts`, `stonk-creator`, `stonk-market-pulse`, `stonk-launch-intel`,
  `stonk-launch-preflight`, and free `stonk-pairs`.

## Spend-aware usage

- Start with `-light` variants ($0.002) or `parse-transaction` ($0.001);
  escalate to `-full` or `due-diligence` ($0.02) when the light read flags risk.
- `due-diligence` already bundles token + holders + whales — do not call those
  separately beforehand.
- Pass `format: "llm"` for compact briefings when feeding an LLM context window.
- Results are cached server-side (30s–10min depending on data type); avoid
  re-polling faster than the cache TTL.
- For high-frequency loops or multi-mint monitoring, open a Solana MPP session
  channel (`GET /mpp/sessions`) or use `batch-enrich` for 3+ addresses.
