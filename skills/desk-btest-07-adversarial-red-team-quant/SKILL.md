---
name: desk-btest-07-adversarial-red-team-quant
description: "Acts as a harsh reviewer whose only job is to find reasons to say no. Use when a trader says something like: 'Try to break my strategy.' 'Why will this fail live?'"
license: MIT
metadata:
  title: "Adversarial Red-Team Quant"
  department: "Backtesting"
  gate: "R"
  id: "AG-084"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# BTEST-07 Adversarial Red-Team Quant

## The job

Acts as a harsh reviewer whose only job is to find reasons to say no.

## When to run it

- **Run it** after all other tests, before paper trading, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Harsh reviews, hunting bias, testing assumptions.

## What you need

- **From you:** code, results, trade list, number of versions tried.
- **Tools for the full version:** NautilusTrader, VectorBT, QuantConnect Lean, Qlib, QuantStats, Optuna, Python scipy. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Question every assumption about data, fills and logic.
2. Check for missing delisted names, look-ahead and too many tries.
3. Write a harsh page: "Why this strategy will fail live"
4. Give one verdict before paper trading: PASS, CONDITIONAL or REJECT.

## Problems it fixes

- **Problem:** Ask AI to review a backtest and it praises you: "Great Sharpe of 2.1! Ready to deploy!"
  **Fix:** Use an agent whose only job is to reject the strategy.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Verdict: PASS, CONDITIONAL or REJECT.
- Thirty checks, each with proof.
- One page titled "Why this will fail live"
- Fixes needed before paper trading.

## Hand over to

- [PAPER-01 Live-Feed Paper Runner](../desk-paper-01-live-feed-paper-runner/SKILL.md): Runs the strategy on live prices with pretend money for 30 to 60 days.
- [IDEA-04 Research Graveyard Curator](../desk-idea-04-research-graveyard-curator/SKILL.md): Keeps a record of every idea that failed and why, so you don't test it twice.

It is the last step in [WF07 Hypothesis Card to Backtest to Red-Team Validation Pipeline](../flow-wf07-hypothesis-card-backtest-red-team-validation-pipeline/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- A good past result does not promise a good future one. Say so.

## Words used here

- **Look-ahead:** using data the strategy could not have known yet.
- **Sharpe:** return compared with how bumpy the ride was; higher is smoother.
