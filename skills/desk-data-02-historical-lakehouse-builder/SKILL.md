---
name: desk-data-02-historical-lakehouse-builder
description: "Stores clean price history on your own computer, so tests are fast and repeatable. Use when a trader says something like: 'Build me a clean price history.' 'Save this data so tests run fast.'"
license: MIT
metadata:
  title: "Historical Lakehouse Builder"
  department: "Market data"
  gate: "A"
  id: "AG-016"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# DATA-02 Historical Lakehouse Builder

## The job

Stores clean price history on your own computer, so tests are fast and repeatable.

## When to run it

- **Run it** every night, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Storing price history, updating it nightly, staying inside download limits.

## What you need

- **From you:** symbols, date range, bar size, data source.
- **Tools for the full version:** Databento, Polygon.io, OpenBB, CCXT, cryptofeed, DuckDB, Polars, Parquet. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Each night, download only the new bars.
2. Keep delisted companies in the data.
3. Remove repeated bars and keep them in time order.
4. Make the data quick to load for backtests and scans.

## Problems it fixes

- **Problem:** Free stock data leaves out companies that went bust, which makes old results look far better than they were.
  **Fix:** Use data that keeps delisted companies, with values as they were known on each date.
- **Problem:** Sites block you for downloading too much, too fast.
  **Fix:** Keep a local copy, use the official bulk downloads, and wait longer after each failed try.

## What to give back

Start with the answer in one or two plain sentences. Then:

- What was saved: symbols, dates, rows.
- Gaps and duplicates, and how they were fixed.
- Delisted symbols: included or missing.
- How to load it.

## Hand over to

- [DATA-03 Corporate Action & Roll Normalizer](../desk-data-03-corporate-action-roll-normalizer/SKILL.md): Fixes price history for splits, dividends and futures rolls, and stamps company numbers with the date they became public. (in [WF03 Nightly Multi-Market Universe Scan & Liquidity Gate](../flow-wf03-nightly-multi-market-universe-scan-liquidity-gate/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
