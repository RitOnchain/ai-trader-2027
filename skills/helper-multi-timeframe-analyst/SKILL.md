---
name: helper-multi-timeframe-analyst
description: "Works from the weekly chart down to the hourly chart and gives one bias, the levels, and a trigger plan. Use when a trader says something like: 'What is the big picture on this ticker?' 'Do the weekly and the hourly agree?'"
license: MIT
metadata:
  title: "Multi-Timeframe Analyst"
  group: "Everyday helpers"
  id: "SK-098"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Multi-Timeframe Analyst

Works from the weekly chart down to the hourly chart and gives one bias, the levels, and a trigger plan.

## When to use it

- "What is the big picture on this ticker?"
- "Do the weekly and the hourly agree?"

## What you need

- Symbol.
- Bars for 3-4 timeframes or screenshots.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Weekly: primary trend, major levels.
2. Daily: structure, moving averages, recent range.
3. 4h/1h: current swing, entry zones, liquidity pools (equal highs/lows).
4. Check alignment; if conflicting, default to neutral or smaller size.
5. Define trigger (e.g., 1h close above level with volume), stop (structure/ATR), targets (next HTF level).

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table per timeframe: trend | levels | notes.
- Final plan: bias, trigger, stop, targets, R:R, what cancels the plan.

## Rules

- Higher timeframe wins conflicts.
- State the data timestamp.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **ATR:** average true range, the size of a normal bar or day; used to set stops.
- **R:R:** reward compared with risk; 2:1 means you aim to make twice what you risk.
