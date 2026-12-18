---
name: radar
title: "RadarBG"
description: "Deterministic x402 pay-per-call data and AI APIs: OpenAI-compatible chat completions, website contact finder (public emails and phones), and domain intelligence (RDAP WHOIS, DNS, SSL)."
use_case: "Use for per-call LLM chat completions, extracting public contact emails and phones from websites, and looking up domain WHOIS, DNS records and SSL certificate details; pay USDC on Base or Solana without an API key."
category: ai_ml
service_url: https://radarbg.com
version: v1
openapi:
  path: openapi.json
---

RadarBG exposes 1,170 deterministic data and AI endpoints, each priced per call
via HTTP 402 (x402) in USDC. Payments settle on Base, Arbitrum, Polygon,
Avalanche or Solana mainnet; no API key, signup or KYC is required. A 100-call
free trial key is available at https://radarbg.com/api/trial-key and a hosted
MCP server covers the full catalog at https://radarbg.com/mcp/x402-core.

## Spend-aware usage

- Use `POST /x402/ai-chat-completions` for short completions; cap `max_tokens`
  to the smallest value that answers the task and never retry a 4xx.
- Use `POST /x402/website-contact-finder-api` with one exact site URL instead of
  broad domain sweeps, and cache returned addresses per site.
- Use `POST /x402/domain-intel` once per domain and reuse the returned RDAP,
  DNS and certificate fields instead of repeating lookups.
