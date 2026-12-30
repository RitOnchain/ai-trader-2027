---
name: vwap-avwap-band-planner
description: "Computes session VWAP, standard deviation bands (+/-1σ, +/-2σ, +/-3σ), and event-anchored VWAPs (earnings, FOMC, major swing highs/lows) for mean-reversion and trend-pullback entries. Use when a trader asks: Where do I enter today?"
license: MIT
effort: medium
metadata:
  title: "Where do I enter today?"
  category: "Charts"
  markets: "Stocks, Futures, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# VWAP & Anchored VWAP Band Execution Planner

**Where do I enter today?** VWAP levels for pullbacks and fades, with a stop and a target.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Compute anchored VWAP from NVDA's last earnings gap and current std dev bands."
- "Is SPY extended past +2σ session VWAP or riding a trend band?"
- "Find the AVWAP pinch zone between the YTD high and the last FOMC low on BTC."
- "Build a session VWAP pullback vs mean-reversion plan for QQQ."

## What you need

- Intraday or daily OHLCV bars from yfinance, Alpaca, or Binance.
- Anchor timestamps/events (session open, weekly open, monthly open, last earnings date, major swing high/low).
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API, Alpaca Free Market Data

## Steps

1. Compute typical price TP = (H + L + C) / 3 and cumulative VWAP = sum(TP * Vol) / sum(Vol) from each anchor point.
2. Calculate volume-weighted variance and standard deviation bands: +/-1σ, +/-2σ, and +/-3σ around session VWAP.
3. Classify intraday regime: Trend Day (price holds strictly above +1σ or below -1σ with sloping VWAP) vs Mean-Reversion Day (price oscillates around flat VWAP between +2σ and -2σ).
4. Identify AVWAP Pinches where an upper-anchor AVWAP (e.g., swing high) and lower-anchor AVWAP (e.g., swing low or earnings day) converge within 1.5% of price, signaling imminent volatility expansion.
5. Check for AVWAP Hand-Offs: price reclaiming an event AVWAP from below and retesting it as support (institutional average buyer now in profit).
6. Generate exact execution rules: Trend pullback entry at VWAP/1σ vs Mean-reversion fade at +/-2σ only on flat VWAP slope.

## What to give back

- | Anchor Event | Anchor Date | Current AVWAP | Price Distance (%) | Slope | Regime Role |
- Session VWAP Band Ladder (-3σ to +3σ) with current Z-score position.
- Actionable Execution Plan: Trend vs Mean-Reversion setup, Stop-Loss, Target.

## Rules

- Never fade +/-2σ bands on a Trend Day when VWAP slope is steep and price is walking the outer band; fading trend days causes account blowups.
- On equities, exclude pre-market/after-hours thin volume from RTH session VWAP unless explicitly comparing extended-hours AVWAP.
- Reset intraday session VWAP at exact market open (09:30 ET for US equities, 00:00 UTC for crypto).

## Example

```text
Run vwap-avwap-band-planner on TSLA using yfinance 5M intraday bars and daily bars anchored to last earnings, YTD open, and the most recent major swing high. Output the band ladder and AVWAP pinch analysis.
```
