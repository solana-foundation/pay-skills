---
name: data
title: "GlyphTools"
description: "Live data for agents, paid per call: weather, air quality, domain and DNS lookups, email and sanctions checks, company records, web pages as Markdown, PDF text, news, crypto and stock quotes, exchange rates, geocoding and public holidays."
use_case: "Use for current facts a model cannot know: weather at a place, a domain's registration or DNS, whether an email or company checks out, the text of a web page or PDF, news, token and stock prices, exchange rates and holidays."
category: data
service_url: https://api.glyphcall.com
openapi:
  path: openapi.json
---

GlyphTools sells single lookups with no account: an unpaid request answers 402 with the price, and the same request
paid in USDC (x402 or MPP) returns the data. Most lookups cost $0.002; the dearest listed here cost $0.01. A failed
call is not charged. The full catalogue, with several hundred more tools, is at https://api.glyphcall.com/openapi.json.

## Spend-aware usage

- Use `page/find` with a question instead of reading a whole page when only one part is needed.
- Send `city`, or `lat` and `lon`, with weather and air quality calls; an empty call answers for a default place.
- Read the price in the 402 answer before paying; reuse a result instead of asking again.
