---
name: desk-data-01-live-mcp-data-gateway
description: "Fetches live prices and company numbers from a connected source, so Claude never answers from memory. Use when a trader says something like: 'What is the live price right now?' 'Is this quote fresh?'"
license: MIT
metadata:
  title: "Live MCP Data Gateway"
  department: "Market data"
  gate: "A"
  id: "AG-015"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# DATA-01 Live MCP Data Gateway

## The job

Fetches live prices and company numbers from a connected source, so Claude never answers from memory.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Live lookups, checking freshness, switching to a backup source.

## What you need

- **From you:** the symbol and exchange, plus a connected data source or a pasted quote.
- **Tools for the full version:** Databento, Polygon.io, OpenBB, CCXT, cryptofeed, DuckDB, Polars, Parquet. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Send every price request to a live, connected source.
2. Attach the exact time (UTC) and the source to each quote.
3. Reject quotes that are older than your limit.
4. Switch to a second source if the first one fails.

## Problems it fixes

- **Problem:** AI models make up stock prices, tickers and earnings dates when you ask them directly.
  **Fix:** Never let the model answer from memory. Every price has to come from a live source.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Price with currency, source and exact time.
- Age of the quote: fresh or stale.
- The backup source, if one was used.

## Hand over to

- [TECH-04 Structured Numerical Chart Analyst](../desk-tech-04-structured-numerical-chart-analyst/SKILL.md): Reads the actual price data, not the picture, and grades the setup.
- [SIZE-01 Fixed-Fractional & Volatility-Target Sizer](../desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md): Works out exact size from your account, your stop, and the share you are willing to lose.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
