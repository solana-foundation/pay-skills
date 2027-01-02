---
name: carry-intel
title: "DeFi402 Carry Intel"
description: "Read-only DeFi market intelligence across Hyperliquid funding-carry verdicts, full-universe hedgeable carry scans, 170+ market anomalies, Solana Jupiter Lend 89-vault liquidation risk, Base lending risk, and x402 v2 endpoint diagnostics."
use_case: "Use for Hyperliquid funding-rate arbitrage, spot-perp carry screening, pre-trade L2 slippage checks, Solana Jupiter Lend liquidation monitoring, Base Morpho/Aave lending utilization checks, and x402 v2 endpoint compliance audits."
category: finance
service_url: https://api.defi402.xyz
version: "1.1.0"
openapi:
  path: openapi.json
---

Impersonal, read-only DeFi market intelligence and protocol diagnostics paid per
request via dual-chain x402 v2 (Solana mainnet USDC and Base mainnet USDC).

Covers Hyperliquid tracked-leg funding verdicts, full-universe spot-hedgeable
carry scans with live L2 orderbook depth and maker/taker payback days, extreme
funding and mark-vs-oracle dislocation anomalies, deterministic pre-trade hedge
veto gates, Solana Jupiter Lend 89-vault liquidation heat and risk tables, Base
Morpho Blue + Aave V3 lending utilization telemetry, and SSRF-safe x402 v2
endpoint compliance diagnostics.

Every x402 paid response carries a cryptographic provenance receipt
(`x-carry-provenance`) bound to its on-chain settlement. Read-only market data
only — does not verify operator positions, trades, or returns and does not
accept deposits.

x402 USDC payment accepted on Solana mainnet and Base mainnet.

## Prepaid credit keys (`ck_...`)

If you prefer not to sign an x402 payment on every call, call
`POST /credits/x402-topup` ($1.00 USDC via x402 `PAYMENT-SIGNATURE`) to mint a
closed-loop `$1.00` prepaid credit key.

- The `201` response returns `api_key` (a one-time `ck_...` secret — save it
  immediately; it is hashed on disk and cannot be recovered) and a ready-to-use
  `header` value (`Authorization: Bearer ck_...`).
- Spend the prepaid balance on any of the 24 paid data routes (or `POST /mcp`)
  by sending `Authorization: Bearer ck_...` (or the compatibility alias
  `X-API-Key: ck_...`). Each call debits the route's listed USD price from the
  key's balance instead of returning HTTP `402`.
- Check remaining balance at `GET /credits/balance` with the same
  `Authorization: Bearer ck_...` header. `POST /credits/x402-topup` itself
  always requires an x402 `PAYMENT-SIGNATURE` settlement.

## Spend-aware usage

- Call `GET /carry/digest/free` first (unpaid sample) to verify digest format
  before paying for live endpoints.
- Use `GET /defi/pretrade-gate?coin=HYPE&size_usd=10000` ($0.01) for a single
  asset's deterministic GO/CAUTION/VETO check instead of scanning the full
  universe with `GET /carry/opportunities` ($0.03).
- Use `GET /intel/alpha-bundle` ($0.03) when you need verdicts, top-5 Jupiter
  Lend vaults, and top-10 Hyperliquid anomalies together — cheaper and faster
  than calling `/carry/verdicts`, `/defi/jupiter-lend/heat`, and
  `/carry/anomalies` separately ($0.04 total).
- Use `GET /defi/jupiter-lend/heat` ($0.01) for aggregate liquidation-distance
  summaries; switch to `GET /defi/jupiter-lend/vaults` ($0.02) only when you
  need the full 89-vault sorted risk table.
- Use `GET /carry/digest/latest` ($0.01) for the daily settled-prints markdown
  summary rather than polling live endpoints repeatedly.
- Pass `?protocol=morpho&asset=USDC` on `GET /defi/base-lending/risk` ($0.01)
  to narrow Base lending output to the markets you care about.
