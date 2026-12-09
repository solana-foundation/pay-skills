---
name: x402-verify
title: "OLEG x402 Verification API"
description: "Pay-per-request security, compliance, and DevOps verification API with 242 deterministic audit endpoints covering Solidity, Kubernetes, Docker, Terraform, OpenAPI/MCP, Tempo MPP, and IAM configs, returning structured JSON verdicts and findings."
use_case: "Use for automated smart-contract audits, Kubernetes/Docker/Terraform/IAM config verification, secret-leak scanning, SBOM/license checks, OpenAPI-to-MCP linting, and pre-deploy security checks paid per request via x402 USDC."
category: security
service_url: https://x402.fored.id
openapi:
  path: openapi.json
---

Deterministic, machine-paid security and infrastructure verification API operated
by OLEG Profit OS (`https://x402.fored.id`, v2.32.0). Exposes 242 OpenAPI-documented
paid endpoints (plus 479 Streamable HTTP MCP tools at `/mcp`, Tempo MPP discovery
at `/.well-known/mpp.json`, and A2A 0.3.0 at `/a2a`) covering Solidity smart contracts
(UUPS proxies, ERC-4626 vaults, Base ERC-20 approvals/Permit2, DeFi price oracles), cloud
and DevOps configs (AWS IAM/S3, Kubernetes RBAC & NetworkPolicy, Terraform state secrets,
Docker SBOM, NGINX, GitHub Actions), API & agent specs (Tempo MPP manifests, `llms.txt`,
OpenAPI-to-MCP lint, AI agent guardrails, WebAuthn/FIDO2 passkeys, gRPC TLS/retry policies).

Each endpoint returns a deterministic JSON verdict (`ok`, `score`, `grade`, `verdict`,
`findings`, `checkedAt`) gated by x402 / Tempo MPP HTTP 402 micropayments in USDC on Base (`eip155:8453`).

## Security & sensitive-input warning

- **Never submit real wallet entropy, private keys, seed phrases, or live production credentials** to `/api/bip39-entropy-checksum` or any other secret-bearing validation route. HTTPS encrypts data in transit, not from the receiving server. Use synthetic or test-only vectors exclusively.

## Spend-aware usage

- Inspect `openapi.json` first and call only the specific verifier route matching the
  artifact under review instead of sweeping unrelated endpoints.
- Test free sample endpoints (`/api/sample/*`) before committing paid calls when validating integration.
- **Caching policy:** Reuse cached verdicts by input hash **only** for pure deterministic
  content checks (static config/code/manifest linters). For live network, fee, token-holder,
  DNS/TLS, or website checks, enforce a short freshness TTL or issue a fresh request so
  agents do not act on stale state.
