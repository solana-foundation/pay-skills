---
name: radar402
title: "Radar402"
description: "Live token verdict and safety card: send a token contract or Solana mint and get a 0-100 scored verdict (SAFE to EXTREME RISK) with honeypot, authority, holder, liquidity, and deployer signals."
use_case: "Use for pre-trade token safety checks, rug and honeypot screening, deep or forensic due-diligence reports on EVM or Solana tokens, and risk-scoring a mint before buying, swapping, or recommending it."
category: security
service_url: https://pro.zero-orbit.online
version: v1
openapi:
  path: openapi.json
---

Radar402 by Zero Orbit returns a live token verdict and safety card for any
EVM token contract or Solana mint. Every call re-reads live sources
(DexScreener, GoPlus, honeypot.is, RugCheck, public RPC) and returns a score
from 0–100 with a verdict band (SAFE, CAUTION, HIGH RISK, EXTREME RISK), a
per-signal breakdown (honeypot and taxes, mint/freeze authority, holder
concentration, liquidity, LP lock, deployer track record, insider clusters,
sell simulation), the sources used, and a confidence rating. If every live
source fails, the API returns a clearly marked degraded card — a score is
never fabricated.

Analysis covers ethereum, base, arbitrum, optimism, polygon, bsc, avalanche,
and solana. Payment is x402 USDC per call with no accounts or API keys:
$0.005 on Solana for the verdict card, $0.09 on Solana for the Deep and
Forensic report tiers (Base and Polygon settlement also accepted at the
prices in the 402 challenge). USDC on Solana settles to the operator wallet
AfRirTZ1gpb8W6Vfgx8vifFTovQhTLkUq7z1s8QsfNZg.

Endpoints (GET and POST forms of each):

- `/api/token-verdict` and `/api/token-radar-score` — verdict + safety card (identical handler and pricing).
- `/api/token-deep-report` — the card plus holder analysis, deployer dossier, LP lock detail, wash-trading metrics, contract deep checks, and a narrative summary.
- `/api/token-forensic-report` — the Deep report plus forensic-grade holder and deployer investigation.

A degraded premium report records one free compensating re-call for the same
tier, chain, and token within 24 hours.

## Spend-aware usage

- Use the micro verdict card ($0.005 on Solana) as the default screen; only escalate to Deep or Forensic when the micro card leaves a real question open.
- Pass the token contract or mint address, not a symbol — symbols are rejected in live mode.
- Cache verdicts for a few minutes per token instead of re-calling in a loop; the underlying signals move slowly except around launches.

Contact: hello@zero-orbit.online
