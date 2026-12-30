---
name: helper-chart-image-reader
description: "Reads a chart screenshot and returns the timeframe, trend, levels, patterns, indicators and the price that would prove the view wrong. Use when a trader says something like: 'What does this chart say?' 'Read this screenshot.'"
license: MIT
metadata:
  title: "Chart Image Reader"
  group: "Everyday helpers"
  id: "SK-096"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Chart Image Reader

Reads a chart screenshot and returns the timeframe, trend, levels, patterns, indicators and the price that would prove the view wrong.

## When to use it

- "What does this chart say?"
- "Read this screenshot."

## What you need

- Chart image(s).
- Optional: symbol, timeframe, user's question.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Identify symbol/timeframe from the image; ask if unreadable.
2. Describe trend using swing highs/lows (HH/HL, LH/LL) and position vs visible moving averages.
3. Read key levels from the price axis; give prices only if readable, else describe relative location.
4. Identify candlestick patterns in the last 10 bars and chart patterns (flags, triangles, H&S, double tops).
5. Read indicator panes (RSI, MACD, volume) and note divergences.
6. Give bull case, bear case, and the level that invalidates each.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Structured block: Timeframe, Trend, Levels, Patterns, Indicators, Volume, Bull case, Bear case, Invalidation, Confidence (0-100).

## Rules

- Say 'unreadable' instead of guessing.
- Do not give personalised buy/sell advice; give scenarios.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **HH, HL, LH, LL:** higher high, higher low, lower high, lower low; how a trend is read.
