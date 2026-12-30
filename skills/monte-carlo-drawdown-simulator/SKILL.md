---
name: monte-carlo-drawdown-simulator
description: "Runs 10,000+ trade-reshuffling and block-bootstrap Monte Carlo simulations to estimate 95th/99th percentile max drawdown, Risk of Ruin, and safe position-sizing ceilings. Use when a trader asks: Could this blow me up?"
license: MIT
effort: high
metadata:
  title: "Could this blow me up?"
  category: "Backtests & Pine Script"
  markets: "Stocks, Crypto, Futures, Forex, Options"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Monte Carlo & Bootstrap Drawdown Simulator

**Could this blow me up?** 10,000 what-if runs show your worst drawdown and your safe risk.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: win rate and average win, or a trade CSV. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Run a 10,000-path Monte Carlo simulation on my trade journal CSV."
- "What is my 99th percentile max drawdown and Risk of Ruin at 2% risk per trade?"
- "Use block bootstrapping to preserve losing-streak autocorrelation in my drawdown forecast."
- "Find the maximum risk-per-trade % that keeps 95th-percentile drawdown under 15%."

## What you need

- Trade-level R-multiples or percentage returns (min 40 trades), starting equity, and ruin threshold (e.g., -25% or prop-firm max DD).
- **Free data:** User Trade Log CSV, Backtest Returns Series

## Steps

1. Ingest trade returns and test lag-1 autocorrelation; if significant streak clustering exists (|r1| > 0.15), use Circular Block Bootstrap (block size 3-5 trades) instead of pure IID shuffling.
2. Simulate N = 10,000 synthetic equity paths over the next M trades (e.g., 100 or 250 trades), optionally injecting a 10% random trade-skip/slippage haircut.
3. Extract distribution quantiles across all 10,000 paths: 5th, 25th, 50th (Median), 95th, and 99th percentile for Terminal Return, Max Drawdown %, and Longest Losing Streak.
4. Compute Probability of Ruin (P_ruin = % of paths breaching user's drawdown threshold) and Return-to-95th-DD ratio.
5. Sweep risk-per-trade from 0.25% to 3.0% in 0.25% increments to solve for the exact Risk Ceiling that satisfies P(MaxDD > Limit) <= 5%.
6. Provide runnable Python code producing both the summary quantile table and fan-chart visualization.

## What to give back

- | Percentile | Terminal Equity | CAGR / Return % | Max Drawdown % | Max Losing Streak |
- Risk-per-Trade Sensitivity Table (0.25% to 3.0% vs 95th MaxDD & Risk of Ruin %).
- Recommended Safe Position Sizing Ceiling & Runnable Python Script.

## Rules

- Explicitly warn that Monte Carlo cannot capture unseen black-swan tail events larger than what exists in the historical sample unless fat-tail stress shocks are injected.
- Require minimum 30-40 closed trades before trusting bootstrap percentiles; fewer trades produce illusory narrow bands.
- Always model compounding vs fixed-dollar sizing accurately to match how the trader actually trades.

## Example

```text
Run monte-carlo-drawdown-simulator on a trade series with 54% win rate, 1.45R avg win, -1.0R avg loss over 120 trades. Run 10,000 block-bootstrap paths and solve for the max risk % that keeps 95th-percentile drawdown below 12%.
```
