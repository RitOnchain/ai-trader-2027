---
name: overfitting-deflated-sharpe-auditor
description: "Applies Probabilistic Sharpe Ratio (PSR), Deflated Sharpe Ratio (DSR), Minimum Backtest Length (MinBTL), and Probability of Backtest Overfitting (PBO) to expose data-mined fake edges. Use when a trader asks: Is my backtest just luck?"
license: MIT
effort: xhigh
metadata:
  title: "Is my backtest just luck?"
  category: "Backtests & Pine Script"
  markets: "Stocks, Crypto, Futures, Forex"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Overfitting & P-Hacking Detector (Deflated Sharpe)

**Is my backtest just luck?** Works out if your result is skill or the best of 150 tries.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your backtest stats. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Compute the Deflated Sharpe Ratio for a backtest after testing 200 parameter combinations."
- "Audit whether my 2.4 Sharpe backtest is statistically real or p-hacked noise."
- "Calculate Minimum Backtest Length (MinBTL) needed to trust this strategy."
- "Run a full overfitting autopsy on these backtest stats before I fund it live."

## What you need

- Observed Sharpe Ratio (SR), number of observations (T), return skewness (γ3), kurtosis (γ4, where a normal distribution is 3; add 3 if the tool reports excess kurtosis), and total number of trials/configs tested (N).
- **Free data:** Backtest Metrics / Returns CSV

## Steps

1. Put the Sharpe on the same clock as the returns first: a yearly Sharpe from daily returns is divided by sqrt(252) (crypto: sqrt(365)). Every formula below uses that per-period Sharpe. Then compute the Probabilistic Sharpe Ratio (PSR) accounting for non-normal skewness and fat tails (kurtosis): standard error of SR = sqrt((1 - γ3*SR + ((γ4 - 1)/4)*SR^2) / (T - 1)).
2. Estimate the Expected Maximum Sharpe Ratio under the null hypothesis of N independent trials: E[max_SR] ≈ sqrt(V[SR]) * ((1 - γ)*Z^-1(1 - 1/N) + γ*Z^-1(1 - 1/(N*e))), where γ ≈ 0.5772 and V[SR] is the variance of the Sharpe across the trials (use 1 / (T - 1) if it is unknown).
3. Compute Deflated Sharpe Ratio DSR = Φ((SR - E[max_SR]) / SE(SR)) to quantify the probability that the observed Sharpe beats pure selection bias. Check your code: yearly Sharpe 2.1, T = 756 days, skew -0.6, kurtosis 7.5, N = 150 gives DSR ≈ 0.82, which is MARGINAL, not a pass.
4. Compute Minimum Backtest Length (MinBTL) required so that trying N configurations doesn't produce a false Sharpe >= target purely by chance: MinBTL in years ≈ (z_N / target yearly Sharpe)^2, where z_N is the bracket in step 2.
5. Audit Qualitative Overfitting Red Flags: Degrees-of-Freedom ratio (trades per free parameter < 30), magic-number thresholds (e.g., RSI < 31.7), > 40% of total PnL from top 3 trades, and unadjusted survivorship bias.
6. Issue a formal Statistical Verdict: STATISTICALLY VALID (DSR >= 0.95), MARGINAL / NEEDS OOS (0.70-0.94), or LIKELY OVERFIT (< 0.70).

## What to give back

- | Diagnostic Metric | Computed Value | Institutional Threshold | Status |
- Overfitting Red-Flag Audit Checklist (Degrees of Freedom, Top-3 Trade Concentration, Magic Numbers, Survivorship).
- Final Deployment Gate Verdict & Exact Python Formula Implementation.

## Rules

- Demand the honest total number of trials N (including discarded ideas and visual chart tweaks); underreporting N destroys DSR accuracy.
- Never accept a Gaussian Sharpe p-value on crypto or options strategies with extreme negative skew and kurtosis > 6.
- If top 3 trades account for > 50% of net profit, flag the strategy as outlier-dependent regardless of Sharpe.

## Example

```text
Run overfitting-deflated-sharpe-auditor on a strategy with annualized Sharpe 2.1, 3 years of daily returns (T=756), skew -0.6, kurtosis 7.5, discovered after testing N=150 parameter combinations. Compute PSR, DSR, MinBTL, and verdict.
```
