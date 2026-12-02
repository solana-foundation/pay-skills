---
name: firewall
title: DISCO Solana Risk-Firewall
description: Sub-second deterministic Solana token risk screening (allow, warn, or block) with flat metrics, canonical PumpSwap LP graduation proofs, launch-insider dump detection, and deployer rug history.
use_case: Pre-swap risk screening for Solana AI trading agents, bots, and autonomous wallets before executing token swaps.
category: security
service_url: https://trydisco.net
openapi:
  path: openapi.json
---

# DISCO Solana Risk-Firewall

DISCO screens Solana SPL and Token-2022 mints before a trade executes and returns a deterministic `allow` | `warn` | `block` decision, a 0–100 score, ordered machine-readable `riskCodes`, and flat numeric metrics in ~550 bytes.

## Why DISCO

- **Empirical, outcome-calibrated memecoin dump detection:** Rules are calibrated against live 15m/1h/4h/24h outcomes published at `GET https://trydisco.net/v1/track-record`, catching post-dump traps where creators or launch insiders already unloaded their allocation (`launch_dumped.*`) while pruning signals that invert on real pump.fun data.
- **Agent-first speed and compactness:** Direct Helius RPC + DEX Screener hot path with 60-second shared caching (~180ms cached, ~110ms cold on verified blue chips, ~600–950ms cold on fresh launches; never stalls behind 10-second third-party scanners).
- **One unified call replacing three specialist APIs:** On-chain canonical PumpSwap bonding-curve graduation proofs + real non-zero holder counts + launch-block insider exit forensics + creator prior-rug history in one request.
- **Zero-signup machine checkout:** Pay `$0.005` USDC per call on Solana mainnet via x402 V2 (`GET /v1/x402/firewall/solana/{mint}`), or use a standard API key (`GET /v1/firewall/solana/{mint}`).

## Endpoints

- **Pay-per-call (x402 V2, `$0.005` USDC on Solana mainnet):**
  `GET https://trydisco.net/v1/x402/firewall/solana/{mint}`
- **API key or unauthenticated sandbox (6 distinct coins/day free):**
  `GET https://trydisco.net/v1/firewall/solana/{mint}`
- **Developer docs & OpenAPI 3.1:**
  `https://trydisco.net/docs/firewall` · `https://trydisco.net/v1/x402/openapi.json` (x402-only) · `https://trydisco.net/v1/openapi.json` (all routes)

## Spend-aware usage

1. **Use the default compact payload** (~550 bytes) to minimize both token context and bandwidth. Only append `?include=evidence` when a human operator asks for full per-check explanations and raw observed rows.
2. **Call once right before swap execution** — do not poll every token in a scanner feed or watchlist before a trade candidate is selected.
3. **Gate on `action === 'block'`** (or `action !== 'allow'` for strict policies) and inspect `riskCodes` and `metrics` (`liquidityUsd`, `top10Pct`, `insidersHeldPct`, `creatorSoldPct`, `insidersSoldPct`) rather than re-querying multiple providers.
4. **Skip re-checking the same mint within the 60-second cache window:** Responses include `cached` and `checkedAt`; reuse your own in-flight decision for 60 seconds instead of paying twice for identical snapshots.
5. **Respect `429` / `503` backoff:** If upstream RPC is temporarily busy, pause retries rather than looping paid calls.
