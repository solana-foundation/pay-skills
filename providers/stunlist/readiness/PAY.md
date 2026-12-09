---
name: readiness
title: "StunList"
description: "Trust and readiness checks for x402 and agent services: preflight a seller's 402 terms and payTo before paying, grade or audit a site's AI-agent readiness, signed attestations and monitoring."
use_case: "Use before paying an unknown x402 endpoint (verdict consistent, review or do_not_pay), to grade or audit a site for agent readiness, fix llms.txt or OpenAPI gaps, or monitor an x402 endpoint for downtime."
category: security
service_url: https://stunlist.com
version: v1
openapi:
  path: openapi.json
---

StunList is the trust and readiness layer for the agent economy. Paid routes use x402 v2 and accept USDC on Solana or Base. Prices are fixed per call. Free routes need no payment and no key.

## When an agent should reach for it

- Before paying an x402 endpoint you have not used before: `GET /x402/preflight?url=<endpoint>` ($0.002) fetches that endpoint's 402 (it never pays it) and checks the terms you are about to sign: canonical USDC mint, mainnet vs testnet, valid payTo, integer price, whether the seller's own `/.well-known/x402` lists the endpoint and payTo, and the seller domain's readiness grade. The verdict is `consistent`, `review` or `do_not_pay`. If no 402 terms are found, you are not charged.
- To check a site for agent readiness: `GET /x402/audit?url=` ($0.05), `GET /x402/verified-review?domain=` ($1, signed 30-day attestation), `POST /x402/grade-pack` ($3, up to 50 domains).
- To fix gaps: `GET /x402/fix-kit?domain=` ($2) or `GET /x402/fix-kit/llms-txt?domain=` ($0.05). Drafts are for review, not a certification. Unreadable homepage: not charged.
- To track change: `GET /x402/watch?domain=` ($0.01) and `GET /x402/fix-proof?domain=` ($0.05, charged only if the score improved).
- To check a seller's record: `GET /x402/proof-lookup?seller=` ($0.01, recorded purchase tests; no recorded test returns 400 before payment).
- For sellers: `GET /x402/alerts?endpoint=&webhook=` ($1, 30 days of downtime alerts) and `GET /x402/seller-attestation?url=` ($2, signed seller attestation, valid 30 days).
- `POST /x402/spotlight` ($9) publishes a Spotlight listing on stunlist.com.

## Spend-aware usage

- Start with the free `GET /api/preflight-lite?url=<endpoint>`: it returns StunList's last cached preflight verdict and never contacts the seller. Pay for `/x402/preflight` only when you need a fresh live check.
- `GET /api/grade?url=` is a free grade of one site; pay for an audit or a Verified Review only when you need the signed report.
- Invalid input is refused with HTTP 400 or 422 before any payment is requested.

## Discovery

- MCP server (28 tools, no auth): https://stunlist.com/mcp
- x402 discovery: https://stunlist.com/.well-known/x402
- Agent docs: https://stunlist.com/llms.txt
