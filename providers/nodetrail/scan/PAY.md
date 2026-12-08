---
name: scan
title: "Nodetrail"
description: "Pay-per-scan on-chain token and wallet facts on 63 chains: quick, wallet and deep scans, scan trio, creator Fee-Trail, Launch Block and Payee Check reads, paid in USDC via x402 and charged only if delivered."
use_case: "Use when an agent needs a token or wallet checked before it acts: contract facts, holder spread, dev history, the first buyers of a pump.fun launch, or where a creator's claimed fees went next."
category: finance
service_url: https://nodetrail.io
version: v1
openapi:
  path: openapi.json
---

Nodetrail is on-chain token intelligence for traders and AI agents. It reads
public chain data for a token or wallet and returns facts plus a Low,
Elevated or High risk signal, and a list of what it could not check. Agents
pay per scan with the x402 protocol (v2, scheme "exact"), in USDC, from
their own wallet. The payer is only charged if the scan is delivered: the
read runs before settlement, and a bad address, an unsupported chain or a
failed read returns an error with no charge.

Endpoints (all GET, all under `service_url`):

- `/api/x402/v1/info` — prices, networks and status. Free, no payment.
- `/api/x402/v1/scan/token` — quick token scan, $0.01. `address` required;
  `chain` and `currency` optional.
- `/api/x402/v1/scan/wallet` — quick wallet scan, $0.02. Works on 20
  chains (solana, base, tron, sui, near, xrpl, ton, hedera, cardano, aptos,
  movement, injective, stacks, starknet, multiversx, algorand, icp,
  polkadot, stellar, hyperliquid).
- `/api/x402/v1/scan/dev` — deep scan, $0.03: the quick read plus the extra
  checks the chain allows.
- `/api/x402/v1/scan/trio` — quick token + wallet + deep in one payment,
  $0.05. Needs `address` and `wallet`.
- `/api/x402/v1/fee-trail` — creator Fee-Trail read, $0.05. Pass
  `coin=<pump.fun mint>` or `wallet=<creator wallet>`: claimed and
  unclaimed creator fees, and where claimed SOL went next.
- `/api/x402/v1/launch-block` — Launch Block read, $0.02. Pass
  `coin=<pump.fun mint>`: who bought in the creation slot and the next two
  slots, how much supply they took, the dev buy and the first funders.
- `/api/x402/v1/payee-check` — Payee Check, $0.02 ($0.03 with `token`).
  `address` required; `chain`, `expected`, `token` optional. Facts about the
  receiving address before you pay it, and a character-by-character
  comparison with the address you expected; never a verdict. Solana and 0x
  chains only.

Token scans cover 63 chains. If `chain` is omitted, a 40-character 0x
address is read as base, an address containing "::" as sui, and anything
else as solana.

Payment rails: every paid route quotes 7 mainnet rails — USDC on Base
(eip155:8453), Solana, Polygon (eip155:137), Arbitrum One (eip155:42161),
Arc (eip155:5042) and NEAR (near:mainnet), and USD1 on BNB Chain
(eip155:56). Read the exact amount, asset and pay-to address from the 402
quote, not from this file. Call a route with no payment to get the HTTP 402
quote (PAYMENT-REQUIRED header, base64 JSON), pay one rail, and repeat the
request with a PAYMENT-SIGNATURE header. x402 v2 only; a v1 X-PAYMENT
header returns HTTP 400 and is not charged.

Results are facts read from public chain data. Anything listed under
coverage.not_checked was not read and is not implied either way. A risk
signal is a summary of flagged facts, not a verdict, and the output is
information only, not financial advice.

Docs: https://nodetrail.io/developers/ and https://nodetrail.io/llms.txt
Contact: support@nodetrail.io

## Spend-aware usage

- Call `/api/x402/v1/info` first — it is free and confirms prices, the
  payment networks and whether scanning is open before you spend anything.
- If you need the token, wallet and deep reads for the same pair, one trio
  call ($0.05) costs less than the three calls apart ($0.01 + $0.02 +
  $0.03).
- A delivered read may be reused by the API for a few minutes
  (`data_age_s` in the result says how old it is); do not pay again for the
  same address inside that window.
- If a paid request loses its connection, repeat it with the same
  PAYMENT-SIGNATURE within 24 hours: you get the same delivered result with
  no second charge.
- An HTTP 400 means the request cannot run (bad address, unsupported
  chain) and nothing was charged — fix the input instead of retrying.
