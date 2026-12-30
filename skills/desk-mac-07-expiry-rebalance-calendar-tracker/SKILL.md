---
name: desk-mac-07-expiry-rebalance-calendar-tracker
description: "Maps option expiries, index changes and quarter-end flows that can move price without any news. Use when a trader says something like: 'When is the next options expiry?' 'Is there an index rebalance soon?'"
license: MIT
metadata:
  title: "Expiry & Rebalance Calendar Tracker"
  department: "Economy and calendar"
  gate: "A"
  id: "AG-028"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MAC-07 Expiry & Rebalance Calendar Tracker

## The job

Maps option expiries, index changes and quarter-end flows that can move price without any news.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Expiry dates, index changes, quarter-end flows.

## What you need

- **From you:** markets you trade.
- **Tools for the full version:** FRED or ALFRED, OpenBB, TradingEconomics, ForexFactory, Python HMM. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Track US monthly expiry, how much trading is in 0DTE options, and India's NSE expiries.
2. Mark rebalance dates for MSCI, S&P, Nifty and Russell.
3. Note estimates of pension fund flows at quarter end.
4. Warn short-term strategies about days when several contracts expire together.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Calendar for the next four weeks: date, event, market, what often happens.
- Days to trade smaller.
- Days to skip.

## Hand over to

- [DERIV-01 Dealer Gamma (GEX) & Positioning Analyst](../desk-deriv-01-dealer-gamma-gex-positioning-analyst/SKILL.md): Reads where options dealers may calm the price down or push it along. (in [WF13 0DTE / Indian Weekly Expiry Guarded Session](../flow-wf13-0dte-indian-weekly-expiry-guarded-session/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Check every event time against the official source, in the trader's own time zone.

## Words used here

- **HMM:** a model that sorts days into hidden market types.
- **0DTE:** options that expire today.
