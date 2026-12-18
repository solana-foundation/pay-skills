
name: signal
title: "TVibe Signal - Free Solana Token Risk Gate for Agents"
description: "Free Solana token risk check for AI agents. Check mint, freeze, liquidity, holders and honeypot risk before any swap. Returns ok, caution or avoid verdict with Grade A-F, plus info-only VC backing and unlock / vesting."
use_case: "Use for checking any Solana token mint before buying, swapping or recommending it. Agents call /check first to block rugs and honeypots, then decide."
category: security
service_url: https://signal-api-24q4.onrender.com
openapi:
path: openapi.json
Free public Solana mint risk gate for agents.

No payment / no HTTP 402 on core routes. Core routes are free and return a verdict in under 1 second when cached.

What it does
TVibe Signal checks a Solana token before an agent buys, swaps or recommends it:

Mint authority and freeze authority
Liquidity and LP lock status
Holders and top holder concentration
Token-2022 extensions: transfer fee and permanent delegate
Honeypot heuristic from liquidity and holders
Hard-Fail: 1 fatal error (mint on, freeze on, LP not locked, Token-2022 transfer fee, Token-2022 permanent delegate) drops the token straight to Grade F + verdict avoid, no averaging
Grade A-F mapping from verdict + risk score
VC Backing (info-only, does NOT change grade): known Tier-1 backing if present, else no known backing
Unlock / Vesting (info-only, does NOT change grade): circulating ratio from Birdeye supply, low / medium / high / unknown
Stablecoins such as USDC / USDT are exempt from mint / freeze hard-fail. They return is_stablecoin: true, grade: STABLE, verdict: stablecoin, risk_score: null, decision: stablecoin_not_scored. Do NOT use the risk score for stablecoins.

Verdicts
ok - No fatal error, low risk
caution - Usable with care, check details
avoid - Hard-Fail or high risk, do not buy
stablecoin - Stablecoin, not scored
Missing data returns unknown / null, never invented data. None% is never returned as a percentage - it is null / unknown.

Spend-aware usage
Prefer one narrow call: GET /check?mint=<MINT> over broad searches.
Reuse the same mint. Results are cached for 15 seconds, 100 calls for the same mint in 15s cost 1 external call.
Do not call social search for low-grade tokens. Exa is only used for Grade B and above.
Call /v79-pro-check only when you need the full PRO breakdown (Birdeye + Helius + Quicknode + Exa). For a fast gate, /check is enough.
Call /pro_json?mint=<MINT> when you need VC backing + unlock / vesting in machine-readable JSON.
Cap batch size. Check the tokens you will actually act on, not the whole trending list.
Endpoints
GET /ping - Liveness + health, no params
GET /check?mint=<MINT> - Fast risk gate, free
GET /pro_json?mint=<MINT> - PRO JSON with VC backing + unlock / vesting + stablecoin handling
GET /grade-v78?verdict=caution&risk_score=50 - Grade A-F mapping
GET /v79-health - PRO health + which API keys are configured
GET /v79-pro-check?mint=<MINT> - PRO breakdown with 4 sources in parallel
GET /v84-health - V84 UI fix health (VC / Unlock cards render as separate white cards)
Example
GET https://signal-api-24q4.onrender.com/check?mint=EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v

Returns USDC with is_stablecoin: true, verdict stablecoin and no hard-fail.

GET https://signal-api-24q4.onrender.com/pro_json?mint=<MEME_MINT>

Returns grade + breakdown + vc_backing: {backed, fund, score_impact: "none"} + unlock_vesting: {level, circulating_ratio, score_impact: "none"}.

Notes
No API key required for core routes.
Birdeye / Helius / Quicknode / Exa are optional PRO sources. If a key is missing, that source returns unknown.
VC backing and unlock / vesting never change the grade or risk score. They are info-only.
This provider does not execute swaps. It is a read-only risk gate.
