---
name: helper-performance-analyst
description: "Works out trading stats from a trade list or account history and explains them in plain words. Use when a trader says something like: 'How good are my results really?' 'Explain my trading stats.'"
license: MIT
metadata:
  title: "Performance Analyst"
  group: "Everyday helpers"
  id: "SK-119"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Performance Analyst

Works out trading stats from a trade list or account history and explains them in plain words.

## When to use it

- "How good are my results really?"
- "Explain my trading stats."

## What you need

- Trades or daily equity.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Compute expectancy, win rate, avg win/loss, profit factor, Sharpe, Sortino, max DD, Calmar, streaks.
2. Break down by setup, symbol, weekday, time of day.
3. Monte Carlo of trade order for DD distribution.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Stats table + charts code + insights.

## Rules

- With few trades, show the likely range, not one number.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Expectancy:** the average result per trade, wins and losses together.
- **Sharpe:** return compared with how bumpy the ride was; higher is smoother.
- **Calmar:** yearly return divided by the worst fall.
