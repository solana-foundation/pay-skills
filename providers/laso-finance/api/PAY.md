---
name: api
title: "Laso Finance"
description: "Prepaid cards, gift cards and payouts paid in USDC. Issues U.S. and international prepaid cards, orders gift cards from a searchable catalog, sends push-to-card, bank and Venmo/PayPal payouts, and returns card numbers, balances and transactions."
use_case: "Use when an agent needs a card to pay a merchant online, a gift card for a brand, or to pay a person or business: prepaid card checkout, online purchases, gift card orders, push-to-card, bank transfers, Venmo or PayPal payouts, card balance checks."
category: finance
service_url: https://laso.finance
openapi:
  path: openapi.json
---

Laso Finance turns USDC into spending power an agent can use anywhere a card
or a bank transfer is accepted. Paid routes answer `402 Payment Required` with
an x402 challenge that accepts USDC on Solana mainnet (and on Base); the same
402 also carries an MPP challenge. Payment settles before the route runs.

## Main flows

- `GET /get-card?amount=` issues a U.S. prepaid card loaded with `amount` USD
  ($5 to $1,000). Use it for U.S. merchants paying in USD.
- `GET /order-intl-card?amount=` orders an international prepaid card for
  non-U.S. merchants or non-USD currencies, fulfilled within 24 hours.
- `GET /search-gift-cards` finds a brand, then `GET /order-gift-card` buys a
  gift card for it.
- `GET /get-push-to-card`, `GET /send-payment` and `GET /send-bank-payment`
  send money to a debit card, a Venmo/PayPal account or a U.S. bank account.
- Paid responses include an `id_token`. Send it as a Bearer token to the free
  authenticated routes: `/get-card-data` for the card number, CVV and balance,
  `/list-card-transactions`, `/get-account-balance`, `/get-payment-status`.
  `GET /auth` with a `SIGN-IN-WITH-X` header returns a token without payment,
  and `POST /auth` with `grant_type: refresh_token` renews it.

Full step-by-step instructions: https://laso.finance/SKILL.md

## Spend-aware usage

- Call the unpaid routes first: `GET /get-pricing` for fees and
  `GET /get-supported-countries` need no auth; `GET /search-merchants` (does a
  merchant accept the card?) and `GET /search-gift-cards` take the Bearer
  token from `GET /auth`.
- Issue one card per purchase for the amount the purchase needs plus fees.
  Reuse the returned `card_id` with the free card routes instead of issuing
  another card to check status or balance.
- Leftover card balance can be moved back with `POST /withdraw-card-balance`
  rather than abandoned.
- Use `GET /order-intl-card` only when the merchant is outside the U.S. or
  charges in a non-USD currency; the U.S. card is cheaper and instant.
- Every paid route takes the amount as a query parameter. Never retry a paid
  call that returned 200; poll the free status routes instead.
