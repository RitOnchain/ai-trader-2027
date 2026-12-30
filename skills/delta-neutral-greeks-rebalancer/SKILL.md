---
name: delta-neutral-greeks-rebalancer
description: "Aggregates multi-leg portfolio Greeks (Beta-Weighted SPY/BTC Delta, Gamma, Theta, Vega) and calculates exact share/futures/options hedging orders and optimal delta-rebalancing bands. Use when a trader asks: Hedge my whole portfolio"
license: MIT
effort: xhigh
metadata:
  title: "Hedge my whole portfolio"
  category: "Options & futures"
  markets: "Options, Stocks, Crypto, Futures"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Delta-Neutral Hedging & Greeks Portfolio Rebalancer

**Hedge my whole portfolio** Adds up your Greeks and gives you the exact hedge.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your positions. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Beta-weight my entire options & stock portfolio to SPY and tell me my net Delta, Gamma, Theta, and Vega."
- "How many MES/SPY shares do I need to short to neutralize my portfolio delta right now?"
- "Compute the optimal delta-hedging rebalance band to minimize transaction costs vs gamma bleed."
- "Stress-test my options book under a -5% spot crash + +8 VIX spike."

## What you need

- Open positions list (ticker, type, strike, expiry, qty, delta, gamma, theta, vega) and benchmark ticker (SPY or BTC).
- **Free data:** User Portfolio Positions CSV, Yahoo Finance (yfinance), Deribit Public API

## Steps

1. Compute 1-year rolling Beta of every equity/altcoin underlying relative to benchmark (SPY for equities, BTC for crypto).
2. Convert every position's Delta into Benchmark-Weighted Delta: BW_Delta_i = Qty * Contract_Mult * Delta_i * (Price_i / Benchmark_Price) * Beta_i.
3. Sum portfolio-level Net BW-Delta, Dollar Gamma (delta change per 1% benchmark move), Daily Net Theta ($/day), and Net Vega ($ per +1% IV move).
4. Compute Theta-to-Gamma and Theta-to-Delta efficiency ratios; flag dangerously skewed books (e.g., massive negative gamma + short vega).
5. Calculate exact Hedge Instrument Quantities (shares of SPY, MES/ES futures contracts, or BTC perps) required to bring Net BW-Delta inside user's target band (e.g., +/- 0.1% of NLV).
6. Run a 2D Stress-Test Grid: Spot (-10%, -5%, -2%, 0%, +2%, +5%, +10%) x IV (-5, 0, +5, +15 vol pts) using second-order Delta-Gamma-Vega expansion.

## What to give back

- | Portfolio Greek | Aggregate Value | % of NLV | Risk Status |
- Exact Rebalancing Hedge Ticket (Instrument, Side, Quantity, Post-Hedge Net Delta).
- 2D Stress-Test PnL Matrix (Spot Move x IV Shock).

## Rules

- Beta-weighting breaks down during systemic crashes when correlations jump to 1.0—always include a Correlation=1.0 stress row.
- Avoid over-hedging tiny delta drifts on every tick; use a Whalley-Wilmott style no-trade band so commissions don't destroy gamma scalping profit.
- Verify contract multipliers (100 for US equity options, 5 for MES, 50 for ES, 1 for Deribit BTC options).

## Example

```text
Run delta-neutral-greeks-rebalancer on a $100K portfolio holding +200 NVDA shares, short 2 NVDA 30DTE 30-delta calls, and long 1 SPY 60DTE 40-delta put. Compute SPY beta-weighted Greeks, exact MES/SPY hedge to neutralize delta, and the -10%/+10% stress grid.
```
