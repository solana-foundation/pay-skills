---
name: market-research
title: "Solana Intelligence"
description: "Deterministic Solana market research reports for AI agents, paid per request in USDC via x402: price-move investigation, downside risk, return correlation and liquidity analysis with verifiable receipts."
use_case: "Use when an agent needs evidence before a Solana market decision: why a token moved, how deep the 7-day drawdown is, whether two assets moved together, or how volume compares with on-chain reserves."
category: finance
service_url: https://solanaintelligence.pro
version: v1
openapi:
  path: openapi.json
---

Solana Intelligence sells frozen, reproducible market reports — not live
quotes. Every purchase starts with an exact x402 quote (HTTP 402) naming
the micro-USDC amount, network, recipient and expiry, plus the hash of
the report that will be delivered. Settlement is USDC on Solana mainnet;
delivery follows independent on-chain confirmation and carries a
PAYMENT-RESPONSE receipt.

Four reports: market investigation (0.05 USDC), historical downside
risk (0.025), return correlation (0.015) and liquidity analysis (0.01).
Data comes from CoinGecko with observation timestamps and SHA-256
history digests, so an agent can cite exactly what it bought.

## Spend-aware usage

- Start with the cheapest report that answers the question: liquidity or
  correlation before a full investigation.
- Every purchase requires an `Idempotency-Key` header: 32 random bytes
  encoded as 64 lowercase hex characters, generated once per purchase
  and reused on every retry; a timeout never requires a second payment.
- Check the quote amount, network and recipient before signing.
- For free discovery, use the hosted MCP server and the daily research
  archive before paying for a fresh report.
