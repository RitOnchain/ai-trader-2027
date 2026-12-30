---
name: desk-jrnl-03-mfe-mae-exit-efficiency-analyzer
description: "Measures how far trades ran for you and against you, to judge stops and exits. Use when a trader says something like: 'Do I exit too early?' 'Are my stops too tight?'"
license: MIT
metadata:
  title: "MFE/MAE & Exit-Efficiency Analyzer"
  department: "Journal"
  gate: "A"
  id: "AG-122"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# JRNL-03 MFE/MAE & Exit-Efficiency Analyzer

## The job

Measures how far trades ran for you and against you, to judge stops and exits.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Exit timing, stop distance, profit captured.

## What you need

- **From you:** trades with entry and exit times, and price data.
- **Tools for the full version:** TradeZella or TraderSync or TradesViz or Edgewonk, Postgres/SQLite, Claude Code. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** On a phone? Copy a skill straight into Claude: [the 94 skills in tap-to-copy form](https://quants.md/opus-5.6/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. For each trade, find the best and worst point before you closed it (MFE and MAE).
2. Find setups where winners often turn back before the target.
3. Find stops that were hit just before the move.
4. Suggest stop and target changes to the strategy agents.

## Problems it fixes

- **Problem:** You close winners too early because you fear losing the gain.
  **Fix:** Study 100 trades to see how far winners usually run, then set the exit by rule.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: setup, best point, worst point, share captured.
- Stops hit just before the move.
- One change to test, with the expected effect.

## Hand over to

- [JRNL-04 Weekly Edge Attribution & Leak Plugger](../desk-jrnl-04-weekly-edge-attribution-leak-plugger/SKILL.md): Breaks results down by setup, hour, day and market to find the leak. (in [WF18 Weekly Sunday Edge Attribution & Leak-Plugger Review](../flow-wf18-weekly-sunday-edge-attribution-leak-plugger-review/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **MFE and MAE:** how far a trade went for you and against you before you closed it.
