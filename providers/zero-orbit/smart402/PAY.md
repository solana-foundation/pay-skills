---
name: smart402
title: "Smart402"
description: "Solana smart-money data as JSON: a curated set of proven profitable wallets with per-wallet PnL and win-rate scores, a live smart-money activity feed, and per-token smart-money flows and holders."
use_case: "Use for tracking what profitable Solana wallets buy and sell, scoring a wallet's trading track record, checking smart-money flow into a token mint, and following or fading smart-money positioning."
category: finance
service_url: https://smart.zero-orbit.online
version: v1
openapi:
  path: openapi.json
---

Smart402 by Zero Orbit tracks a curated set of Solana wallets with proven,
verified trading profitability (realized PnL and win rate measured on-chain;
the set is re-curated against hard quality floors, never loosened). It
answers three questions as JSON: what are the proven wallets doing right
now, how good is a specific wallet's track record, and is smart money
flowing into or out of a specific token mint.

Payment is x402 USDC per call with no accounts or API keys: $0.01 on Solana
for every endpoint below (Base and Polygon settlement also accepted at the
prices in the 402 challenge). USDC on Solana settles to the operator wallet
AfRirTZ1gpb8W6Vfgx8vifFTovQhTLkUq7z1s8QsfNZg.

Endpoints (GET and POST forms of each):

- `/api/smart-money-feed` — recent buy/sell activity of the curated wallets.
- `/api/smart-wallets` — the full curated wallet set with scores (a limited free trial is available per IP).
- `/api/wallet-score` — one wallet's PnL, win rate, and activity score.
- `/api/token-smart-money` — smart-money flows and holder overlap for one token mint.

If all upstream data sources fail, the endpoint returns an honest error
rather than fabricated data; a payment that settled before such a failure
carries a single-use compensating credit for the same request, valid 24
hours.

## Spend-aware usage

- Start with `/api/smart-wallets` once to learn the set, then poll `/api/smart-money-feed` instead of re-fetching the whole set.
- Use `/api/token-smart-money` for a specific mint instead of scanning the feed and filtering client-side.
- Cache wallet scores; a wallet's track record changes slowly compared to feed activity.

Contact: hello@zero-orbit.online
