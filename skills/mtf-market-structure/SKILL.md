---
name: mtf-market-structure
description: "Maps swing highs/lows, Break of Structure (BOS), Change of Character (CHoCH), and premium/discount equilibrium across HTF, MTF, and LTF to enforce top-down directional bias. Use when a trader asks: Which way is the trend?"
license: MIT
effort: high
metadata:
  title: "Which way is the trend?"
  category: "Charts"
  markets: "Stocks, Crypto, Futures, Forex"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Multi-Timeframe Market Structure Analyzer

**Which way is the trend?** Checks the daily, 4-hour and 15-minute chart and gives you one clear direction.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Map the multi-timeframe market structure on BTCUSDT across 1D, 4H, and 15M."
- "Check if NVDA just printed a valid CHoCH or just a liquidity wick on the 1H."
- "Give me top-down HTF bias and LTF execution zones for ES futures."
- "Is this pullback in ETH still in a discount zone relative to the 4H dealing range?"

## What you need

- Ticker/symbol and 3 aligned timeframes (e.g., 1W/1D/4H for swing or 4H/1H/5M for intraday).
- OHLCV bars from yfinance, Binance public /api/v3/klines, or 3 uploaded chart screenshots.
- Optional: session filter (RTH only vs full Globex/24h).
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API, TradingView Chart Screenshots

## Steps

1. Identify confirmed swing points on HTF using a strict N-bar fractal rule (default N=3 left/right bars) and distinguish internal vs external range structure.
2. Classify each structural break as BOS (continuation candle body close beyond prior swing high/low) vs CHoCH (first counter-trend body close breaking the protected swing that created the extreme). Reject wick-only breaks as unconfirmed sweeps.
3. Compute the active HTF dealing range [Range_Low, Range_High] and equilibrium midpoint EQ = (Range_High + Range_Low) / 2. Label price > EQ as Premium (favor shorts in downtrend) and price < EQ as Discount (favor longs in uptrend).
4. Step down to MTF to locate unmitigated supply/demand origin zones inside the favored half of the HTF range.
5. Step down to LTF to define the exact entry confirmation trigger (LTF CHoCH + displacement candle with body > 1.5x 20-period ATR).
6. Score directional alignment from -3 (all 3 TFs bearish) to +3 (all 3 TFs bullish) and mark exact structural invalidation prices.

## What to give back

- | Timeframe | Trend Bias | Last Confirmed Event (BOS/CHoCH) | Protected Swing | Equilibrium (50%) | Price Zone |
- Top-Down Alignment Score (-3 to +3) and Narrative Summary (3 bullets max).
- Actionable Execution Map: Entry Trigger, Origin Zone, Hard Structural Invalidation, Target 1 (Internal Liquidity), Target 2 (External Range Extreme).

## Rules

- Never call a wick-only pierce a confirmed BOS or CHoCH; require a full candle body close beyond the reference swing.
- Do not trade counter to HTF trend unless price has tapped a major HTF opposing POI and printed an MTF CHoCH.
- If all 3 timeframes are in overlapping consolidation (ADX(14) < 18 on HTF & MTF), output NO-TRADE / RANGE-BOUND instead of forcing a trend bias.

## Example

```text
Run mtf-market-structure on SOLUSDT using Binance 1D, 4H, and 15M klines. Map the current dealing range, 50% equilibrium, last confirmed BOS/CHoCH on each timeframe, and exact long/short invalidation levels.
```
