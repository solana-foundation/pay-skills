---
name: data-tools
title: "Van Born Labs Data Tools"
description: "Pay-per-call data APIs for agents: crypto token and wallet safety checks, web and SEO audits, domain and DNS lookups, company records and service health. USDC via x402."
use_case: "Use when an agent needs a quick paid lookup: token or wallet risk, site SEO audit, domain/DNS facts, company records or outage status."
category: data
service_url: https://vanbornlabs.com
openapi:
  path: openapi.json
---

Van Born Labs runs 1,199 paid pay-per-call endpoints under https://vanbornlabs.com/api/x402/v1/.
Prices start from a fraction of a cent per call, paid in USDC on Solana, Base, Polygon or Arbitrum (x402 v2).
No signup or API key. Same tools over MCP at https://vanbornlabs.com/mcp.

## Spend-aware usage

- Call the free catalog first (https://vanbornlabs.com/.well-known/x402) to pick the narrowest endpoint.
- Prefer single lookups over batch endpoints unless you need 10+ items.
- Failed upstream deliveries are not charged.
