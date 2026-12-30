---
name: desk-size-04-regime-volatility-multiplier
description: "Adjusts your total exposure to how wild the market is today. Use when a trader says something like: 'How big should I trade in this market?' 'Is it too wild for full size?'"
license: MIT
metadata:
  title: "Regime & Volatility Multiplier"
  department: "Position size"
  gate: "A"
  id: "AG-102"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SIZE-04 Regime & Volatility Multiplier

## The job

Adjusts your total exposure to how wild the market is today.

## When to run it

- **Run it** daily, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Matching size to the market, holding cash.

## What you need

- **From you:** today's market label, and your normal size.
- **Tools for the full version:** Python NumPy/SciPy, Riskfolio-Lib, Postgres equity tracker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To get the size in seconds, add /position-size: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Read today's multiplier from MAC-02.
2. Trade smaller in stocks and crypto when the market is wild.
3. Hold more cash or T-bills when good setups dry up.
4. Each month, compare normal size with adjusted size.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Multiplier and reason.
- New size for each strategy.
- Suggested share in cash.
- Normal against adjusted size, logged.

## Hand over to

- [PORT-04 Tail-Risk & Crash Hedge Advisor](../desk-port-04-tail-risk-crash-hedge-advisor/SKILL.md): Prices a few ways to protect the portfolio when protection is cheap. (in [WF33 Multi-Asset Regime Shift & Exposure Re-Scaling](../flow-wf33-multi-asset-regime-shift-exposure-re-scaling/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
