---
name: arrow
title: "Holosol Arrow x402 Inference"
description: "Pay-per-call Arrow specialist inference over x402 v2 with 181 models, 170 specialists and 18 categories, OpenAI-compatible chat completions, automatic routing and a payer hard ceiling, settled in USDC on Solana or Base."
use_case: "Use for OpenAI-compatible LLM chat completions, coding, reasoning, structured output, translations, summarisation and specialist routing where each call is paid in USDC with a maxSpendPerCallMicroUsd ceiling."
category: ai_ml
service_url: https://holosol.xyz
openapi:
  path: openapi.json
---

Arrow is Holosol's specialist x402 inference endpoint at
`POST https://holosol.xyz/api/x402/arrow/chat`. The OpenAI-compatible request
body selects a model, category or automatic routing and MUST include
`maxSpendPerCallMicroUsd` (alias `maxSpendPerCall`) as a hard per-call ceiling.
The call costs $0.0001 USDC with x402 v2 exact or upto settlement on Solana or
Base.

Free helpers: `GET https://holosol.xyz/api/x402/arrow/models` returns the 181
lane catalogue and `POST https://holosol.xyz/api/x402/arrow/plan` returns an
unpaid route plan and quote. Both are documented in the discovery manifest at
https://holosol.xyz/.well-known/x402.json.

## Spend-aware usage

- Call `/api/x402/arrow/plan` or `/api/x402/arrow/models` first when the right
  category or lane is unclear.
- Set `maxSpendPerCallMicroUsd` to the smallest ceiling that covers the task
  (100 micro-USD is the minimum call price).
- Use `category` or `auto` rather than iterating over many models.
- Keep `max_tokens` small unless the task needs long output.
