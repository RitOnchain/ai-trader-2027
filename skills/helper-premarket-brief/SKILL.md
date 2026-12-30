---
name: helper-premarket-brief
description: "Builds a short brief before the open: overnight moves, economic calendar, earnings, news and key levels for your watchlist. Use when a trader says something like: 'What's happening in the market today?' 'Get me ready for the open.'"
license: MIT
metadata:
  title: "Pre-Market Brief"
  group: "Everyday helpers"
  id: "SK-095"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Pre-Market Brief

Builds a short brief before the open: overnight moves, economic calendar, earnings, news and key levels for your watchlist.

## When to use it

- "What's happening in the market today?"
- "Get me ready for the open."

## What you need

- Watchlist symbols.
- Date + timezone.
- Optional: news feed / MCP tools for quotes, calendar, news.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Fetch index futures, VIX, DXY, 10Y yield, oil, gold, BTC overnight change via tools; never guess numbers.
2. List today's high-impact economic events with ET times, consensus and prior.
3. List earnings before/after the open for watchlist and top-100 market caps.
4. For each watchlist symbol: pre-market % change, gap vs prior close, relative volume, key levels (prior day H/L/C, weekly H/L).
5. Summarise 3-5 market themes; tag each catalyst bullish/bearish/neutral with one-line reason.
6. Flag risk events that argue for smaller size or no trading.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Markdown brief at most 400 words.
- Table: symbol | gap % | RVOL | levels | catalyst.
- 'Risk today' line.

## Rules

- Every number has a source and timestamp.
- Mark missing data as 'n/a', never estimate.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
- **VIX:** an index of how much movement US stock options expect.
- **DXY:** an index of the US dollar.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
