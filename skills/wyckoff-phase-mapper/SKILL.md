---
name: wyckoff-phase-mapper
description: "Maps institutional Wyckoff Schematics (Phases A-E), Selling/Buying Climax, Springs, Upthrusts After Distribution (UTAD), and Effort-vs-Result volume anomalies. Use when a trader asks: Is this a bottom or a trap?"
license: MIT
effort: high
metadata:
  title: "Is this a bottom or a trap?"
  category: "Charts"
  markets: "Crypto, Stocks, Futures, Commodities"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Wyckoff Accumulation & Distribution Phase Mapper

**Is this a bottom or a trap?** Maps the Wyckoff phase and the exact price that confirms it.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Is this multi-month base in ETH a Wyckoff Accumulation or Redistribution?"
- "Check if BTC just printed a Wyckoff Spring or a Sign of Weakness (SOW)."
- "Map Wyckoff Phases A-E and Effort-vs-Result on NVDA daily."
- "Identify whether this range breakout is a valid Sign of Strength (SOS) or UTAD."

## What you need

- Daily or 4H OHLCV + Volume data covering at least 60-180 bars of the trading range.
- Prior macro trend context (uptrend vs downtrend entering the range).
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API, FRED

## Steps

1. Identify Phase A (Stopping Action): locate Selling Climax (SC) / Buying Climax (BC) with volume >= 2.0x 20-bar average, followed by Automatic Rally/Reaction (AR) and Secondary Test (ST) on contracting volume (< 0.7x climax volume) to define the Trading Range (TR) boundaries.
2. Audit Phase B (Cause Building): measure range duration, volatility compression, and volume signature on rallies vs declines (bullish cause = higher volume on up-swings, drying up on pullbacks; bearish cause = opposite).
3. Test for Phase C (The Trap): detect a Spring (brief undercut below TR support with fast close back inside on low or climactic absorption volume) or UTAD (brief pierce above TR resistance failing back inside).
4. Verify Phase D (Markup/Markdown Confirmation): confirm Sign of Strength (SOS) / Sign of Weakness (SOW) breaking the TR edge with spread expansion (> 1.4x ATR) and volume expansion (> 1.5x SMA20), followed by Last Point of Support (LPS) / Last Point of Supply (LPSY) on light volume.
5. Apply Wyckoff's Law of Effort vs Result: flag bars with extreme volume (> 2x avg) but narrow body spread (< 0.5x ATR) at range boundaries as institutional absorption.
6. Estimate horizontal cause target range proportional to base width.

## What to give back

- | Wyckoff Event (SC/AR/ST/Spring/UTAD/SOS/LPS) | Date/Bar | Price | Volume Ratio | Status |
- Current Phase Classification (A/B/C/D/E) & Schematic Probability (Accumulation vs Distribution vs Re-accumulation).
- Execution Plan: Primary Entry (Spring Test or LPS), Hard Invalidation, Measured Move Target.

## Rules

- Never call a Spring before price actually reclaims the TR support level and holds; catching a falling knife mid-breakdown is not a Spring.
- Acknowledge schematic ambiguity during Phase B—always state the exact price trigger that confirms Accumulation vs flips the count to Redistribution.
- Require minimum 20 bars of range development before labeling a full Wyckoff schematic.

## Example

```text
Run wyckoff-phase-mapper on COIN daily bars (last 180 trading days via yfinance). Map SC/AR/ST, check for a Spring or UTAD, audit Effort-vs-Result volume anomalies, and classify the current Wyckoff phase.
```
