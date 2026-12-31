---
name: compatibility
title: "Compatify"
description: "Product compatibility verdicts for consumer electronics, printer ink and PC parts: whether one accessory works with one device. Verified verdict where available, with a confidence score and its source; says plainly when there's no data."
use_case: "Use before a purchase or recommendation to check that a charger, cable, case, screen protector, watch band, dock, SSD, ink cartridge or PC component fits a specific phone, laptop, printer or motherboard, or to answer a \"will this work with that\" question."
category: data
service_url: https://api.compatify.io
openapi:
  path: openapi.json
---

Compatify answers one question: does accessory X work with device Y? Each answer
is a verdict with a confidence score, the source behind it and when it was last
verified. A pair with no record on file comes back without a verdict.

- `POST /v1/query` takes the question in plain language and works out both products.
- `GET` or `POST /v1/compatibility` takes a device and an accessory by identifier.
- `GET /v1/printer-compatibility` checks one cartridge against one printer.
- `GET /v1/pc-compatibility` checks two PC components against each other.
- `GET /v1/compatible-accessories` lists the accessories that work with one device.
- `GET /v1/compatible-cartridges` lists the cartridges that fit one printer.
- `GET /v1/compatible-pc-components` lists the PC parts that work with one part.
- `GET /v1/laptop/compatible-accessories` lists the docks, hubs and chargers that
  work with one laptop.

Pay per request in USDC over x402, with no account or API key. The live 402 on
each route carries its price, and `GET https://api.compatify.io/v1/pricing` lists
them all without payment.

## Spend-aware usage

- Use `/v1/query` when you only have product names; it needs no identifier lookup.
- Reuse the identifiers an answer returns in later `/v1/compatibility` calls.
- `/sandbox/v1/compatibility` and `/sandbox/v1/query` answer sample pairs for free.
