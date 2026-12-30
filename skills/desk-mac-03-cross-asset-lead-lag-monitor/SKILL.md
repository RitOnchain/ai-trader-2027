---
name: desk-mac-03-cross-asset-lead-lag-monitor
description: "Checks the dollar, bond yields, yen, oil, gold and Bitcoin for moves that could reach your market. Use when a trader says something like: 'What are the dollar, yields and oil saying?' 'Is anything else moving my market?'"
license: MIT
metadata:
  title: "Cross-Asset Lead-Lag Monitor"
  department: "Economy and calendar"
  gate: "A"
  id: "AG-024"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MAC-03 Cross-Asset Lead-Lag Monitor

## The job

Checks the dollar, bond yields, yen, oil, gold and Bitcoin for moves that could reach your market.

## When to run it

- **Run it** daily, before the market opens, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Links between markets, yield curves, money supply.

## What you need

- **From you:** your market, plus live quotes or a connected data source.
- **Tools for the full version:** FRED or ALFRED, OpenBB, TradingEconomics, ForexFactory, Python HMM. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Work out 5, 20 and 60-day moves, and how unusual each one is.
2. Look for changes in how stocks move with bonds, and how the dollar moves with crypto.
3. Track the amount of money in the system: global M2, the Fed's reverse repo balance and the US Treasury's cash.
4. Add a 5-bullet pulse to the morning brief.

## Problems it fixes

- **Problem:** You miss what the dollar, bond yields, the yen, oil or Bitcoin are doing to your market.
  **Fix:** Get a one-look table of those links every morning before the open.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Five-bullet pulse.
- Table: asset, 5, 20 and 60-day move, how unusual it is.
- Links between markets that just changed.

## Hand over to

- [MAC-05 Global Session Handover Brief](../desk-mac-05-global-session-handover-brief/SKILL.md): Sums up the sessions before yours in one minute of reading. (in [WF01 Pre-Market Morning Desk Brief](../flow-wf01-pre-market-morning-desk-brief/SKILL.md))
- [TECH-06 Market Breadth & Internals Monitor](../desk-tech-06-market-breadth-internals-monitor/SKILL.md): Measures how many stocks take part in a move. (in [WF33 Multi-Asset Regime Shift & Exposure Re-Scaling](../flow-wf33-multi-asset-regime-shift-exposure-re-scaling/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Check every event time against the official source, in the trader's own time zone.

## Words used here

- **HMM:** a model that sorts days into hidden market types.
