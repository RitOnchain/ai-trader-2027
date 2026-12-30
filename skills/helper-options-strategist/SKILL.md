---
name: helper-options-strategist
description: "Designs and compares option trades for your view on direction, volatility and time, with payoff, Greeks and risk. Use when a trader says something like: 'Which option trade fits my view?' 'Compare a call with a call spread.'"
license: MIT
metadata:
  title: "Options Strategist"
  group: "Everyday helpers"
  id: "SK-105"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Options Strategist

Designs and compares option trades for your view on direction, volatility and time, with payoff, Greeks and risk.

## When to use it

- "Which option trade fits my view?"
- "Compare a call with a call spread."

## What you need

- Underlying, view, horizon.
- Option chain (strikes, IV, bid/ask).
- Risk budget.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Classify view: direction, volatility and time.
2. Shortlist 3 strategies (e.g., debit spread, credit spread, calendar).
3. Compute max profit/loss, breakevens, POP (approx from deltas or BS), Greeks via code.
4. Compare liquidity (spreads, OI).
5. Recommend the best fit and adjustments/exit rules.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Comparison table + payoff chart code.

## Rules

- Never suggest undefined-risk strategies to beginners without a warning.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **IV:** implied volatility, the movement that option prices expect.
- **POP:** chance of profit, an estimate.
- **Greeks:** numbers that show how an option's price reacts to price (delta, gamma), volatility (vega) and time (theta).
- **OI:** open interest, how many contracts are still open.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
