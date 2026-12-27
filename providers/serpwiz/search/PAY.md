---
name: search
title: "SerpWiz"
description: "SerpWiz.com is the cheapest Google Search API: $0.1125/1K queries. Real-time Google Search and Google Maps results as JSON: organic results, ads, top stories, knowledge panel, related keywords, and places with ratings, reviews, phones, hours."
use_case: "Use for live Google SERP lookups, keyword and competitor research, rank checks for a domain or local business, local business and place discovery, lead lists with phones and websites, and grounding LLM answers on current Google results."
category: search
service_url: https://api.serpwiz.com/v1
version: v1
openapi:
  path: openapi.json
---

SerpWiz returns real-time Google Search and Google Maps results as JSON.

- `GET /google/search` returns organic results, ads, top stories, knowledge
  panel, related keywords, and pagination (`q`, `gl`, `hl`, `page`, `tbs`).
- `GET /google/maps` returns places (up to 200 per request) with address,
  coordinates, rating, review count, phone, website, place ID, and opening
  hours. Reviews, photos, and popular times are available as options.
- `GET /google/rank` and `GET /google/maps/rank` find where a domain or
  business ranks for a keyword.
- `GET /account` and `GET /usage` are free and report balance and usage.

```
GET https://api.serpwiz.com/v1/google/search?q=coffee&gl=us&hl=en
GET https://api.serpwiz.com/v1/google/maps?q=coffee+shops+in+seattle&num=10
X-API-Key: sw_live_...
```

## Payment model

The search endpoints are **not** pay-per-call. Payment happens once, up front,
through a single x402 endpoint that sells prepaid credit:

- `POST /x402/topup?amount=1.125` returns **402 Payment Required** until it is
  paid. It accepts USDC on **Solana** or Base, over x402 v1 (body + `X-PAYMENT`)
  and v2 (`PAYMENT-REQUIRED` header + `PAYMENT-SIGNATURE`). This is the only
  operation marked with `x-payment-info` in the OpenAPI spec.
- A paid top-up returns an API key with prepaid credit at $0.1125 per 1,000
  queries: $1.125 = 10,000 queries, $11.25 = 100,000, $112.50 = 1,000,000. No
  account or signup is needed. The key is shown once, so store it right away.
  Credit is valid for 12 months.
- Search, Maps, rank, batch, and account endpoints authenticate with the
  `X-API-Key` header (or `Authorization: Bearer`). Without a key they return
  **401**, and with an empty balance they return 402 as an error, not as an x402
  challenge. A successful Search or Maps request uses 1 query. Failed requests
  are free.
- To add credit to an existing key, call the top-up again with that key in
  `X-API-Key`.

Docs: https://serpwiz.com/docs/x402

## Spend-aware usage

- Start with the smallest top-up ($1.125 = 10,000 queries) unless the task
  clearly needs more. Credit lasts 12 months, so a larger top-up you don't need
  just sits unused.
- Keep the API key from the first top-up and reuse it. Paying again creates
  another key when you could have topped up the same account with
  `X-API-Key`.
- Check the balance before you top up with `GET /account`, which is free.
- On Search, Maps, and batch creation, add `dry_run=true` to validate a key
  and parameters without using queries. Rank calls do not support dry runs.
- One Search or Maps request uses 1 query whatever the result count. Set
  `num` on Maps to what the task needs, and use `fields` to trim the response.
- `GET /google/rank` uses 1 query per results page it fetches, up to `depth`,
  so keep `depth` low when the domain probably ranks near the top.
- Retrying failed requests costs nothing, but cache successful results and
  don't repeat the same query in one task.
