---
name: helper-indicator-coder
description: "Writes any technical indicator in Python and checks it against a known library. Use when a trader says something like: 'Code this indicator in Python.' 'Does my RSI match TA-Lib?'"
license: MIT
metadata:
  title: "Indicator Coder"
  group: "Everyday helpers"
  id: "SK-117"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Indicator Coder

Writes any technical indicator in Python and checks it against a known library.

## When to use it

- "Code this indicator in Python."
- "Does my RSI match TA-Lib?"

## What you need

- Indicator definition.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Implement vectorised version.
2. Handle warm-up NaNs.
3. Compare with library output; report max abs diff.
4. Document parameters.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Code + test.

## Rules

- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.
