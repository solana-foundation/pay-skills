---
name: glyphcall
title: "Glyphcall"
description: "Pay-per-call API for 700+ live data, web, speech, market, and compliance tools: weather, stock quotes, SEC filings, webpage and PDF extraction, transcription, TTS, crypto prices, EU company and VAT checks, and OFAC screening."
use_case: "Use for weather forecasts, stock quotes, SEC EDGAR filings, webpage or PDF extraction, audio transcription, text-to-speech, Solana and EVM token prices, Polymarket odds, EU company and VAT checks, e-invoice validation, and OFAC screening."
category: data
service_url: https://api.glyphcall.com
openapi:
  path: openapi.json
---

Glyphcall exposes 700+ single-purpose pay-per-call tools over HTTP and MCP with zero signup and no API keys required. Most tools cost $0.002–$0.01 per successful call, and failed calls (4xx/5xx) are never charged.

## Payment rails

- **x402 (`exact`):** USDC on **Solana mainnet**, Base, Polygon, and Arbitrum.
- **MPP (`WWW-Authenticate: Payment`):** `solana/charge` (Solana mainnet USDC), `tempo/charge` (Tempo USDC.e), `evm/charge` (Base USDC), and **Bitcoin Lightning** (MPP `lightning/charge` / L402).

## Category hosts & discovery

All tools are callable on `https://api.glyphcall.com` and organized across dedicated task-focused category hosts:

- `https://weather.glyphcall.com` — current weather, multi-day forecasts, alerts, and air quality
- `https://stocks.glyphcall.com` — stock quotes, fundamentals, history, SEC EDGAR filings, FX, and commodities
- `https://web.glyphcall.com` — webpage-to-Markdown extraction, JS rendering, PDFs, screenshots, sitemaps, feeds, search, and news
- `https://crypto.glyphcall.com` — Solana and EVM token prices, wallet balances, portfolios, and Polymarket odds
- `https://company.glyphcall.com` — company profiles, enrichment, EU VAT (VIES), XRechnung/ZUGFeRD e-invoices, domains, and email checks
- `https://compliance.glyphcall.com` — OFAC sanctions screening, counterparty risk, smart contract audits, and x402 endpoint checks
- `https://tts.glyphcall.com` — Whisper speech-to-text, speaker diarization, and text-to-speech synthesis

This listing commits the flagship endpoints in `openapi.json`; the full live catalog is at `https://api.glyphcall.com/openapi.json` and over MCP at `https://api.glyphcall.com/mcp/compact`. Website and support: `https://glyphcall.com` (`support@glyphcall.com`).

## Spend-aware usage

- Prefer narrow single-purpose endpoints (`/price/crypto`, `/solana/price`, `/stock/quote`, `/weather`) over multi-step scraping or research flows.
- Use `/price/tokens` to fetch up to 20 token prices in one call instead of looping `/price/token`.
- Use `/extract` ($0.002) for static pages and docs before falling back to `/extract/rendered` or `/screenshot`.
- Append `sample=1` to inspect a static example response without paying, or call free `GET /find?need=<task>` to locate narrower tools.
- Failed calls (4xx/5xx) are not charged, so retrying a malformed request costs nothing.
