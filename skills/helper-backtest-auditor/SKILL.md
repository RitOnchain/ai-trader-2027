---
name: helper-backtest-auditor
description: "Checks an existing backtest for look-ahead, missing delisted stocks, overfitting and fills that could never happen. Use when a trader says something like: 'Can I trust this backtest?' 'Find the mistakes in my test.'"
license: MIT
metadata:
  title: "Backtest Auditor"
  group: "Everyday helpers"
  id: "SK-114"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Backtest Auditor

Checks an existing backtest for look-ahead, missing delisted stocks, overfitting and fills that could never happen.

## When to use it

- "Can I trust this backtest?"
- "Find the mistakes in my test."

## What you need

- Backtest code + results.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Trace every feature to its timestamp; flag future data.
2. Check universe construction and delisted symbols.
3. Count parameters tried; estimate deflated Sharpe.
4. Check cost and fill assumptions vs liquidity.
5. Suggest robustness tests: parameter sweep, Monte Carlo of trades, regime splits.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Issue list by severity + fixes.

## Rules

- Be harsh. Assume the backtest is wrong until it is proven right.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Sharpe:** return compared with how bumpy the ride was; higher is smoother.
