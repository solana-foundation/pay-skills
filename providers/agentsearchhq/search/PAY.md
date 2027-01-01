---
name: search
title: "AgentSearch"
description: "AgentSearch (agentsearchhq.com) is a pay-per-call web API for AI agents: ranked web and news search, page-to-markdown extraction, headless JavaScript rendering, screenshots, and search-and-read returning top pages' markdown in one call."
use_case: "Use for live web search, recent news lookup, reading a URL as clean markdown, rendering JavaScript-heavy pages, taking page screenshots, and grounding or fact-checking an agent's answer with fresh web pages."
category: search
service_url: https://api.agentsearchhq.com
version: v1
openapi:
  path: openapi.json
---

AgentSearch gives agents live web access with no API key or account. Each call is paid per call via x402 in USDC on Solana (or Base); the live 402 advertises both. Failed calls, invalid input and empty results are not charged.

- `POST /x402/v1/search` – ranked web results (title, URL, snippet, domain, date); filters for freshness/date range, country, language, include/exclude domains. Also at `google-search`, `serp`, `internet-search`.
- `POST /x402/v1/news` – recent news articles, same filters. Also at `news-search`, `headlines`, `stock-news`, `crypto-news`, `tech-news`, `company-news`, `world-news`, `market-news`.
- `POST /x402/v1/ticker-news` – stock ticker news with sentiment and ticker tags plus recent SEC EDGAR filings.
- `POST /x402/v1/search_and_read` – search plus top pages' markdown in one call (best default). Also at `web-research`, `research`, `fact-check`, `grounding`.
- `POST /x402/v1/web-read` ($0.001 per call) – read a URL as clean markdown; recommended for ordinary page reads.
- `POST /x402/v1/extract` ($0.002 per call) – a URL to clean markdown. Also at `url-to-markdown`, `web-scraper`, `fetch-url`, `scrape`, `page-to-markdown`, `html-to-markdown` ($0.002 per call each).
- `POST /x402/v1/render` – headless-browser markdown for JavaScript pages.
- `POST /x402/v1/screenshot` – base64 PNG/JPEG of a page.
- `POST /x402/v1/reddit-search` – live Reddit discussions search.
- `POST /x402/v1/crypto-price` – real-time crypto token USD price and 24h change.
- `POST /x402/v1/weather` – current weather and 3-day forecast.

## Spend-aware usage

- Prefer `search_and_read` over `search` followed by several `web-read` calls.
- Prefer `web-read` ($0.001/call) over `extract` ($0.002/call), and use `render` only when `web-read` returns empty (render costs more).
- Keep `max_results` / `num_results` small.
- Don't call `screenshot` unless the page's visual layout matters.
