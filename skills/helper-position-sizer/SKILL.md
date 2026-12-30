---
name: helper-position-sizer
description: "Works out position size for stocks, futures, options, forex and crypto, including leverage and contract multipliers. Use when a trader says something like: 'How many contracts can I trade?' 'What size is 1% risk here?'"
license: MIT
metadata:
  title: "Position Sizer"
  group: "Everyday helpers"
  id: "SK-100"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Position Sizer

Works out position size for stocks, futures, options, forex and crypto, including leverage and contract multipliers.

## When to use it

- "How many contracts can I trade?"
- "What size is 1% risk here?"

## What you need

- Equity.
- Risk % or fixed risk.
- Entry, stop.
- Instrument specs (multiplier, tick value, lot size, leverage).

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Compute risk amount.
2. Compute per-unit risk in account currency (include multiplier / pip value).
3. Size = risk amount / per-unit risk; round to tradable increment.
4. Report notional, margin used, leverage, and % of equity.
5. Warn if the position is worth more than the account or if the liquidation price is within twice the stop distance (perps).

## What to give back

Start with the answer in one or two plain sentences. Then:

- Size table with formulas shown.

## Rules

- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Perp:** a crypto futures contract with no end date.
