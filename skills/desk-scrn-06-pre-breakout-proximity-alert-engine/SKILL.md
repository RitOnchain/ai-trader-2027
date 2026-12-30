---
name: desk-scrn-06-pre-breakout-proximity-alert-engine
description: "Warns you when a setup gets close to its level, not after it has run. Use when a trader says something like: 'Tell me before it breaks out.' 'Is anything on my list close to its level?'"
license: MIT
metadata:
  title: "Pre-Breakout Proximity Alert Engine"
  department: "Finding trades"
  gate: "A"
  id: "AG-048"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SCRN-06 Pre-Breakout Proximity Alert Engine

## The job

Warns you when a setup gets close to its level, not after it has run.

## When to run it

- **Run it** all through the session, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Early alerts, quiet volume, small ranges.

## What you need

- **From you:** your watchlist with levels, and price data.
- **Tools for the full version:** TradingView Screener, Finviz, Chartink, OpenBB, Coinglass, Polymarket CLOB, Polars. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Track how far each name is from its key highs, lows and VWAP.
2. Alert when price is 0.5 to 1.5 ATR away from the level.
3. Attach the stop, target and size, already worked out.
4. Stay silent during no-trade windows.

## Problems it fixes

- **Problem:** You find the pattern after 80% of the move is over.
  **Fix:** Set alerts for when price is within 1 to 2% of the level and volume is drying up.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Alert card: ticker, level, distance.
- Stop, target and size already worked out.
- Alerts muted because of news.

## Hand over to

- [TECH-02 Multi-Timeframe Alignment Agent](../desk-tech-02-multi-timeframe-alignment-agent/SKILL.md): Checks the weekly, daily, hourly and entry charts to see if they point the same way. (in [WF04 Discretionary Setup Proposal to Human-Review Order](../flow-wf04-discretionary-setup-proposal-human-review-order/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **VWAP:** the average price of the day, weighted by volume.
- **ATR:** average true range, the size of a normal bar or day; used to set stops.
