---
name: inference
title: "Lyber — Wallet-paid Uncensored AI Inference"
description: "OpenAI-compatible text inference with Lyber's uncensored DeepSeek V4.1 Flash 1017 model, paid in Solana USDC through x402 upto authorizations and billed from measured input, cached-input and output tokens."
use_case: "Use for wallet-paid text generation, reasoning and coding assistance with an uncensored DeepSeek model when an agent wants OpenAI-compatible requests and measured token billing without obtaining a Lyber API key."
category: ai_ml
service_url: https://api.lyber.ai/x402
openapi:
  path: openapi.json
---

Lyber's wallet-payment gateway accepts Solana-mainnet USDC and exposes JSON
Chat Completions. Call `GET /v1/models` for current availability, exact checkpoint
identity, output allowances and tariffs before requesting inference.

## Payment and delivery

Send a normal Chat Completions body to `POST /v1/chat/completions`.
The gateway returns an x402 v2 `upto` challenge bound to that request.
Your wallet authorizes a maximum deposit into the canonical Solana payment
channel. The gateway settles measured token usage and returns the remainder.
The operator sponsors transaction fees and channel rent.

The quote reserves the selected model's full input-context bound plus the
requested output budget. The authorized deposit can therefore exceed the
charge for a short prompt. Input, cached-input and output tariffs are applied
with integer arithmetic and one final micro-USDC rounding boundary.

## Token pricing

The proposed DeepSeek tariff is $0.29 per million uncached input tokens,
$0.029 per million cached input tokens and $0.99 per million output tokens.
Cached tokens replace the corresponding uncached input charge; the two input
rates are not additive. Confirm the current tariff with `GET /v1/models` and
the payment challenge before authorizing a request.

The OpenAPI `x-pay-metering` model variant publishes the uncached input and
output list rates. Its input-tier notes describe the cached-input discount;
the catalog's generic input/output dimensions do not separately encode that
discount. Lyber settles the actual cached and uncached usage. The published
`upto.max_usd` of $0.429794 is the proposed maximum authorization at the listed
model limits, not a flat per-call charge. Smaller output budgets can produce a
lower challenge ceiling. Verify these rates and bounds during live qualification.

## Pending requests and recovery

A resumable client must save the exact JSON request and the signed
`PAYMENT-SIGNATURE` value **before its first paid POST**. Store them privately:
the signature authorizes the original operation and can retrieve its answer.
Do not put it in a shared log, shell history or a support message.

Run `umask 077` before saving any files. Save the original JSON as
`request.json`. Using your signing client's saved authorization, create a
private `payment.headers` file containing one line:

```text
PAYMENT-SIGNATURE: <the exact signed value for the original 402 challenge>
```

Restrict both files to their owner (`chmod 600 request.json payment.headers`)
and keep the request and authorization unchanged. The following plain `curl`
command submits or resumes that operation without asking a wallet to sign again:

```sh
umask 077
curl --silent --show-error --proto '=https' \
  --request POST 'https://api.lyber.ai/x402/v1/chat/completions' \
  --header 'Content-Type: application/json' \
  --header @payment.headers \
  --data-binary @request.json \
  --dump-header response.headers \
  --output response.json \
  --write-out 'HTTP %{http_code}\n'
```

HTTP 202 means the original operation is pending, not that an answer was
delivered. Wait for the `Retry-After` interval (currently 10 seconds), then run
the same command with the same files. Preserve them across a timeout or lost
connection as well. A completed response carries `PAYMENT-RESPONSE`; HTTP 410
means the answer cache expired and retains the settlement receipt.

Do not use a fresh `pay curl` or MCP call as a recovery command: a new call may
obtain a new challenge and authorize a different operation. Automatic payment
handling alone does not guarantee proof-preserving recovery after HTTP 202.
Choose a client that exposes and saves the original proof for this workflow.
If the proof was lost, do not sign a replacement to recover the same purchase;
contact Lyber with the saved operation ID, excluding payment proofs and prompts.
Live paid retry and restart qualification remains required before publication.

## Spend-aware usage

- Inspect the model and quote before authorizing a wallet payment.
- Supply `max_tokens` appropriate to the task. Omitting it uses the model's
  published default, which can require a larger authorized deposit.
- Follow the recovery procedure above for interruptions and HTTP 202 responses.
- Completed-answer recovery expires 24 hours after the original quote was
  created. Replaying that proof does not start another generation or create
  another payment operation.
- Failed or unserved operations return the escrowed deposit through the
  payment-channel settlement. Unknown chain evidence remains pending.
- The initial gateway serves `stream: false` JSON completions. Check discovery
  and the committed OpenAPI contract before using additional features.
