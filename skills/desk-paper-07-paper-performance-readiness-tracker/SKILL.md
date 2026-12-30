---
name: desk-paper-07-paper-performance-readiness-tracker
description: "Scores your paper trading on rules and results, not on a few lucky wins. Use when a trader says something like: 'Am I ready to stop paper trading?' 'Score my paper trading.'"
license: MIT
metadata:
  title: "Paper Performance & Readiness Tracker"
  department: "Paper trading"
  gate: "A"
  id: "AG-091"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PAPER-07 Paper Performance & Readiness Tracker

## The job

Scores your paper trading on rules and results, not on a few lucky wins.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Readiness scores, consistency, honest grading.

## What you need

- **From you:** 30 days of paper trades, and your rules.
- **Tools for the full version:** Alpaca Paper, IBKR Paper, Freqtrade dry-run, NautilusTrader Sandbox, Docker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Track 30 days of rule-following and the worst drawdown.
2. Compare the average paper result with real trading costs.
3. Flag lucky trades that hide a poor process.
4. Suggest one of three: longer on paper, a step back, or tiny real size.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Rule score and drawdown.
- Result without the luckiest trades.
- Verdict: stay on paper, go back a step, or try tiny size.

## Hand over to

- [PAPER-03 Micro-Live Canary Controller](../desk-paper-03-micro-live-canary-controller/SKILL.md): Moves a strategy that passed paper to 5 to 10% of its planned size, to learn the true costs.
- [LRN-01 Curriculum & Stage Coach](../desk-lrn-01-curriculum-stage-coach/SKILL.md): Coaches you through stages 0 to 4, one at a time, so you learn costs, sizing and survival before you use real money.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Paper fills are kinder than real ones. Say so when you report results.

## Words used here

- **Drawdown:** how far the account is below its highest point.
