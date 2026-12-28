---
name: solana-token-rankings
title: "Hero Solana Token Rankings"
description: "Preview up to 100 Solana tokens for free or get up to 10,000 ranked by 24-hour USD trading volume. Each row includes the mint, name, symbol, USD price, visible volume and quality-weighted volume."
use_case: "Use for finding actively traded Solana tokens, identifying high-volume assets, comparing reported and quality-weighted trading volumes, building token watchlists and analyzing Solana market activity."
category: finance
service_url: https://x402-proxy.hero.io
openapi:
  path: openapi.json
---

# Hero Solana Token Rankings

[View the free JSON sample](https://x402-proxy.hero.io/v1/tokens/sample) to inspect the current ranking without a wallet.

| Endpoint | Result | Price |
| --- | --- | --- |
| `GET /v1/tokens/sample` | First 100 rows, or the entire ranking if shorter | Free |
| `GET /v1/tokens/top` | Full ranking of up to 10,000 rows | 0.10 USDC per request |

Both endpoints return a JSON array. Send no query parameters or request body.
Filter and paginate locally. Use the full ranking only when the sample is insufficient.

## How to read the ranking

Hero Graph supplies the rows from `solana.tokensExt`. The first row has the highest `volume24hUsd`.
For equal volumes, tokens with more liquidity in spot pools backed by verified anchors rank first.
Missing liquidity values sort last within a tie. The final tie-breaker is the mint address in ascending order.
The response omits the liquidity value and rank number. Use the array position to determine rank.

The sample and full export come from the same snapshot. The service refreshes the ranking about once a minute,
so separate requests can return different snapshots.

## Response fields

Every row contains all six keys. A missing name, symbol or qualifying price appears as `null`.

| Field | JSON type | Meaning |
| --- | --- | --- |
| `mint` | string | Solana mint address. Use this to identify a token even when symbols match. |
| `tokenName` | string or null | Current display name. |
| `tokenSymbol` | string or null | Current display symbol. |
| `priceUsd` | number or null | Latest fair USD price per displayed token, including Token-2022 display adjustments. |
| `volume24hUsd` | number | Sum of visible USD volume across retained one-minute candles over the trailing 24 hours. |
| `fairVolume24hUsd` | number | Quality-weighted USD volume that contributed to fair pricing over the same 24 hours. |

Trades can count toward visible volume even when Graph discounts or excludes them from fair volume.
In this illustrative response, the token ranks by $9,100 of visible volume. Its fair volume is $8,200.50.

```json
[
  {
    "mint": "11111111111111111111111111111112",
    "tokenName": "Example Token",
    "tokenSymbol": "EXM",
    "priceUsd": 0.42,
    "fairVolume24hUsd": 8200.5,
    "volume24hUsd": 9100
  }
]
```

## Paid requests

The full ranking uses x402 v2 with the `exact` scheme on Solana mainnet.
Use the offer in the unsigned HTTP 402 response to verify the price before paying.
Reuse the purchased snapshot for related questions.
If a signed request times out or payment confirmation is uncertain, do not start another purchase automatically.
