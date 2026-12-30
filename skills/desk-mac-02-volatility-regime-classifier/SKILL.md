---
name: desk-mac-02-volatility-regime-classifier
description: "Labels each market as trending, ranging, stressed or quiet, and says how much size fits. Use when a trader says something like: 'What kind of market is this today?' 'Should I trade trends or ranges now?'"
license: MIT
metadata:
  title: "Volatility & Regime Classifier"
  department: "Economy and calendar"
  gate: "A"
  id: "AG-023"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MAC-02 Volatility & Regime Classifier

## The job

Labels each market as trending, ranging, stressed or quiet, and says how much size fits.

## When to run it

- **Run it** daily, before the market opens, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Labelling markets, measuring volatility, noticing change.

## What you need

- **From you:** price history, or a volatility index reading (VIX, India VIX).
- **Tools for the full version:** FRED or ALFRED, OpenBB, TradingEconomics, ForexFactory, Python HMM. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Read VIX or India VIX, recent real volatility, and trend strength (Hurst, ADX).
2. Give each market one label for the day.
3. Pass a size multiplier for each strategy type to the sizing agents.
4. Record every change of label for later review.

## Problems it fixes

- **Problem:** You run a range strategy in a crash, or a trend strategy in a flat market.
  **Fix:** Label the market each day, and scale or switch off strategies to match.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Label for each market, with the numbers behind it.
- Size multiplier for each strategy type.
- What would change the label.

## Hand over to

- [MAC-03 Cross-Asset Lead-Lag Monitor](../desk-mac-03-cross-asset-lead-lag-monitor/SKILL.md): Checks the dollar, bond yields, yen, oil, gold and Bitcoin for moves that could reach your market. (in [WF01 Pre-Market Morning Desk Brief](../flow-wf01-pre-market-morning-desk-brief/SKILL.md), [WF33 Multi-Asset Regime Shift & Exposure Re-Scaling](../flow-wf33-multi-asset-regime-shift-exposure-re-scaling/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Check every event time against the official source, in the trader's own time zone.

## Words used here

- **VIX:** an index of how much movement US stock options expect.
- **HMM:** a model that sorts days into hidden market types.
- **Hurst:** a number that hints whether prices trend or snap back.
- **ADX:** a number for how strong a trend is.
