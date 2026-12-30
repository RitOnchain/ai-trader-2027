---
name: desk-scrn-03-sector-relative-strength-matrix
description: "Ranks sectors, industries and crypto groups from strongest to weakest. Use when a trader says something like: 'Which sectors are leading?' 'What is strong right now?'"
license: MIT
metadata:
  title: "Sector & Relative Strength Matrix"
  department: "Finding trades"
  gate: "A"
  id: "AG-045"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SCRN-03 Sector & Relative Strength Matrix

## The job

Ranks sectors, industries and crypto groups from strongest to weakest.

## When to run it

- **Run it** daily, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Ranking strength, measuring breadth, tracking rotation.

## What you need

- **From you:** the market and the timeframe.
- **Tools for the full version:** TradingView Screener, Finviz, Chartink, OpenBB, Coinglass, Polymarket CLOB, Polars. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Compare each group with SPY, Nifty 50 or Bitcoin over 1 week, 1 month and 3 months.
2. Count how many members are above their 20, 50 and 200-day averages.
3. Show the 3 strongest and 3 weakest groups.
4. Pass the result to the chart and idea agents.

## Problems it fixes

- **Problem:** You notice the leading sectors only after the move.
  **Fix:** Work out sector strength against the index every day and every week.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: group, 1-week, 1-month and 3-month strength.
- Share of members above their 20, 50 and 200-day average.
- Top three, bottom three, and what changed.

## Hand over to

- [TECH-03 Objective Key-Level & VWAP Mapper](../desk-tech-03-objective-key-level-vwap-mapper/SKILL.md): Marks levels that the market itself made, not hand-drawn lines. (in [WF03 Nightly Multi-Market Universe Scan & Liquidity Gate](../flow-wf03-nightly-multi-market-universe-scan-liquidity-gate/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
