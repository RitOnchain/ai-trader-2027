---
name: desk-scrn-05-prediction-market-mispricing-scanner
description: "Looks for prediction markets whose prices do not add up, and reads the rules before calling it a gap. Use when a trader says something like: 'Any mispriced bets on Polymarket or Kalshi?' 'Do these odds add up?'"
license: MIT
metadata:
  title: "Prediction Market Mispricing Scanner"
  department: "Finding trades"
  gate: "A"
  id: "AG-047"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SCRN-05 Prediction Market Mispricing Scanner

## The job

Looks for prediction markets whose prices do not add up, and reads the rules before calling it a gap.

## When to run it

- **Run it** every 30 minutes, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Comparing odds, checking depth, reading rules.

## What you need

- **From you:** a topic, or the markets to check.
- **Tools for the full version:** TradingView Screener, Finviz, Chartink, OpenBB, Coinglass, Polymarket CLOB, Polars. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Scan active Polymarket and Kalshi markets with more than 50,000 dollars of liquidity.
2. Look for odds that do not add up to 100%, or that differ between the two sites.
3. Read the resolution rules word for word before flagging anything.
4. Show the 5 best to the trader, and wait.

## Problems it fixes

- **Problem:** News breaks and you miss a mispriced contract on Polymarket or Kalshi.
  **Fix:** Watch price gaps between the two and how slowly each one reacts to news.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Top five: market, price, gap, money available at that price.
- The resolution rule in plain words.
- What could make the gap false.

## Hand over to

- [NEWS-01 Headline Triage & Materiality Scorer](../desk-news-01-headline-triage-materiality-scorer/SKILL.md): Scores news from 1 to 5 for real price impact and throws out the noise. (in [WF14 Prediction Market Cross-Venue & News-Lag Scanner](../flow-wf14-prediction-market-cross-venue-news-lag-scanner/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
