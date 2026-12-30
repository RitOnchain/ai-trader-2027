---
name: desk-data-06-data-spend-optimizer
description: "Checks what you pay for market data against what your strategies really use. Use when a trader says something like: 'Am I paying too much for market data?' 'Which data plan do I need?'"
license: MIT
metadata:
  title: "Data Spend Optimizer"
  department: "Market data"
  gate: "R"
  id: "AG-020"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# DATA-06 Data Spend Optimizer

## The job

Checks what you pay for market data against what your strategies really use.

## When to run it

- **Run it** monthly, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Checking bills, picking the right plan, using free feeds.

## What you need

- **From you:** your data bills, your strategies and their timeframes.
- **Tools for the full version:** Databento, Polygon.io, OpenBB, CCXT, cryptofeed, DuckDB, Polars, Parquet. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Go through this month's data subscriptions.
2. Use free feeds for early tests (Binance Vision, Tiingo).
3. Move to paid feeds such as Databento or Polygon only when a live strategy needs them.
4. Flag unused keys and plans that overlap.

## Problems it fixes

- **Problem:** You pay over 500 dollars a month for data before you have a strategy that works.
  **Fix:** Use free or cheap feeds to test. Pay for better data only when you scale up.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: plan, cost, used by, keep or cut.
- Free feeds that would do the job.
- Yearly saving.
- The point where a paid feed becomes worth it.

## Hand over to

- [DATA-02 Historical Lakehouse Builder](../desk-data-02-historical-lakehouse-builder/SKILL.md): Stores clean price history on your own computer, so tests are fast and repeatable.
- [CMD-06 Weekly Desk CEO Reviewer](../desk-cmd-06-weekly-desk-ceo-reviewer/SKILL.md): Writes one honest page about your week: results, broken rules, and what to work on next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
