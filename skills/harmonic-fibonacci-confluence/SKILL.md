---
name: harmonic-fibonacci-confluence
description: "Calculates exact Fibonacci retracements, extensions, Golden Pocket (0.618-0.65), and XABCD harmonic Potential Reversal Zones (Gartley, Bat, Butterfly, Crab) with strict ratio tolerances. Use when a trader asks: Check my harmonic pattern"
license: MIT
effort: medium
metadata:
  title: "Check my harmonic pattern"
  category: "Charts"
  markets: "Forex, Crypto, Stocks, Futures"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Harmonic & Fibonacci Confluence Mapper

**Check my harmonic pattern** Measures every Fibonacci leg and says valid or not valid.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker and timeframe. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Check if this XABCD swing on EURUSD forms a valid Bullish Bat or Gartley."
- "Find multi-swing Fibonacci confluence clusters and Golden Pocket on BTC 4H."
- "Compute the Potential Reversal Zone (PRZ) and 1.272/1.618 targets on AAPL."
- "Validate whether this harmonic pattern meets strict harmonic Fibonacci ratios."

## What you need

- Symbol, timeframe, and OHLCV data (last 100-250 bars).
- Ratio tolerance band (default +/- 3% of ideal Fib ratio).
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API

## Steps

1. Extract the last 5 major ZigZag pivot swings (X, A, B, C, D) using an ATR-filtered swing threshold (min leg size >= 2.5x ATR).
2. Compute leg ratios: B/XA, C/AB, D/XA, and D/BC.
3. Match against strict harmonic templates: Gartley (B=0.618 XA, D=0.786 XA), Bat (B=0.382-0.50 XA, D=0.886 XA), Butterfly (B=0.786 XA, D=1.272-1.618 XA), Crab (B=0.382-0.618 XA, D=1.618 XA).
4. Build a multi-leg Fibonacci Confluence Cluster map by overlapping primary impulse retracements (0.382, 0.50, 0.618, 0.65, 0.786) with secondary leg AB=CD extensions (1.0, 1.272, 1.618). Highlight clusters where >= 3 ratios fall within 0.5% price width.
5. Define the Potential Reversal Zone (PRZ) boundaries and require LTF price-action confirmation (rejection candle or RSI divergence) inside the PRZ.
6. Set standard harmonic targets at 0.382 AD (Target 1) and 0.618 AD (Target 2) with stop beyond X (or 1.13 XA for Bat/Gartley).

## What to give back

- | Leg Ratio | Measured Value | Ideal Template Value | Tolerance Pass? |
- Fibonacci Confluence Clusters Table (Zone Price Range, Overlapping Ratios Count, Strength).
- PRZ Trade Plan: Entry Band, Stop-Loss, Target 1 (0.382 AD), Target 2 (0.618 AD), R:R.

## Rules

- Never force a harmonic label if any leg ratio misses ideal tolerances by > 5%; output NO VALID HARMONIC.
- Never place blind limit orders in a PRZ during strong momentum blowouts (RSI > 80 or < 20 without divergence); require candle confirmation.
- Always anchor Fibonacci swings to exact wick extremes, not mixed wick/body anchors.

## Example

```text
Run harmonic-fibonacci-confluence on ETHUSDT 4H (last 180 Binance bars). Detect any valid Gartley/Bat/Butterfly/Crab XABCD patterns, map Golden Pocket and 3+ ratio confluence clusters, and output the PRZ plan.
```
