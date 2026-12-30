---
name: helper-portfolio-optimizer
description: "Builds a portfolio with two or three methods, compares them, and stress tests the result. Use when a trader says something like: 'How should I weight these stocks?' 'Optimize my portfolio.'"
license: MIT
metadata:
  title: "Portfolio Optimizer"
  group: "Everyday helpers"
  id: "SK-122"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Portfolio Optimizer

Builds a portfolio with two or three methods, compares them, and stress tests the result.

## When to use it

- "How should I weight these stocks?"
- "Optimize my portfolio."

## What you need

- Tickers.
- Returns history.
- Constraints.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Estimate returns/covariance (shrinkage).
2. Run 2-3 methods via PyPortfolioOpt/Riskfolio/skfolio.
3. Compare weights, vol, drawdown, turnover.
4. Stress test with historical crises.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Weights table + risk report.

## Rules

- Warn that small changes in the inputs can change the weights a lot.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Drawdown:** how far the account is below its highest point.
