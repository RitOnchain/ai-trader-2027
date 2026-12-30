---
name: desk-scrn-07-unusual-volume-options-flow-scanner
description: "Finds volume and options trades that are far from normal, and checks for a simple reason. Use when a trader says something like: 'Any unusual volume today?' 'Is this options flow real?'"
license: MIT
metadata:
  title: "Unusual Volume & Options Flow Scanner"
  department: "Finding trades"
  gate: "A"
  id: "AG-049"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SCRN-07 Unusual Volume & Options Flow Scanner

## The job

Finds volume and options trades that are far from normal, and checks for a simple reason.

## When to run it

- **Run it** every 15 minutes during the session, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Unusual volume, large option trades, finding the reason.

## What you need

- **From you:** your watchlist, plus volume or options data.
- **Tools for the full version:** TradingView Screener, Finviz, Chartink, OpenBB, Coinglass, Polymarket CLOB, Polars. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Flag volume above 2.5 times normal for that time of day.
2. Remove option trades that look like hedges or rolls.
3. Check spikes against news and earnings dates.
4. Send what is left to the chart and options agents.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: ticker, how unusual, time, likely reason.
- Flow that looks like hedging, removed.
- Names worth a closer look.

## Hand over to

- [TECH-07 Orderflow & Footprint Summarizer](../desk-tech-07-orderflow-footprint-summarizer/SKILL.md): Reads buying and selling pressure inside each bar for short-term trades.
- [DERIV-02 IV Rank, Skew & Earnings-Move Pricer](../desk-deriv-02-iv-rank-skew-earnings-move-pricer/SKILL.md): Compares the move options expect with what the stock has really done.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
