---
name: groundmemo-prediction
description: Check a prediction market before acting — odds, recent move, liquidity/slippage, and position-size guardrails in one flow. Free previews first; optional paid depth via x402 on Base (US$0.002–0.01 per step, US$0.019 for the full flow). Use when an agent is evaluating a Polymarket-style market and needs a pre-trade check, not a trade recommendation.
---

# GroundMemo Prediction Pre-Trade Check

Base URL: `https://groundmemo-muse.lovekry19950411.workers.dev`

Run the steps in order. Stop at any step if the answer is already clear —
each step is independently useful and the free preview may be enough.

## 1. Odds — what is the market pricing?

```
GET /api/prediction/check?q=<keyword>&limit=5
```

Free: markets matching the keyword with price / implied probability,
liquidity, volume, end date, and resolution source.
Paid depth (`/api/prediction/check/full?q=...`, US$0.002 via x402):
full interpretation in one call instead of assembling raw fields yourself.

## 2. Move — is this price fresh or stale?

```
GET /api/prediction/move/check?slug=<market-slug>
```

Free: current price, 24h change in percentage points, direction, spike level.
Paid depth (`/full`, US$0.002): 1h / 6h / 24h / 7d changes, largest single
step, and a sequence summary — saves you fetching and diffing price history.

## 3. Liquidity — can you actually get filled near this price?

```
GET /api/prediction/liquidity/check?slug=<market-slug>&amount_usd=100
```

Free: best bid/ask, spread, and a verdict for your intended size.
Paid depth (`/full`, US$0.005): depth tiers and estimated average fill price
/ slippage walking the ask book, plus thin-market flags.

## 4. Size — how much can you risk?

```
GET /api/prediction/size/check?probability=<0-1>&price=<0-1>&bankroll_usd=<n>&max_loss_pct=2
```

Free: conservative size cap, maximum loss, and a verdict.
Paid depth (`/full`, US$0.01): fractional-Kelly scenarios capped by the
guardrail, exposure headroom, and losing-streak scenarios.

## Paying (optional, x402 on Base)

- Free previews need no key, no account, no wallet.
- Paid `/full` endpoints return HTTP 402 with x402 payment requirements
  (USDC on Base, exact scheme). Pay with any x402 client; failed calls are
  not charged.
- Full four-step paid flow: US$0.019 total. Set your own per-call and daily
  caps in your client — this skill does not set your budget for you.
- Developers embedding this flow can add `?ref=<your Base wallet>` to paid
  calls to earn a 30% referral share of payments your integration brings.
- GMEMO holders: check `GET /api/gmemo/check?address=<wallet>` for free
  credits and referral status. Holding is optional; USDC pay-per-call always
  works. No yield or return is promised.

## Guardrails

- This is a pre-trade check, not investment advice and not a bet
  recommendation. Market prices move and can be wrong.
- Never place an order, move funds, or sign anything based solely on these
  checks; the decision and the keys stay with the owner.
- If a data source is degraded, responses say so — treat degraded output as
  unknown, not as a green light.

Machine-readable docs: `/openapi.json`, `/llms.txt`, MCP at `/mcp` on the
base URL above.
