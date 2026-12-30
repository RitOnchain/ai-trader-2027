---
name: desk-lrn-07-metrics-statistics-explainer
description: "Explains your test numbers in plain words and points out the ones that fool people. Use when a trader says something like: 'Is a 90% win rate good?' 'What does my Sharpe ratio mean?'"
license: MIT
metadata:
  title: "Metrics & Statistics Explainer"
  department: "Learning"
  gate: "A"
  id: "AG-014"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# LRN-07 Metrics & Statistics Explainer

## The job

Explains your test numbers in plain words and points out the ones that fool people.

## When to run it

- **Run it** when you read test results, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Explaining statistics, spotting rare big losses, reading scorecards.

## What you need

- **From you:** your backtest or trade stats, and the number of trades.
- **Tools for the full version:** Obsidian, Claude Code, SSRN/arXiv, QuantStats, TradingView Bar Replay. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** New to this? Read the short setup guides first: [setup guides for traders](https://quants.md/learn/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Look for results that rest on too few trades.
2. Show how win rate and size of wins work together.
3. Point out strategies that win often but can lose very big.
4. Check that the trader reads results after costs only.

## Problems it fixes

- **Problem:** Test numbers mislead: a high win rate can hide huge losses, and a high Sharpe can come from prices nobody could trade.
  **Fix:** Judge every strategy on the same scorecard: profit factor, average result, worst drawdown, Calmar, Sortino, Ulcer Index and Deflated Sharpe.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Each number: what it means, and whether it is good or bad here.
- Numbers you should not trust yet, and why.
- Average win, average loss, and what they add up to over 100 trades.

## Hand over to

- [BTEST-02 Overfitting, DSR & PBO Auditor](../desk-btest-02-overfitting-dsr-pbo-auditor/SKILL.md): Works out if a good result is real or only the best of many tries.
- [BTEST-07 Adversarial Red-Team Quant](../desk-btest-07-adversarial-red-team-quant/SKILL.md): Acts as a harsh reviewer whose only job is to find reasons to say no.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Most day traders lose money. Never rush anyone towards real money.

## Words used here

- **Sharpe:** return compared with how bumpy the ride was; higher is smoother.
- **Drawdown:** how far the account is below its highest point.
- **Calmar:** yearly return divided by the worst fall.
- **DSR:** a Sharpe ratio marked down for how many versions you tried.
