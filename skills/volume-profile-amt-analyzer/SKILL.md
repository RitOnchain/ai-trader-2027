---
name: volume-profile-amt-analyzer
description: "Computes session and composite Volume Profile (POC, VAH, VAL, HVN, LVN, single prints) and applies Auction Market Theory (80% Rule, Value Area migration, initiative vs responsive activity). Use when a trader asks: Where is the fair price?"
license: MIT
effort: high
metadata:
  title: "Where is the fair price?"
  category: "Charts"
  markets: "Futures, Crypto, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Volume Profile & Auction Market Theory (VAH/VAL/POC) Analyzer

**Where is the fair price?** Finds where most trading happened and where price moves fast.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build a 30-day composite volume profile for BTC and mark VAH, VAL, and POC."
- "Is ES in balance or imbalance right now under Auction Market Theory?"
- "Check if today's open triggered the 80% Value Area fill rule on NQ."
- "Locate the nearest Low Volume Nodes (LVNs) where price will slice fast."

## What you need

- Intraday OHLCV bars (1M, 5M, or 15M) over 1-30 sessions from Binance/Bybit/yfinance.
- Value Area percentage (default 70%) and price bin size (tick or ATR-scaled).
- **Free data:** Binance Public REST API, Yahoo Finance (yfinance), Bybit Public V5 API

## Steps

1. Aggregate volume across price bins using OHLCV bar distribution to construct the volume histogram over the selected composite or session window.
2. Identify Point of Control (POC = highest-volume price bin) and expand outward from POC until 70% of total volume is captured to set Value Area High (VAH) and Value Area Low (VAL).
3. Detect High Volume Nodes (HVN: local peaks > 1.5x mean bin volume, acting as magnets/chop) and Low Volume Nodes (LVN: troughs < 0.4x mean bin volume, acting as rejection/fast-transit zones).
4. Classify market state via Auction Market Theory: Balanced (overlapping VA vs prior session, mean-reversion favored) vs Imbalanced/Trending (VA migrating higher/lower, initiative breakout favored).
5. Test the 80% Rule: if price opens outside prior day's VA, re-enters VA, and holds two consecutive 30-minute periods inside VA, flag high-probability traversal to the opposite VA boundary.
6. Mark naked/virgin POCs (untested prior session POCs) as high-priority magnetic targets.

## What to give back

- | Profile Metric | Price Level | Distance from Spot (%) | AMT Role |
- Composite Structure Map: Key HVNs, Key LVNs, Virgin POCs, and Value Area Migration Trend.
- AMT Playbook: Balanced Fade Plan vs Imbalanced Breakout Plan with clear invalidation.

## Rules

- Note explicitly that OHLCV-approximated volume profiles differ slightly from tick-by-tick exchange TPO/volume profiles; widen zone buffers by 0.1-0.2%.
- Never fade an initiative breakout out of a multi-day balance area on heavy volume (RVOL > 2.0).
- Distinguish regular trading hours (RTH) profiles from 24h overnight profiles on US equity index futures.

## Example

```text
Run volume-profile-amt-analyzer on BTCUSDT using the last 14 days of Binance 15M bars. Compute composite POC, VAH, VAL, top 3 HVNs/LVNs, any virgin daily POCs, and classify the current AMT state.
```
