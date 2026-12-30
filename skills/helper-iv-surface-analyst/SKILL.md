---
name: helper-iv-surface-analyst
description: "Reads implied volatility across strikes and dates: IV rank, term structure, skew, and the move expected around events. Use when a trader says something like: 'Is volatility high on this stock?' 'What move is priced in?'"
license: MIT
metadata:
  title: "IV Surface Analyst"
  group: "Everyday helpers"
  id: "SK-106"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# IV Surface Analyst

Reads implied volatility across strikes and dates: IV rank, term structure, skew, and the move expected around events.

## When to use it

- "Is volatility high on this stock?"
- "What move is priced in?"

## What you need

- Option chain(s) across expiries.
- Historical IV or HV.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Compute ATM IV per expiry to term structure.
2. Compute 25-delta skew.
3. Compute expected move = ATM straddle price.
4. Compare IV vs realised vol (HV20/HV60).
5. Flag event premium (earnings).

## What to give back

Start with the answer in one or two plain sentences. Then:

- Tables + plain-language takeaways.

## Rules

- Show formulas.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **IV:** implied volatility, the movement that option prices expect.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
