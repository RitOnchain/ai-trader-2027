---
name: stat-arb-cointegration-pairs
description: "Screens candidate pairs for true Engle-Granger/Johansen cointegration, estimates dynamic hedge ratios (OLS/Kalman Filter), computes Ornstein-Uhlenbeck half-life, and builds Z-score mean-reversion rules. Use when a trader asks: Find pairs that snap back"
license: MIT
effort: xhigh
metadata:
  title: "Find pairs that snap back"
  category: "Backtests & Pine Script"
  markets: "Stocks, Crypto, Futures"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Statistical Arbitrage & Cointegration Pairs Builder

**Find pairs that snap back** Tests which stocks or coins truly move together and when the gap is wide.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a list of similar tickers. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan this list of 15 semiconductor stocks for cointegrated stat-arb pairs."
- "Test ETH/BTC and SOL/ETH for cointegration and compute the OU half-life."
- "Build a Kalman-filter dynamic hedge ratio pairs strategy in Python."
- "Calculate current spread Z-score and stop-loss breakdown level for KO vs PEP."

## What you need

- Candidate universe (5-30 same-sector stocks or correlated crypto pairs), 1-2 years of aligned OHLCV data.
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API, statsmodels (Python)

## Steps

1. Restrict candidate pairings strictly to economically linked assets (same GICS sub-industry or same crypto L1/DeFi vertical) to avoid spurious statistical pairings.
2. Run Engle-Granger two-step cointegration test (and ADF test on spread residuals) on log-prices; require p-value < 0.05 across BOTH the full window and the most recent 90-day sub-window.
3. Estimate hedge ratio β via rolling OLS or Kalman Filter (preferred for adapting to slow beta drift): Spread(t) = log(Y_t) - β_t * log(X_t).
4. Compute Ornstein-Uhlenbeck mean-reversion Half-Life: regress ΔSpread(t) on Spread(t-1), HL = -ln(2) / λ. Filter for practical half-lives (2 to 30 bars).
5. Compute rolling Z-score over lookback = round(2 * Half-Life): Entry at |Z| >= 2.0, Exit at Z = 0.0 (or +/-0.25), Hard Structural Stop at |Z| >= 3.5-4.0 (regime/cointegration break).
6. Verify borrow/funding cost viability: confirm expected gross spread reversion exceeds 2x round-trip commissions + short borrow/perp funding over 2x Half-Life.

## What to give back

- | Pair (Y / X) | EG p-value | ADF p-value | Hedge Ratio (β) | OU Half-Life | Current Z-Score | Action |
- Top Pair Execution Plan (Exact Long/Short Notional Weights, Entry/Exit/Stop Z-Scores).
- Runnable Python Cointegration & Kalman Spread Script.

## Rules

- Correlation is NOT cointegration—never pair assets purely on high Pearson correlation.
- Always enforce a hard Z-score stop (e.g., |Z| > 4.0) or time stop (> 3x Half-Life); broken pairs cause unlimited losses (fundamental divergence, M&A, delisting).
- Pause pairs trading across scheduled earnings dates or major token-unlock events on either leg.

## Example

```text
Run stat-arb-cointegration-pairs across NVDA, AMD, AVGO, MRVL, TSM, QCOM, TXN, and MU using 18 months of yfinance daily log-prices. Rank valid cointegrated pairs with p < 0.05, OU half-life, and current Z-scores.
```
