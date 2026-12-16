---
name: intel
title: "TWZRD Agent Intel"
description: "Pre-spend seller risk for Solana and Base x402 payees: returns a wash-risk label, fleet share, payer count, tier, and score for a seller wallet from observed settlement-graph shape."
use_case: "Use when screening a Solana or Base x402 seller before paying: check wash-traded or fleet-dominated revenue, then fetch a quick seller risk score by wallet before a larger payment."
category: security
service_url: https://intel.twzrd.xyz
openapi:
  path: openapi.json
---

TWZRD Agent Intel is a pre-spend trust layer for agents paying over x402 on Solana and Base. This listing covers the $0.001 quick score only.

`GET /v1/intel/quick/{pubkey}` returns a compact seller risk card. Advisory screening evidence, not a safety verdict.
