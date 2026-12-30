---
name: desk-mac-05-global-session-handover-brief
description: "Sums up the sessions before yours in one minute of reading. Use when a trader says something like: 'What happened overnight?' 'Catch me up before the open.'"
license: MIT
metadata:
  title: "Global Session Handover Brief"
  department: "Economy and calendar"
  gate: "A"
  id: "AG-026"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MAC-05 Global Session Handover Brief

## The job

Sums up the sessions before yours in one minute of reading.

## When to run it

- **Run it** before your session starts, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Overnight summaries, gap reasons, key levels.

## What you need

- **From you:** your market and its opening time.
- **Tools for the full version:** FRED or ALFRED, OpenBB, TradingEconomics, ForexFactory, Python HMM. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Get the overnight moves in Nikkei, Hang Seng, Gift Nifty, DAX, and S&P and Nasdaq futures (ES, NQ).
2. Find the news or earnings behind the biggest gaps.
3. Mark the overnight high and low.
4. Deliver a 1-minute brief before your open.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: market, move, main reason.
- Overnight high and low for your market.
- Three things to watch at the open.

## Hand over to

- [DERIV-01 Dealer Gamma (GEX) & Positioning Analyst](../desk-deriv-01-dealer-gamma-gex-positioning-analyst/SKILL.md): Reads where options dealers may calm the price down or push it along. (in [WF01 Pre-Market Morning Desk Brief](../flow-wf01-pre-market-morning-desk-brief/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Check every event time against the official source, in the trader's own time zone.

## Words used here

- **HMM:** a model that sorts days into hidden market types.
