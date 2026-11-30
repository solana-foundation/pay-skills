---
name: geo-probe
title: HumanShot GEO Probe
description: "HumanShot returns ChatGPT web answers and available citations and source URLs from browser sessions in South Korea, Japan, or the United States. Each request selects one region and returns a session ID for follow-ups."
use_case: "Use to compare regional ChatGPT answers, check brand mentions and cited pages in a target market, or investigate which web sources are surfaced for the same question in South Korea, Japan, and the United States."
category: search
service_url: https://humanshot.dev
version: v1
openapi:
  path: openapi.json
---

Send a JSON request to `POST /v1/chat` with a `prompt` and optionally choose `KR`, `JP`, or `US` for the region. New sessions default to `KR`. Each paid call runs one browser query in the selected region. The response contains an answer, available source metadata, and a session ID for follow-up questions.

A request costs 0.06 USDC through x402 exact on Solana mainnet. The live quote is in the `PAYMENT-REQUIRED` response header. Payment settles before the browser request runs.

Start with the region your question needs. For a comparison, send the same prompt to each relevant region as a separate paid call. A follow-up uses the original region and the same paying wallet.
