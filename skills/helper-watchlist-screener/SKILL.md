---
name: helper-watchlist-screener
description: "Screens a list of names with exact rules on trend, momentum, volume and company numbers. Use when a trader says something like: 'Screen these stocks for me.' 'Which of these names pass my rules?'"
license: MIT
metadata:
  title: "Watchlist Screener"
  group: "Everyday helpers"
  id: "SK-121"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Watchlist Screener

Screens a list of names with exact rules on trend, momentum, volume and company numbers.

## When to use it

- "Screen these stocks for me."
- "Which of these names pass my rules?"

## What you need

- Universe.
- Rules.
- Data access.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Fetch data; compute filters in code.
2. Rank by score.
3. Output top N with reasons.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Ranked table.

## Rules

- Show filter values, not just names.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
