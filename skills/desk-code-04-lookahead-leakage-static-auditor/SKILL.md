---
name: desk-code-04-lookahead-leakage-static-auditor
description: "Searches the code for places where it looks into the future. Use when a trader says something like: 'Is my backtest cheating?' 'Check this code for look-ahead.'"
license: MIT
metadata:
  title: "Lookahead & Leakage Static Auditor"
  department: "Coding"
  gate: "A"
  id: "AG-074"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# CODE-04 Lookahead & Leakage Static Auditor

## The job

Searches the code for places where it looks into the future.

## When to run it

- **Run it** on every code change, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Finding future data, cut-off tests, checking timestamps.

## What you need

- **From you:** strategy code, and a sample of the data.
- **Tools for the full version:** Claude Code, Python/Polars, NautilusTrader, Freqtrade, Pine Script v6, Git, pytest. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Run a look-ahead check on every strategy.
2. Do the cut-off test: signals at time T must stay the same when 100 later bars are added (T+100).
3. Flag negative shifts, scaling on the full data set, and filling at the open with the close's data.
4. Block the code from being used if any test fails.

## Problems it fixes

- **Problem:** AI-written code can use future bars without telling you.
  **Fix:** Run the cut-off test: signals must not change when 100 later bars are added (T+100).

## What to give back

Start with the answer in one or two plain sentences. Then:

- Verdict: PASS or FAIL.
- Table: line, problem, fix.
- Result of the cut-off test.

## Hand over to

- [BTEST-01 Walk-Forward & Purged-CV Engine](../desk-btest-01-walk-forward-purged-cv-engine/SKILL.md): Tests a strategy again and again on periods it has not seen. (in [WF07 Hypothesis Card to Backtest to Red-Team Validation Pipeline](../flow-wf07-hypothesis-card-backtest-red-team-validation-pipeline/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Look-ahead:** using data the strategy could not have known yet.
