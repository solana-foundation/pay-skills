---
name: firewall
title: DISCO Solana Risk-Firewall
description: Deterministic Solana pre-swap token risk screening (allow, warn, or block) with SPL authority checks, canonical PumpSwap LP proofs, launch-insider exits, deployer history, and vamp cluster telemetry.
use_case: Pre-swap risk screening for Solana AI trading agents, bots, and autonomous wallets before executing token swaps.
category: security
service_url: https://trydisco.net
openapi:
  path: openapi.json
---

# DISCO Solana Risk-Firewall

DISCO screens Solana SPL and Token-2022 mints before a trade executes and returns a deterministic `allow` | `warn` | `block` decision, a 0–100 score, ordered machine-readable `riskCodes`, flat numeric metrics, and decoupled vamp cluster telemetry in ~750 bytes.

## Why DISCO

- **Transparent 24h track record:** Publishes a live 24h outcome report card at `GET https://trydisco.net/v1/track-record`. Core `bundled_buys` pool/curve lines and `launch_dumped` curve/7d+ gating are calibrated against 1h/24h pump.fun outcomes while newer heuristics (`creator_history.*`, `cluster`) remain provisional as short-horizon (`15m`/`4h`) outcomes accumulate.
- **Agent-first speed and compactness:** Direct Helius RPC + DEX Screener hot path with 60-second shared caching (never blocks behind slow third-party scanners) and a compact default JSON payload (~750 bytes).
- **One unified call:** Combines SPL mint/freeze authority & Token-2022 extension checks, on-chain canonical PumpSwap bonding-curve LP graduation proofs, real non-zero holder counts, launch-block insider exit checks, deployer history from DISCO's log, and vamp/cluster dilution telemetry (`cluster` field & `LIKELY_VAMP` flag) in one request.
- **Zero-signup machine checkout:** Pay `$0.005` USDC per call on Solana mainnet via x402 V2 (`GET /v1/x402/firewall/solana/{mint}`), or use a standard API key (`GET /v1/firewall/solana/{mint}`).

## Endpoints

- **Pay-per-call (x402 V2, `$0.005` USDC on Solana mainnet):**
  `GET https://trydisco.net/v1/x402/firewall/solana/{mint}`
- **API key or unauthenticated sandbox (6 distinct coins/day free):**
  `GET https://trydisco.net/v1/firewall/solana/{mint}`
- **Developer docs & OpenAPI 3.1:**
  `https://trydisco.net/docs/firewall` · `https://trydisco.net/v1/x402/openapi.json` (x402-only) · `https://trydisco.net/v1/openapi.json` (all routes)

## Spend-aware usage

1. **Use the default compact payload** (~750 bytes) to minimize both token context and bandwidth. Only append `?include=evidence` when a human operator asks for full per-check explanations and raw observed rows.
2. **Call once right before swap execution** — do not poll every token in a scanner feed or watchlist before a trade candidate is selected.
3. **Gate on `action === 'block'`** (or `action !== 'allow'` for strict policies) and inspect `riskCodes` and `metrics` (`liquidityUsd`, `top10Pct`, `insidersHeldPct`, `creatorSoldPct`, `insidersSoldPct`) rather than re-querying multiple providers.
4. **Skip re-checking the same mint within the 60-second cache window:** Responses include `cached` and `checkedAt`; reuse your own in-flight decision for 60 seconds instead of paying twice for identical snapshots.
5. **Respect `429` / `503` backoff:** If upstream RPC is temporarily busy, pause retries rather than looping paid calls.
