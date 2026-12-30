---
name: iv-rank-skew-analyzer
description: "Computes IV Rank (IVR), IV Percentile (IVP), IV-vs-Realized-Vol (VRP) spread, 25-delta Risk Reversal skew, and term-structure slope to choose between net debit (long vol) and net credit (short vol) structures. Use when a trader asks: Are options cheap right now?"
license: MIT
effort: high
metadata:
  title: "Are options cheap right now?"
  category: "Options & futures"
  markets: "Options, Stocks, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Implied Volatility (IV) Rank, Percentile & Skew Analyzer

**Are options cheap right now?** Compares expected with real movement and picks the right structure.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Is implied volatility cheap or expensive on NVDA and SPY right now (IVR, IVP, and IV-HV spread)?"
- "Analyze BTC 25-delta put-call skew and term structure on Deribit."
- "Should I be buying debit spreads or selling iron condors on QQQ in this vol regime?"
- "Detect steep put skew or upside call-skew inversion on TSLA."

## What you need

- Underlying symbol, current 30-day ATM IV, 1-year daily OHLCV (for HV20/HV60), and 30D/60D/90D options chains.
- **Free data:** Yahoo Finance Options Chain (yfinance), Deribit Public API (Crypto Options), FRED (VIX/VXN)

## Steps

1. Compute 20-day and 60-day annualized Realized Volatility (Close-to-Close and Parkinson/Yang-Zhang range estimators) from daily OHLCV.
2. Compute Volatility Risk Premium Spread: VRP = IV30 - HV20 (positive VRP > +4 vol pts favors premium selling; negative VRP < -2 favors long gamma/debit buyers).
3. Compute IV Rank = (IV_now - IV_52w_Low) / (IV_52w_High - IV_52w_Low) and IV Percentile (% of past 252 days with IV < IV_now) using historical IV proxy or Deribit DVOL/VIX series.
4. Compute 25-Delta Skew (Risk Reversal): Skew_25d = IV(25d Put) - IV(25d Call). Steep positive skew (> +6 pts) indicates crash-hedging demand (favors put credit spreads or jade lizards); negative skew (Call IV > Put IV) signals upside FOMO squeeze.
5. Compute Term Structure Slope: Ratio = IV(30D) / IV(90D). Contango (< 0.95) = normal calm market; Backwardation (> 1.05) = acute near-term event/stress (favors calendar spreads or waiting for vol crush).
6. Output an explicit Structure Selection Matrix (Long Calls/Puts, Debit Spreads, Credit Spreads, Iron Condors, Calendars, Risk Reversals).

## What to give back

- | Volatility Metric | Current Value | Historical Context | Strategy Bias |
- 25-Delta Skew & Term Structure Table (7D, 30D, 60D, 90D Expiries).
- Recommended Optimal Options Structures (Top 2) & Structures to Avoid.

## Rules

- Never sell naked/undefined-risk premium purely because IVR > 70% if the spike is caused by an imminent binary catalyst (earnings, FDA decision, FOMC) without sizing for a 3σ gap.
- Compare IV against Yang-Zhang realized vol (captures overnight gaps), not just close-to-close vol.
- Note that yfinance free chains lack historical IV time-series—clearly state when HV/VIX proxy is used to estimate IVR.

## Example

```text
Run iv-rank-skew-analyzer on BTC options via Deribit public API (7D, 30D, 60D, 90D expiries). Compute IV vs HV20 VRP spread, 25-delta risk reversal skew, term-structure ratio, and recommend the best options structures.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
