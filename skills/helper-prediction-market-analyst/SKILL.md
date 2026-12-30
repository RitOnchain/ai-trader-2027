---
name: helper-prediction-market-analyst
description: "Weighs a Polymarket or Kalshi contract: the odds in the price against your estimate, the liquidity and the rules. Use when a trader says something like: 'Is this bet worth it?' 'What do these odds really mean?'"
license: MIT
metadata:
  title: "Prediction Market Analyst"
  group: "Everyday helpers"
  id: "SK-110"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Prediction Market Analyst

Weighs a Polymarket or Kalshi contract: the odds in the price against your estimate, the liquidity and the rules.

## When to use it

- "Is this bet worth it?"
- "What do these odds really mean?"

## What you need

- Market question, prices, order book.
- News/data.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Convert price to implied probability incl. fees.
2. Read resolution criteria carefully; flag ambiguity.
3. Build a base-rate estimate and adjust with evidence.
4. Compute edge and Kelly fraction (capped).
5. Check liquidity and time to resolution.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Edge table with the thinking behind it.

## Rules

- Many countries restrict these markets. Tell the trader to check local law.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Kelly:** a formula for bet size; the full amount is too risky for most people.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
