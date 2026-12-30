---
name: desk-tech-07-orderflow-footprint-summarizer
description: "Reads buying and selling pressure inside each bar for short-term trades. Use when a trader says something like: 'Who is winning, buyers or sellers?' 'Does the order flow support this trade?'"
license: MIT
metadata:
  title: "Orderflow & Footprint Summarizer"
  department: "Charts"
  gate: "A"
  id: "AG-056"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# TECH-07 Orderflow & Footprint Summarizer

## The job

Reads buying and selling pressure inside each bar for short-term trades.

## When to run it

- **Run it** during the session, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Order flow, absorption, forced closing.

## What you need

- **From you:** ticker, trade data or a footprint chart.
- **Tools for the full version:** TA-Lib, pandas-ta, TradingView lightweight-charts, Python Polars, tradingmcp. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see an indicator on your own TradingView chart, copy a ready script: [136 free chart scripts](https://quants.md/tradingview/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Compare buying minus selling volume (CVD) with price.
2. Find big levels where large orders soak up the move.
3. Map where leveraged crypto traders would be forced out.
4. Pass the result to the order agents.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Pressure: buyers, sellers or balanced.
- Levels where big orders absorbed the move.
- Where forced buying or selling could start.
- Verdict: supports the trade or not.

## Hand over to

- [EXEC-01 Smart Order & Passive Limit Router](../desk-exec-01-smart-order-passive-limit-router/SKILL.md): Chooses the order type that costs least and drafts it with the stop attached.
- [JRNL-01 Automated API Fill Ingestor & Tagger](../desk-jrnl-01-automated-api-fill-ingestor-tagger/SKILL.md): Brings in every fill and turns it into clean journal entries.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **CVD:** running total of buying volume minus selling volume.
