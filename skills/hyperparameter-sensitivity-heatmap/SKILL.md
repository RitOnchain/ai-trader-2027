---
name: hyperparameter-sensitivity-heatmap
description: "Evaluates 2D/3D strategy parameter grids to distinguish broad robust performance plateaus from brittle isolated spikes, computing local neighborhood stability scores. Use when a trader asks: Are my settings fragile?"
license: MIT
effort: high
metadata:
  title: "Are my settings fragile?"
  category: "Backtests & Pine Script"
  markets: "Stocks, Crypto, Futures, Forex"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Hyperparameter Sensitivity & Stability Heatmap Analyzer

**Are my settings fragile?** Finds a safe zone of settings instead of one lucky number.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your parameter test results. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Analyze my backtest parameter sweep and find the broadest stable plateau."
- "Check if my optimal lookback=17 / stop=1.8x ATR is a fragile spike or robust zone."
- "Write Python code to generate a 2D Sharpe & Calmar stability heatmap with neighborhood averaging."
- "Score parameter robustness before I lock live settings."

## What you need

- Parameter sweep results (Param1, Param2, Sharpe, Calmar, MaxDD, TradeCount) or strategy function + 2 parameter ranges.
- **Free data:** Backtest Parameter Grid CSV, Python matplotlib/seaborn

## Steps

1. Construct the 2D performance matrix M(p1, p2) for Sharpe Ratio, Calmar Ratio, and Profit Factor across evenly spaced parameter steps.
2. Compute the 3x3 Neighbor-Averaged Stability Matrix S(p1, p2) = mean of cell (p1, p2) and its 8 adjacent neighbors, plus Local Variance Penalty = std(3x3 neighborhood).
3. Identify the Robust Optimum: maximize S(p1, p2) - 0.5 * Local_Std rather than picking the raw global peak max(M).
4. Compute Cliff Ratio = (Peak_Sharpe - Min_Neighbor_Sharpe) / Peak_Sharpe. Flag Cliff Ratio > 0.40 as a Fragile Spike (overfit cliff).
5. Check Parameter Monotonicity and Trade-Count Floor: mask out any cell with < 30 trades so lucky low-sample cells don't distort the plateau.
6. Generate a runnable Python script rendering side-by-side Raw Sharpe vs Smoothed Stability heatmaps highlighting the recommended center-of-plateau parameters.

## What to give back

- | Selection Method | Param 1 | Param 2 | Raw Sharpe | 3x3 Neighbor Avg Sharpe | Cliff Ratio | Verdict |
- Robust Plateau Boundaries (Safe Operating Range for Param 1 & Param 2).
- Runnable Python Heatmap & Stability Scoring Script.

## Rules

- Never recommend the raw maximum cell if it sits adjacent to negative-Sharpe neighbors (a parameter cliff).
- Limit sweeps to 2-3 structural parameters; sweeping 6+ parameters guarantees false plateaus in high dimensions.
- Verify that the chosen plateau stays profitable across both halves of the historical sample (first half vs second half split).

## Example

```text
Run hyperparameter-sensitivity-heatmap to generate a Python analyzer that takes a 2D EMA-fast (5-30) x ATR-stop (1.0-4.0) backtest grid, computes 3x3 neighbor-averaged Sharpe and Cliff Ratio, and picks the center of the widest robust plateau.
```
