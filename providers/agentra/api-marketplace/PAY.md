---
name: api-marketplace
title: Agentra
description: Query blockchain transactions, balances, and token markets, search the web, and use text and data tools through 24 pay-per-request JSON APIs.
use_case: Use Agentra to check transaction status, inspect token risk or pool liquidity, retrieve source links, or summarize, extract, and classify text.
category: data
service_url: https://agentapimarket.com
openapi:
  path: openapi.json
---

# Agentra

The OpenAPI snapshot contains all 24 POST operations, their JSON parameters,
request examples, and USDC prices. For fixed prices, read `x-payment-info.price`.
For tiered text operations, read `x-payment-info.tierAmountsAtomic`; `standard`
is the default and `large` must be requested in the JSON body. Each amount uses
six decimal places in USDC. The live quote is authoritative for the chosen body.

To check the quote for a transaction status query, send the example JSON from
`POST /api/v1/transaction-status` with `Content-Type: application/json`. An unpaid
request to a ready API returns HTTP 402 and a `PAYMENT-REQUIRED` header. An x402 v2
client selects an `exact` option for native USDC and retries the same POST with
`PAYMENT-SIGNATURE`, preserving the JSON body and its headers. A `chain` field in
the body selects the blockchain to query independently of the payment network.

Agentra accepts native USDC on Base mainnet and Solana mainnet through x402 v2
`exact`. For pay.sh, select the Solana offer from the live `PAYMENT-REQUIRED`
header and use its `extra.feePayer` for the sponsored transaction. The OpenAPI
snapshot records both offers for all 24 paid endpoints. Use the current challenge
for the submitted body's price, network availability, and fee payer.

## Text input limits

| Operation | Standard (default) | Large (explicit) |
| --- | ---: | ---: |
| Text Summarization | 2,000 input tokens | 8,000 input tokens |
| Structured Extraction | 2,000 input tokens | 8,000 input tokens |
| Text Classification | 2,000 input tokens | Unavailable |

These are Agentra input-token budgets. Preflight compares the UTF-8 byte
length of the full JSON-serialized upstream request plus 64 against the selected
ceiling. The estimate includes the fixed prompt, response schema, other upstream
request fields, and JSON escaping. The check uses a byte-based estimate.
The available text length varies by operation, tier, UTF-8 encoding, and
escaping.

Send a JSON object with a nonblank `text` string and optional `tier`. Other
fields are rejected. Text may contain tabs and line breaks. The server rejects
U+0000–U+0008, U+000B, U+000C, U+000E–U+001F, and U+007F. Canonical parameters
are limited to 20,000 UTF-16 code units and the HTTP JSON body has a separate
100 KB limit.

If the estimate exceeds the selected ceiling, shorten or split the text into
separate requests. Summarization and extraction can also use explicit
`"tier": "large"` when the input fits that tier. Invalid input or a budget
violation returns HTTP 400 before payment or provider execution. Reported
upstream token usage above the tier limit returns HTTP 502 without settlement.
