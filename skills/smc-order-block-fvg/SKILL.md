---
name: smc-order-block-fvg
description: "Detects institutional Order Blocks (OB), Breaker Blocks, and 3-candle Fair Value Gaps (FVG/IFVG) with displacement validation and mitigation tracking. Use when a trader asks: Find the big-money zones"
license: MIT
effort: high
metadata:
  title: "Find the big-money zones"
  category: "Charts"
  markets: "Crypto, Futures, Forex, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# SMC / ICT Order Block & Fair Value Gap Mapper

**Find the big-money zones** Order blocks and fair value gaps scored 0 to 100, with entry and stop.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker and timeframe. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Find unmitigated bullish order blocks and FVGs on NQ 15M."
- "Check if this bearish FVG just inverted into an IFVG on BTC 1H."
- "Rank the highest-probability ICT POIs below current price on EURUSD 4H."
- "Which order blocks on SPY are already mitigated vs fresh?"

## What you need

- Symbol, timeframe, and last 150-300 OHLCV candles (via yfinance, Binance API, or chart image).
- ATR(14) threshold for displacement (default >= 1.5x ATR).
- **Free data:** Binance Public REST API, Yahoo Finance (yfinance), TradingView Screenshots

## Steps

1. Scan every 3-candle sequence (C1, C2, C3) for Fair Value Gaps: bullish FVG if Low(C3) > High(C1); bearish FVG if High(C3) < Low(C1). Filter out micro-gaps smaller than 0.25 * ATR(14).
2. Compute each FVG's Consequent Encroachment (CE = 50% midpoint) and track mitigation status: Fresh (untouched), Partially Mitigated (wick into gap, closed outside), Fully Mitigated (body closed through), or Inverted (IFVG: opposite body close flips polarity).
3. Identify valid Order Blocks: the last opposite-colored candle immediately preceding a displacement impulse (C2 body >= 1.5 * ATR(14)) that creates both an FVG and a structural BOS.
4. Check for Breaker Blocks: failed Order Blocks where price breaks through with displacement, converting former support OB into bearish resistance (and vice versa).
5. Score each POI on a 0-100 institutional quality rubric: +25 HTF alignment, +25 liquidity sweep prior to OB creation, +20 clean FVG overlap, +15 unmitigated status, +15 premium/discount confluence.
6. Output ranked POIs ordered by proximity to spot price and composite score.

## What to give back

- | POI Type (OB/FVG/IFVG/Breaker) | Direction | Price Range | 50% CE | Status | Quality Score (0-100) |
- Top 2 Actionable Setups: Entry Level (Open vs 50% CE), Stop-Loss (beyond OB wick + 0.15 ATR buffer), Risk-to-Reward to opposing liquidity.

## Rules

- Reject any Order Block that did not cause a Break of Structure or leave an imbalance (FVG); random down-candles in a rally are not OBs.
- Discard OBs mitigated more than twice unless they have flipped into confirmed Breaker Blocks.
- Flag low-volume overnight/holiday FVGs as lower reliability than RTH or London/NY killzone gaps.

## Example

```text
Run smc-order-block-fvg on ETHUSDT 1H (last 200 candles from Binance). List all fresh bullish/bearish OBs, unmitigated FVGs with 50% CE levels, and any active IFVGs scored 0-100.
```
