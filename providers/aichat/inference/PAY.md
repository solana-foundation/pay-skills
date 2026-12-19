---
name: inference
title: "aichat.fyi x402 Inference Gateway"
description: "Pay-per-call AI inference over x402 v2 with OpenAI-compatible chat completions, Anthropic-compatible messages and an OpenRouter-compatible gateway, covering 181 model lanes at a flat $0.0001 USDC per call on Solana or Base."
use_case: "Use for OpenAI chat completions, Anthropic Messages API calls, OpenRouter-style model access, multimodal prompts and vision requests where each call is paid per request in USDC on Solana mainnet with no API key."
category: ai_ml
service_url: https://aichat.fyi
openapi:
  path: openapi.json
---

aichat.fyi exposes three x402 v2 paid inference routes:
`POST /api/x402/chat` (OpenAI-compatible chat completions),
`POST /api/x402/messages` (Anthropic-compatible messages) and
`POST /api/x402/openrouter` (OpenRouter-compatible gateway). All 181 model
lanes are selected through the `model` field on these shared URLs.

Each route costs $0.0001 USDC per call, gasless on Solana or Base. Discovery
metadata is published at https://aichat.fyi/.well-known/x402.json and
https://aichat.fyi/openapi.json.

## Spend-aware usage

- Keep `max_tokens` small for simple checks and reuse non-streaming calls.
- Pick the native API shape (chat, messages or openrouter) that matches your
  existing client to avoid conversion calls.
- Read the free model catalogue at https://aichat.fyi/v1/models before calling.
- Preflight with an unpaid POST to read the live 402 terms before signing.
