---
name: market-regime-classifier
description: "Classifies live market regimes using Hurst Exponent, ADX, Variance Ratio, Realized Volatility percentiles, and Hidden Markov Models (HMM) so strategies only fire in compatible regimes. Use when a trader asks: What kind of market is this?"
license: MIT
effort: high
metadata:
  title: "What kind of market is this?"
  category: "Backtests & Pine Script"
  markets: "Stocks, Crypto, Futures, Forex"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Market Regime Classifier (Trend / Mean-Reversion / Vol)

**What kind of market is this?** Trend, range or chaos, and which strategies to switch off.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Classify whether BTC is currently in a Trending, Mean-Reverting, or High-Vol Chop regime."
- "Compute the rolling Hurst Exponent and Variance Ratio on SPY over the last 6 months."
- "Build a 3-state Hidden Markov Model regime filter in Python for my quant desk."
- "Which strategy families should be turned ON vs OFF in today's volatility regime?"

## What you need

- Symbol(s), timeframe (daily or 4H), and 250-1,000 OHLCV bars from yfinance or Binance.
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API, FRED (VIX/Yields)

## Steps

1. Compute Trend vs Mean-Reversion persistence metrics: Hurst Exponent H (H > 0.55 trending, 0.45-0.55 random walk, H < 0.45 mean-reverting), ADX(14), and Lo-MacKinlay Variance Ratio VR(q).
2. Compute Volatility State: 20-day annualized Realized Volatility (RV20), RV20 / RV100 ratio (vol expansion vs compression), and 1-year RV percentile rank.
3. Classify into 4 crisp operational regimes: (1) Low-Vol Bull Trend, (2) High-Vol Directional Trend/Crash, (3) Low-Vol Compression/Mean-Reversion, (4) High-Vol Whipsaw Chop.
4. Optionally fit a 3-state Gaussian HMM (on log returns + rolling vol) using hmmlearn strictly on trailing data (expanding window) to avoid look-ahead state labeling.
5. Map each regime to an explicit Strategy Allocation Matrix (Trend-Following, Breakout, Mean-Reversion, Vol-Selling, Cash/Hedge weights).
6. Define quantitative Regime-Flip Triggers that automatically throttle or pause incompatible strategies.

## What to give back

- | Regime Indicator | Current Reading | 1Y Percentile | Regime Signal |
- Active Regime Classification & Strategy On/Off Allocation Matrix.
- Python Regime-Filter Snippet ready to plug into VectorBT/Backtrader.

## Rules

- Never fit an HMM on the full historical dataset before backtesting—full-sample HMM smoothing leaks future regime shifts into past bars.
- Hurst Exponent estimates are noisy on windows < 100 bars; enforce minimum window length >= 100.
- Require a 2-3 bar confirmation hysteresis buffer before flipping live strategy allocation to prevent regime-boundary whipsaw.

## Example

```text
Run market-regime-classifier on SPY and BTC-USD using 2 years of yfinance daily bars. Compute Hurst Exponent, ADX(14), RV20/RV100 ratio, classify the active regime, and output the strategy on/off allocation matrix.
```
