---
name: x402-verify
title: "OLEG x402 Verification API"
description: "Pay-per-request security, compliance, and DevOps verification API with 89 deterministic audit endpoints covering Solidity, Kubernetes, Docker, NGINX, OpenAPI, and IAM configs, returning structured JSON scores, grades, verdicts, and findings."
use_case: "Use for automated smart-contract audits, Kubernetes/Docker/NGINX/IAM config verification, secret-leak scanning, SBOM/license checks, OpenAPI diffing, and deterministic pre-deploy security checks paid per request via x402 Base USDC."
category: security
service_url: https://x402.fored.id
openapi:
  path: openapi.json
---

Deterministic, machine-paid security and infrastructure verification API operated
by OLEG Profit OS (`https://x402.fored.id`). Exposes 159 OpenAPI-documented
endpoints covering Solidity smart contracts (UUPS proxies, ERC-4626 vaults, DeFi price
oracles, EIP-712 permits), cloud and DevOps configs (AWS IAM/S3, Kubernetes RBAC, Helm,
Docker Compose, NGINX, Caddyfile, OpenSSH, systemd, GitLab CI, Cloudflare Wrangler),
API specs (OpenAPI diff, GraphQL, gRPC/Protobuf, webhook HMAC), and supply-chain checks
(`.env` secret leaks, `package-lock.json`, SBOM licenses, Regex ReDoS).

Each endpoint returns a deterministic JSON verdict (`ok`, `score`, `grade`, `verdict`,
`findings`, `checkedAt`) gated by x402 HTTP 402 micropayments in USDC on Base (`eip155:8453`).

## Spend-aware usage

- Inspect `openapi.json` first and call only the specific verifier route matching the
  artifact under review instead of sweeping unrelated endpoints.
- Submit minimal, self-contained config or contract snippets per request to avoid
  unnecessary retries.
- Reuse cached verification verdicts when the input artifact hash has not changed.
