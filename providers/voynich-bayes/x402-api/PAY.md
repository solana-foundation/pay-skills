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

## Paid Endpoints (USDC)

| Endpoint | Price (USDC) | Description |
| :--- | :--- | :--- |
| `GET /api/token-check/{address}` | `$0.005` | Fast Base token risk verdict & liquidity check |
| `GET /api/blob/{slot}` | `$0.005` | EIP-4844 blob telemetry, KZG commitments & digests |
| `GET /api/base-tx/{tx_hash}` | `$0.008` | Base mainnet tx receipt & gas cost calculator |
| `GET /api/extract?url=...` | `$0.008` | Clean web page text & link extraction |
| `GET /api/github-summary?repo=...` | `$0.010` | GitHub repository metadata & summary |
| `GET /api/domain-intel?domain=...` | `$0.010` | Domain DNS, SSL & risk intelligence |
| `GET /api/pdf?url=...` | `$0.012` | Remote PDF parsing & text extraction |
| `GET /api/youtube-transcript?url=...` | `$0.012` | YouTube video transcript extraction |
| `GET /api/token-deep/{address}` | `$0.015` | Deep Base token security & 24h market analysis |
| `GET /api/project-audit?domain=...&github=...` | `$0.030` | Composite domain + GitHub security audit |

Free discovery endpoints: `GET /sample`, `GET /catalog`, `GET /health`, `GET /.well-known/x402`.

## Spend-aware usage

- Inspect `/sample` or `/catalog` (both free) before making paid calls.
- Start with `/api/token-check/{address}` (`$0.005`) before calling `/api/token-deep/{address}` (`$0.015`).
- Pass exact target URLs or contract addresses in query/path parameters to avoid `422` validation errors.
