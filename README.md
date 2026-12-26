# GroundMemo Prediction Skill

An installable Agent Skill that gives an AI agent one default pre-trade flow
for prediction markets: **odds → move → liquidity → size**, using
GroundMemo's free previews first and x402 paid depth
(US$0.002–0.01 per step, US$0.019 for the full flow, Base or Solana USDC).

## Try it in 30 seconds (no install, no key)

```bash
curl "https://groundmemo-muse.lovekry19950411.workers.dev/api/prediction/check?q=bitcoin&limit=5"
```

## Install (under 5 minutes, 2 steps)

```bash
# 1. one command — Agent Skills CLI (skills.sh directory)
npx skills add lovekry19950411-wu/groundmemo-prediction-skill
```

2. **Set your referral once:** in the installed
   `skills/groundmemo-prediction/SKILL.md`, replace `<REF>` with your Base
   wallet (`0x` + 40 hex chars). Every paid URL in the skill already carries
   `&ref=<REF>`, so 30% of each settled paid call your integration brings
   accrues to you by default. Skip it and everything still works — you just
   earn no referral.

Claude Code plugin marketplace alternative:

```
/plugin marketplace add lovekry19950411-wu/groundmemo-prediction-skill
/plugin install groundmemo-prediction@groundmemo
```

Or copy `skills/groundmemo-prediction/` into your agent's skills directory.
No API key, account, or wallet is needed for the free previews.

## Example agent flow

User asks "is the Bitcoin dip market worth a closer look?" → the agent runs
the default flow: odds (free, `quote_quality`) → move (free,
`movement_quality`) → liquidity (paid US$0.005 when the verdict matters,
entry + exit) → size cap. It answers from four verdicts, or stops early when
one already says thin/stale/blocked — instead of assembling market search,
price history, order-book depth and fee math itself. At most US$0.019 paid,
US$0 on free previews, and only within spending caps the owner set in their
x402 client.

## Why embed it

- Checking becomes the agent's default, not an extra step someone must
  remember to ask for — the skill triggers on prediction-market evaluation.
- Paid depth is pay-per-call via x402; failed calls are not charged, and
  your client keeps its own spending caps.
- The 30% referral is pre-wired into every paid URL; you set `<REF>` once.

## Honest scope

Pre-trade checks only — no order placement, no custody, no investment
advice, no promised returns. Referral accrues on settled paid calls only
(self-referral excluded) and is paid out in batches; check
`/api/referral/check?address=<wallet>`. GMEMO holder discount is not active
until liquidity exists. Full API docs: `openapi.json` and `llms.txt` at
https://groundmemo-muse.lovekry19950411.workers.dev
