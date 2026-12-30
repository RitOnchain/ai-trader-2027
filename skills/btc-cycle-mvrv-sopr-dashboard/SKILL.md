---
name: btc-cycle-mvrv-sopr-dashboard
description: "Synthesizes Bitcoin macro cycle valuation using MVRV Z-Score, Realized Price, SOPR/STH-SOPR, Puell Multiple, 200-Week MA multiple, and Mayer Multiple to time macro accumulation and distribution. Use when a trader asks: Where are we in the BTC cycle?"
license: MIT
effort: high
metadata:
  title: "Where are we in the BTC cycle?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Bitcoin Cycle & MVRV / SOPR On-Chain Dashboard

**Where are we in the BTC cycle?** A heat score from 0 to 100, with the key price floors.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: what you need most. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Where is Bitcoin in the macro cycle right now based on MVRV, Mayer Multiple, and 200W MA?"
- "Compute BTC's current cycle heat score (0-100) for long-term DCA vs profit-taking."
- "Check whether Short-Term Holder SOPR just reset below 1.0 (bull-market dip buy signal)."
- "Give me an objective on-chain macro valuation dashboard for BTC."

## What you need

- BTC spot price, historical daily closes (for 200D/200W MA, Mayer Multiple), and free on-chain metrics (Realized Cap, MVRV, Hashrate, Miner Revenue).
- **Free data:** CoinMetrics Community Free API, Blockchain.com Free Charts API, BGeometrics / CheckOnChain Free Metrics, Yahoo Finance (yfinance)

## Steps

1. Pull BTC daily price history and free CoinMetrics/Blockchain.com on-chain series (CapMVRVCur, CapRealUSD, RevUSD, HashRate).
2. Compute Core Cycle Multiples: (1) MVRV Ratio & Z-Score (< 0.5 deep value, > 3.5-6.0 cycle euphoria), (2) Mayer Multiple = Price / 200D_SMA (< 0.8 undervalued, > 2.4 overheated), (3) 200-Week MA Multiple, and (4) Puell Multiple = Daily_Miner_Issuance_USD / 365D_MA.
3. Evaluate Profit-Taking Pressure: SOPR / Realized Profit-Loss ratio (bull-market pullbacks resetting near 1.0 mark healthy support; sustained < 1.0 marks bear-market capitulation).
4. Normalize each indicator onto a 0-100 Cycle Heat Scale using historical percentile bands (adjusted for diminishing-return cycle dampening).
5. Compute Composite Cycle Heat Score (0-100) and map to 5 allocation zones: Generational Buy (0-20), Accumulation (21-40), Mid-Cycle Hold (41-65), Scale-Out Distribution (66-85), Euphoria Peak Risk (86-100).
6. Provide exact USD price levels corresponding to key structural floors (Realized Price, 200D SMA, 200W SMA).

## What to give back

- | On-Chain / Cycle Metric | Current Value | Historical Value Zone | Overheated Zone | Heat (0-100) |
- Composite BTC Cycle Heat Score (0-100) & Macro Allocation Zone.
- Key Structural Price Floors & Distribution Ladder Levels.

## Rules

- Account for diminishing cycle amplitude: each BTC cycle peak has produced slightly lower MVRV Z-Score maxima than 2013/2017—never wait blindly for 2017 extremes.
- On-chain cycle indicators are macro allocation tools (months/quarters), never short-term intraday timing signals.
- Explicitly note ETF custody wallets distort certain legacy coin-age metrics.

## Example

```text
Run btc-cycle-mvrv-sopr-dashboard using yfinance BTC-USD history and CoinMetrics Community free API. Compute MVRV, Mayer Multiple, 200W MA multiple, Puell proxy, and the 0-100 Cycle Heat allocation table.
```
