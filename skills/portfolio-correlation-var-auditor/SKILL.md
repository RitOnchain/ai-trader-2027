---
name: portfolio-correlation-var-auditor
description: "Computes real portfolio correlation matrices, Effective Number of Independent Bets (ENIB), Historical & Cornish-Fisher VaR/CVaR (Expected Shortfall), and stress-tests hidden factor crowding. Use when a trader asks: Am I really diversified?"
license: MIT
effort: high
metadata:
  title: "Am I really diversified?"
  category: "Risk & journal"
  markets: "Stocks, Crypto, Futures, Options"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Portfolio Correlation & Tail-Risk VaR Auditor

**Am I really diversified?** Shows how many separate bets you truly have.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your positions. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Audit my 10 open positions—do I really have 10 independent trades or 1 giant leveraged beta bet?"
- "Compute 95% and 99% Historical VaR and Expected Shortfall (CVaR) for my current portfolio."
- "Calculate the Effective Number of Independent Bets (ENIB) across my crypto/equity holdings."
- "Stress-test my book against a 2020 COVID shock, 2022 rate-shock, and -15% BTC weekend crash."

## What you need

- Open positions table (symbol, side, notional USD, stop-loss) and 252 days of daily historical returns (yfinance/Binance).
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API, User Open Positions CSV

## Steps

1. Build the 90-day and 252-day Asset Return Correlation Matrix across all open positions and flag any pair with pairwise correlation r >= 0.75 as a Redundant Risk Cluster.
2. Compute Effective Number of Independent Bets (ENIB) via Principal Component Analysis (eigenvalues of correlation matrix): ENIB = (sum(λ_i))^2 / sum(λ_i^2). Expose illusions of diversification (e.g., 8 altcoins often equal ENIB = 1.3 independent bets).
3. Compute 1-Day and 10-Day Portfolio Volatility, 95% & 99% Historical Value-at-Risk (VaR), and Conditional VaR / Expected Shortfall (CVaR = mean loss in the worst 5% / 1% tail days).
4. Run Historical & Hypothetical Crash Stress Tests: compute exact dollar drawdown under (a) SPY -5% / QQQ -7% day, (b) BTC -15% / Alts -30% weekend flush, and (c) Correlation-Spikes-to-0.95 liquidity panic.
5. Prescribe exact Risk Trims: identify the top 2 positions contributing the largest Marginal Contribution to Risk (MCTR).

## What to give back

- | Risk Metric | Value ($) | % of Equity | Institutional Limit | Status |
- High-Correlation Clusters Table (r >= 0.75) & Effective Number of Independent Bets (ENIB).
- Marginal Contribution to Risk (MCTR) per Position & Stress-Test Shock Table.

## Rules

- Never rely solely on Gaussian parametric VaR—financial and crypto returns are fat-tailed; always report Historical CVaR (Expected Shortfall).
- Remind traders that equity/crypto correlations surge toward 1.0 during systemic liquidations, invalidating calm-market diversification.
- Compute risk on gross notional AND beta-adjusted net exposure.

## Example

```text
Run portfolio-correlation-var-auditor on a $100K book holding $35K NVDA, $25K AMD, $20K AVGO, $25K BTC-USD, and $15K SOL-USD using 1Y yfinance daily returns. Output the correlation matrix, ENIB, 99% CVaR, MCTR, and crash stress tests.
```
