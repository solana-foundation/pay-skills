---
name: store-zero-verdicts
title: "Store Zero — Shorts Preflight Verdict"
description: "Signed Gate-0 verdict (PASS, FAIL_LENGTH, FAIL_SAFE_ZONE or WARN_POLICY) for a short-form video prompt, computed deterministically before a render credit is spent."
use_case: "Use before spending a render credit on a short-form video: preflight the prompt for length, safe-zone framing, and forbidden terms and get a signed PASS/FAIL verdict."
category: ai_ml
service_url: https://club.enochxii.com
openapi:
  path: openapi.json
---

Store Zero's Shorts Preflight is a deterministic Gate-0 check for
short-form video generation prompts. Before an agent spends a render
credit producing a vertical short, it can pay one cent to learn whether
the prompt will survive the pipeline's own quality gate: prompt length
against the 899-character limit, safe-zone framing for the 9:16 canvas,
and a forbidden-terms policy screen.

## What you get

`POST /verdict/shorts-preflight` with `{prompt, aspect_ratio?,
safe_zone_box?, forbidden_terms?}` returns a verdict payload:

```json
{
  "verdict": "PASS",
  "char_count": 31,
  "char_limit": 899,
  "safe_zone_ok": true,
  "violations": [],
  "fix_hints": []
}
```

`verdict` is one of `PASS`, `FAIL_LENGTH`, `FAIL_SAFE_ZONE`, or
`WARN_POLICY`. The verdict is computed deterministically on the host —
the same input always returns the same verdict, with no outbound calls
and no state mutation. On the live door the paid response additionally
carries signed receipt fields (`receipt_id`, `quote_hash`,
`asset_hash`, `payer_wallet`, `settlement_tx`, `timestamp`), and the
x402 settlement receipt travels in the `payment-response` header.

## Pricing and settlement

- **$0.01 USDC per call** (10000 atomic units), scheme `x402-exact`
  (x402 v2), per-request metering, 1 unit per call, no subscription.
- **Solana (via the Pay.sh gateway):** mainnet USDC to the dedicated
  receive-only recipient
  `AnynLc9twyH85ybL6D7S13JGqbV3vbPs2YmfLMgg4JeY`. The gateway settles
  once and forwards over loopback to the origin route on the host.
- **Base (native door, live today):** the same public URL answers
  EVM callers directly — network `eip155:8453`, USDC
  `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, recipient
  `0xA76bfb2f115c41516Aa52829A7C41c5aB828406f`.

Both doors price the same call at $0.01 and reach the same handler;
the gateway is never chained in front of the native door, so a call
is never charged twice.

## Spend-aware usage

- One call per prompt revision. The verdict is deterministic — never
  pay twice for a byte-identical prompt.
- On `FAIL_LENGTH`, trim the prompt to 899 characters or fewer
  locally before re-calling; on `FAIL_SAFE_ZONE`, adjust
  `safe_zone_box` first. `fix_hints` names the cheapest fix.
- Preflight once, at the final prompt. Drafting and iterating are
  free; only the render is expensive, and this call exists to keep
  a doomed render from ever being bought.
