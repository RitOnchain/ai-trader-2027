---
name: gap-fill-orb-planner
description: "Classifies overnight gaps (Common, Breakaway, Runaway, Exhaustion), computes historical gap-fill probabilities, and maps 5M/15M/30M Opening Range Breakout (ORB) execution levels. Use when a trader asks: Trade the opening bell"
license: MIT
effort: medium
metadata:
  title: "Trade the opening bell"
  category: "Charts"
  markets: "Stocks, Futures"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Gap-Fill & Opening Range Breakout (ORB) Planner

**Trade the opening bell** How often gaps like this one fill, plus your opening-range levels.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a stock or index. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build a 15M ORB and gap-fill plan for SPY and QQQ today."
- "Classify NVDA's +4.2% overnight gap—should I play gap-and-go or gap-fill?"
- "Compute the 1-year historical gap-fill rate for gaps of this size on ES."
- "Give me exact ORB breakout, midpoint, and stop levels for TSLA."

## What you need

- Ticker, prior RTH close, today's open, first 5M/15M/30M OHLCV bars, and 1-year daily history (yfinance/Alpaca).
- **Free data:** Yahoo Finance (yfinance), Alpaca Free Market Data, Finviz Public Pages

## Steps

1. Calculate Gap Size (%) = (Open - Prior_Close) / Prior_Close and Gap-to-ATR Ratio = |Open - Prior_Close| / Daily_ATR(14).
2. Query the past 252 trading days to compute empirical same-day gap-fill probability for gaps in the same ATR bucket (e.g., 0.25-0.5 ATR vs 0.5-1.0 ATR vs > 1.0 ATR).
3. Classify Gap Type: Common/Inside-Range Gap (high fill odds), Breakaway Gap (breaks multi-week range on RVOL > 2.0, low fill odds), or Exhaustion Gap (after parabolic run, reversal risk).
4. Compute Opening Range High (ORH), Opening Range Low (ORL), OR Width = ORH - ORL, and OR Width / Daily_ATR(14). Optimal ORB setups have OR Width between 15% and 40% of Daily ATR.
5. Define ORB Long trigger (1M/5M candle close > ORH with VWAP below) and ORB Short trigger (close < ORL with VWAP above), plus Gap-Fill target at Prior RTH Close.
6. Set measured-move profit targets at 1.0x and 1.5x OR Width, with hard stop at OR midpoint (tight) or opposite OR extreme (structural).

## What to give back

- | Gap Metric | Value | Historical Fill Rate (252d) | Classification |
- ORB Level Ladder: ORH, OR Midpoint, ORL, VWAP, Prior Close (Gap Fill), 1x/1.5x OR Targets.
- Playbook Verdict: Gap-and-Go ORB vs Gap-Fill Mean Reversion with strict invalidation.

## Rules

- Abort ORB trend entries if the 15M Opening Range already consumed > 60% of Daily ATR(14) (range already spent).
- Do not blindly fade Breakaway Gaps driven by earnings beats, M&A, or FDA approvals; empirical fill rates collapse on catalyst gaps.
- Always confirm RTH open price rather than pre-market prints.

## Example

```text
Run gap-fill-orb-planner on QQQ using yfinance 1Y daily bars and today's 5M intraday bars. Compute the gap ATR multiple, 252-day fill probability for that bucket, and exact 15M ORB levels.
```
