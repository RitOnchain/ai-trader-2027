---
name: desk-btest-06-regime-crisis-attribution-slicer
description: "Splits results by year, trend and volatility to find where the strategy breaks. Use when a trader says something like: 'How did my strategy do in a crash?' 'Which years does it lose?'"
license: MIT
metadata:
  title: "Regime & Crisis Attribution Slicer"
  department: "Backtesting"
  gate: "A"
  id: "AG-083"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# BTEST-06 Regime & Crisis Attribution Slicer

## The job

Splits results by year, trend and volatility to find where the strategy breaks.

## When to run it

- **Run it** during testing, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Results by market type, crisis replays, time under water.

## What you need

- **From you:** trades with dates, or a series of returns.
- **Tools for the full version:** NautilusTrader, VectorBT, QuantConnect Lean, Qlib, QuantStats, Optuna, Python scipy. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Split results by year, volatility and trend.
2. Replay the 2020 crash, the 2022 bear market and the August 2024 yen shock.
3. Show the longest time below the peak, in months.
4. Ask if you could really sit through the worst stretch.

## Problems it fixes

- **Problem:** A good total hides a 45% fall in the 2022 bear market.
  **Fix:** Split every result by volatility, market type and year.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table by year and market type.
- Longest time under water, in months.
- Crash replays: 2020, 2022, August 2024.
- A straight question: could you sit through this?

## Hand over to

- [PAPER-02 Backtest-vs-Paper Drift Detector](../desk-paper-02-backtest-vs-paper-drift-detector/SKILL.md): Replays each day through the backtest and compares it with the paper trades. (in [WF19 Strategy Edge-Decay Audit & Retirement Protocol](../flow-wf19-strategy-edge-decay-audit-retirement-protocol/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- A good past result does not promise a good future one. Say so.
