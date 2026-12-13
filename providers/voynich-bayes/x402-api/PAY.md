---
name: x402-api
title: "Voynich-Bayes"
description: "Real-time Base token security, on-chain tx & EIP-4844 blob telemetry, plus web, PDF, GitHub, YouTube, and domain intelligence via x402 v2 (USDC on Base and Solana)."
use_case: "Use for Base token risk checks, DexScreener liquidity verdicts, EIP-4844 blob lookups, transaction gas receipts, GitHub repo summaries, PDF parsing, and domain audits."
category: data
service_url: https://x402.turkce-ai.com
openapi:
  path: openapi.json
---

Voynich-Bayes provides 10 pay-per-call x402 v2 endpoints accepting USDC on both Base (`eip155:8453`) and Solana (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`).

## Spend-aware usage

- Use `/sample` (free) or `/catalog` (free) to inspect response shapes before paying.
- Start with `/api/token-check/{address}` (`$0.005`) before calling `/api/token-deep/{address}` (`$0.015`).
- Pass exact target URLs or contract addresses in query/path parameters to avoid `422` validation errors.
