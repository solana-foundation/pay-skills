---
name: quick-scan
title: ScanPay Quick Scan
description: "Run one paid static security review of a Python, JavaScript, or TypeScript snippet and receive findings and a verdict without executing the code."
use_case: "Use before merging or running an approved code snippet when you need a narrow, machine-readable security check."
category: security
service_url: https://scanpay-ob3w.onrender.com
version: v1
openapi:
  path: openapi.json
---

# ScanPay Quick Scan

Submit one approved, sanitized code snippet to `POST /api/v1/scan/quick` for a static review and a verdict. Use the x402 challenge as the authoritative quote. The verified quote is 0.02 USDC on Solana mainnet or Base.

Avoid secrets and production data. Send only the smallest snippet needed. The response is a review aid, not a guarantee that code is safe. The example illustrates response format rather than offering a free scan.
