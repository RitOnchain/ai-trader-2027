---
name: desk-mac-06-inflation-growth-credit-pulse
description: "Tracks growth, inflation and credit each week to spot a turn early. Use when a trader says something like: 'Is the economy getting better or worse?' 'Are credit markets nervous?'"
license: MIT
metadata:
  title: "Inflation, Growth & Credit Pulse"
  department: "Economy and calendar"
  gate: "A"
  id: "AG-027"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MAC-06 Inflation, Growth & Credit Pulse

## The job

Tracks growth, inflation and credit each week to spot a turn early.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Credit stress, growth and inflation, early warnings.

## What you need

- **From you:** a connected source such as FRED, or pasted readings.
- **Tools for the full version:** FRED or ALFRED, OpenBB, TradingEconomics, ForexFactory, Python HMM. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Each week, place the economy on a growth and inflation grid.
2. Watch the extra yield on risky company bonds, since a jump is an early warning.
3. Compare factory and services surveys with what was expected.
4. Flag money moving into defensive sectors.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Where we are now: growth up or down, inflation up or down.
- Credit warning light: green, amber or red.
- What surprised this week.
- Sectors that usually feel it first.

## Hand over to

- [MAC-02 Volatility & Regime Classifier](../desk-mac-02-volatility-regime-classifier/SKILL.md): Labels each market as trending, ranging, stressed or quiet, and says how much size fits.
- [SCRN-03 Sector & Relative Strength Matrix](../desk-scrn-03-sector-relative-strength-matrix/SKILL.md): Ranks sectors, industries and crypto groups from strongest to weakest.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Check every event time against the official source, in the trader's own time zone.

## Words used here

- **HMM:** a model that sorts days into hidden market types.
