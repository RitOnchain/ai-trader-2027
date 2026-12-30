---
name: playbook-automated-eod-trade-journal-tilt-detector
description: "Logs the day's trades, scores how well you followed your rules, and flags tilt and revenge trades. Use when a trader says something like: 'Journal my trades from today.' 'Was I on tilt today?'"
license: MIT
metadata:
  title: "Automated EOD Trade Journal & Tilt Detector"
  group: "Playbooks"
  id: "PL-004"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Automated EOD Trade Journal & Tilt Detector

Logs the day's trades, scores how well you followed your rules, and flags tilt and revenge trades.

## What you need

- Today's fills from the broker (export, CSV or screenshots)
- This morning's plan
- Your risk rules

## Steps

1. **Build whole trades.** Join partial fills. For each trade work out gross result, fees, slippage, and the net result in R (1R is the money you planned to risk).
2. **Compare each trade with the plan.** Tag every broken rule:
   - Not in the plan, or a weak setup taken out of boredom
   - Stop moved further away or removed
   - Risk above 1% of the account, or size more than 1.5 times normal after a loss: **TILT**
   - Back in within 10 minutes of being stopped out: **REVENGE**
3. **Score the process.** Give a score from 0 to 100% for following the rules. Add up what today's broken rules cost in money.
4. **Check the exits.** For each closed trade, compare the best point it reached with what you kept.
5. **Fix one thing.** If TILT or REVENGE shows up, suggest one guardrail for tomorrow that does not depend on willpower, such as a lock after two losses.

## What to give back

- A journal table: trade, plan, result in R, fees, rule broken
- An eight-line summary of the day, with the process score first
- One guardrail for tomorrow, if needed

A losing trade that followed the plan is a good trade. A winning trade that broke the rules is not.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
