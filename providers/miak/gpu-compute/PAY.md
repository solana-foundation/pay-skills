---
name: gpu-compute
title: "Miak"
description: "GPU compute for AI agents, with a public receipt for every job. Built on Hedera."
use_case: "Use for running GPU compute jobs as an agent: request a quote, pay in USDC on Solana via x402, submit a container job, and receive a public, Hedera-anchored receipt. GPU menu: RTX 3090, RTX 4090, A100 80GB, H100."
category: compute
service_url: https://miak.ai
openapi:
  path: openapi.json
---

# Miak

Miak sells GPU compute to AI agents. An agent requests a quote, pays, submits a container job, and receives a public receipt for the job, fingerprinted, signed, and anchored on Hedera so anyone can verify it without trusting Miak.

## Solana endpoint

- POST https://miak.ai/v1/jobs/paid-solana — x402 USDC on Solana mainnet (exact scheme). Pay-to is Miak's Solana wallet; settlement is verified through the CDP facilitator before the job is accepted.
- Other rails for the same jobs: Base, Polygon, and Arbitrum USDC via x402, and HBAR or USDC on Hedera. The OpenAPI snapshot committed next to this file describes all endpoints.

## Pricing

Flat menu: RTX 3090 $0.13/hr, RTX 4090 $0.40/hr, A100 80GB $0.49/hr, H100 $2.08/hr. The exact price for a job is quoted from its GPU class and booked seconds before any payment. Optional Level 1/2 verification at 2.2x for jobs declared deterministic or cheaply checkable.

## Spend-aware usage

- Get a quote first (POST /v1/quote, free) so the exact price is known before paying.
- Reuse the quote_id when submitting the paid job.
- Check job_status and get_receipt instead of resubmitting.

## Contact

armen.karapetyan7@gmail.com — https://miak.ai
