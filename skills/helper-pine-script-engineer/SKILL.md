---
name: helper-pine-script-engineer
description: "Writes, converts or fixes TradingView Pine Script v6 indicators and strategies. Use when a trader says something like: 'Write a TradingView indicator for this.' 'Fix this Pine Script error.'"
license: MIT
metadata:
  title: "Pine Script Engineer"
  group: "Everyday helpers"
  id: "SK-116"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Pine Script Engineer

Writes, converts or fixes TradingView Pine Script v6 indicators and strategies.

## When to use it

- "Write a TradingView indicator for this."
- "Fix this Pine Script error."

## What you need

- Indicator/strategy description or code.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Write Pine v6 with inputs, plots, alerts.
2. For strategies: use strategy.* with commission and slippage settings.
3. Avoid repainting (use confirmed bars, request.security with lookahead off).
4. Explain how to add to chart and set alerts.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Pine code + usage notes.

## Rules

- Warn about repainting and bar-close vs intrabar.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Slippage:** the gap between the price you expected and the price you got.
- **Repaint:** when an indicator changes its past signals.
- **Look-ahead:** using data the strategy could not have known yet.

## Set up

To see an indicator on your own TradingView chart, copy a ready script: [136 free chart scripts](https://quants.md/tradingview/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
