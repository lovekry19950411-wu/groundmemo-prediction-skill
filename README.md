# GroundMemo Prediction Skill

An installable Agent Skill that teaches an AI agent one pre-trade flow for
prediction markets: **odds → move → liquidity → size**, using GroundMemo's
free previews first and optional x402 paid depth on Base
(US$0.002–0.01 per step, US$0.019 for the full flow).

## Install

Agent Skills CLI (skills.sh directory):

```bash
npx skills add lovekry19950411-wu/groundmemo-prediction-skill
```

Claude Code plugin marketplace:

```
/plugin marketplace add lovekry19950411-wu/groundmemo-prediction-skill
/plugin install groundmemo-prediction@groundmemo
```

Or copy `skills/groundmemo-prediction/` into your agent's skills directory.
No API key, account, or wallet is needed for the free previews.

## Why embed it

- Your agent gets a ready-made guardrail flow instead of assembling raw
  market data itself — one call per step, stop whenever the answer is clear.
- Paid depth is pay-per-call in USDC on Base via x402; failed calls are
  not charged, and your client keeps its own spending caps.
- Add `?ref=<your Base wallet>` to paid calls and earn a 30% referral share
  of the payments your integration brings.

## Honest scope

Pre-trade checks only — no order placement, no custody, no investment
advice, no promised returns. Full API docs: `openapi.json` and `llms.txt`
at https://groundmemo-muse.lovekry19950411.workers.dev
