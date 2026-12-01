---
name: finance-research
title: "You.com"
description: "You.com Finance Research API: agentic deep research over a finance-optimized index, returning a synthesized, citation-backed answer on earnings, filings, guidance, and market data. A paid retry returns HTTP 200 with the research output."
use_case: "Use for financial research questions, earnings and guidance analysis, SEC filings review, market and company analysis, ticker comparisons, and trading or investment research that needs a reasoned answer with cited sources."
category: finance
service_url: https://api.you.com
endpoints:
  - method: POST
    path: "v1/finance_research"
    resource: finance_research
    description: "Run agentic research on a financial question and return a synthesized answer with cited sources; JSON body takes input and a research_effort tier"
    pricing:
      dimensions:
        - direction: usage
          unit: requests
          scale: 1
          tiers:
            - price_usd: 0.50
---

Agentic research on financial questions, running multiple searches over a
finance-optimized index and returning a synthesized answer with cited sources.
Suited to earnings and guidance analysis, filings review, and market or
company questions where an agent needs reasoning plus citations rather than
raw search results.

JSON body: `input` (the financial question, required) and `research_effort`
(the depth tier). The Finance Research API accepts `deep` ($0.11, the default)
and `exhaustive` ($0.50). Anything else, including `standard`, returns `422`.
The catalog price is the maximum reachable cost, $0.50. Official docs:
https://you.com/docs/guides/finance-research and
https://you.com/docs/administration/machine-payments/x402

Payment is x402 V2, quoted in USDC on Solana mainnet and Base, with no API key
and no account. The same 402 also advertises MPP terms (USDC on Tempo). The
result is returned in the same HTTP exchange as settlement, not by polling a
job. An unpaid request returns `402 Payment Required` with terms in the
`PAYMENT-REQUIRED` header. After you sign those terms, retry the same POST
with the authorization in `PAYMENT-SIGNATURE`. On success the server responds
`200 OK` with the same `output` shape as a key-authenticated call
(`output.content`, `output.content_type`, `output.sources`) plus a
`PAYMENT-RESPONSE` receipt header. Official x402 docs: a `deep` call takes
under 120 seconds and `exhaustive` under 300, so raise the HTTP client timeout
before the payment retry. The 402 is issued before the body is validated; do
not pay a quote for an unsupported `research_effort`.

## Fetching the result

The paid retry is the result fetch. There is no `jobId` or `poll_url` in the
current official docs. The x402 SDKs wrap `fetch` and handle the 402 retry, so
application code makes one call and reads the 200 body.

```python
import asyncio
import os

from eth_account import Account
from x402 import x402Client
from x402.http.clients import x402HttpxClient
from x402.mechanisms.evm import EthAccountSigner
from x402.mechanisms.evm.exact.register import register_exact_evm_client


async def main():
    client = x402Client()
    account = Account.from_key(os.environ["EVM_PRIVATE_KEY"])
    register_exact_evm_client(client, EthAccountSigner(account))

    async with x402HttpxClient(client, timeout=180.0) as http:
        response = await http.post(
            "https://api.you.com/v1/finance_research",
            json={
                "input": "NVDA Q2 guidance vs consensus",
                "research_effort": "deep",
            },
        )
        response.raise_for_status()
        data = response.json()
        print(data["output"]["content"])
        for source in data["output"]["sources"]:
            print(source["url"], source.get("title"))


asyncio.run(main())
```

A successful `200` body looks like this (abbreviated from the official
Finance Research guide):

```json
{
  "output": {
    "content": "A Markdown answer with inline citations such as [[1]].",
    "content_type": "text",
    "sources": [
      {
        "url": "https://investor.nvidia.com/financial-info/financial-reports/default.aspx",
        "title": "NVIDIA Corporation - Financial Reports"
      }
    ]
  }
}
```

To inspect live terms without paying, POST the same URL with no payment
header and read `PAYMENT-REQUIRED`. Signing by hand in a shell is
impractical; use an SDK to actually pay. See
https://you.com/docs/administration/machine-payments/x402#making-a-paid-request

## Spend-aware usage

- Default to `deep` ($0.11). Reach for `exhaustive` ($0.50) only when a
  cheaper run has already proven insufficient.
- Ask one well-formed question per call rather than splitting a question into
  several paid runs; the research is multi-step on the server side.
- For simple fact lookups (a single price, a headline), a Web Search call is
  usually enough; reserve Finance Research for questions that need synthesis
  across sources.
- Wait for the 200 from the paid retry rather than resubmitting the request;
  a resubmission is a second paid run.
- Set the client timeout above 120 seconds for `deep` (300 for `exhaustive`)
  before the first request, not after you already hold a 402.
