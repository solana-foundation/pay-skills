---
name: sepolia-eth-merchant
title: "Sepolia ETH Merchant"
description: "Paid delivery of Ethereum Sepolia testnet ETH to any EVM address: 1-100 whole ETH per order at 0.15 USDC per ETH, paid in USDC on Solana or Base. Returns an order ID and a status URL with the payout transaction hash and explorer link."
use_case: "Use when a test wallet needs more Sepolia ETH than faucets give: funding deployer wallets, smart contract testing, CI jobs, testnet bots, or seeding testnet liquidity pools. Not for Base, OP, or Arbitrum Sepolia."
category: devtools
service_url: "https://testneteth.com"
openapi:
  path: openapi.json
---

Delivers Ethereum Sepolia (chain ID 11155111) testnet ETH from the seller's own inventory. Testnet ETH has no monetary value; the fee pays for delivery.

## How to order

- `amount` is a whole number of ETH from 1 to 100. It defaults to 1.
- `recipient` is the EVM address that gets the ETH. It is required when paying from Solana.
- A paid request returns HTTP 202 with `orderId` and `statusUrl`. Read `https://testneteth.com/v1/orders/{orderId}` until `status` is `delivered`.

## Spend-aware usage

- Get a free quote first: `https://testneteth.com/v1/quote/sepolia?amount=10`.
- Order only what the task needs. A free faucet is enough for less than 1 ETH.
- Never repeat a payment when the outcome is unclear. Check the order status first.
