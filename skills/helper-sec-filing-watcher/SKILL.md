---
name: helper-sec-filing-watcher
description: "Watches new SEC filings for your watchlist and sums up what matters. Use when a trader says something like: 'Any new filings on my stocks?' 'Did an insider buy this week?'"
license: MIT
metadata:
  title: "SEC Filing Watcher"
  group: "Everyday helpers"
  id: "SK-127"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SEC Filing Watcher

Watches new SEC filings for your watchlist and sums up what matters.

## When to use it

- "Any new filings on my stocks?"
- "Did an insider buy this week?"

## What you need

- Watchlist.
- EDGAR access (edgartools / EDGAR MCP).

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Pull new filings since last check.
2. Classify materiality.
3. Summarise insider buys/sells (Form 4) with size vs holdings.
4. Alert list.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Alert table.

## Rules

- For every alert, name the form, the filing date and the accession number.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
- **Form 4:** the US report of a trade by a company insider.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
