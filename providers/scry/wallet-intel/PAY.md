---
name: wallet-intel
title: "Scry Wallet Intelligence"
description: "Solana wallet screening, SOL balance changes, funding sources, deployer history and priority fees. Responses include coverage and freshness information. Pay per request with x402."
use_case: "Check a Solana wallet before a deeper lookup, trace its funders, compare wallets, screen up to 25 addresses, inspect a token launch or estimate priority fees for a transaction."
category: finance
service_url: https://scry.solanahub.de
openapi:
  path: openapi.json
---

# Scry Wallet Intelligence

Solana wallet screening, SOL balance changes, funding sources, deployer history and priority fees. Responses include coverage and freshness information. Pay per request with x402.

## Before paying

For one wallet, check `GET /x402/coverage/{address}` for free. For SOL PnL, use `?product=pnl&max_age_hours=24` if a day is your maximum acceptable age. If you need a number, request the paid PnL route with `?require_numeric=true&max_age_hours=24`. A missing value is unknown. A SOL deposit alone does not establish a trading gain.

Use Quick-Flag for a single cached screen. For a batch, send `{"addresses":["<address>"]}` to Wallet Screen with 1 to 25 wallet addresses. The full per-request charge applies even to a partial batch. Compare the total cost of single calls and the batch before buying. The batch includes a limited Quick-Flag view and SOL PnL where available.

Read `GET /x402/products.json` and `GET /x402/freshness-sla.json` for context. Review the current 402 offer, network, recipient, asset and amount against your own budget before signing. Keep the receipt and verify the data returned. Never retry a payment with an uncertain result automatically.

## Paid operations

| Task | Method and path | USD per call |
|---|---|---:|
| Estimate priority fees | `GET /x402/network/priority-fees-live` | $0.005 |
| Screen one wallet | `GET /x402/wallet/{address}/quick-flag` | $0.005 |
| Check SOL PnL evidence | `GET /x402/wallet/{address}/pnl` | $0.008 |
| Trace wallet funding | `GET /x402/wallet/{address}/lineage` | $0.03 |
| Screen a batch | `POST /x402/wallet-screen` | $0.10 |
| Inspect Pump.fun wallet cohorts | `GET /x402/solana/pumpfun-risk-protection` | $0.05 |
| Find daily active wallets | `GET /x402/solana/hot-wallets/daily` | $0.10 |
| Find recurring weekly wallets | `GET /x402/solana/persistent-wallets/weekly` | $0.20 |
| Read the agent brief | `GET /x402/solana/agent-intel-brief` | $0.03 |
| Check private routing evidence | `GET /x402/wallet/{address}/bundler-check` | $0.01 |
| Inspect a wallet dossier | `GET /x402/wallet/{address}/forensics` | $0.05 |
| Compare two wallets | `GET /x402/wallet/connection` | $0.04 |
| Review recent transfers | `GET /x402/wallet/{address}/transfer-tape` | $0.15 |
| Check launch-window activity | `GET /x402/wallet/{address}/launch-window-cluster` | $0.05 |
| Read combined wallet context | `GET /x402/wallet/{address}/full-context-pro` | $0.18 |
| Review a watchlist | `GET /x402/wallet/watchlist-snapshot` | $0.05 |
| Inspect one Pump.fun launch | `GET /x402/pumpfun/launch-dossier` | $0.30 |
| Inspect a mint | `GET /x402/mint/{mint}/risk` | $0.03 |
| Check deployer history | `GET /x402/deployer-summary` | $0.39 |

Evidence is limited to the stated sources and time windows. No trading recommendations or guarantees of transaction inclusion.
