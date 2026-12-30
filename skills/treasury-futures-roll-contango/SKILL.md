---
name: treasury-futures-roll-contango
description: "Analyzes futures term-structure roll yield (contango vs backwardation) in commodities/VIX/crypto futures and US Treasury yield-curve steepeners/flatteners (2s10s, 5s30s) for carry and macro trades. Use when a trader asks: What does holding futures cost?"
license: MIT
effort: high
metadata:
  title: "What does holding futures cost?"
  category: "Options & futures"
  markets: "Futures, Macro, Commodities"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Treasury Yield & Futures Roll / Contango Analyzer

**What does holding futures cost?** Roll cost on oil, gas and VIX, plus what the yield curve is saying.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a futures contract. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Calculate annualized roll yield and contango drag on Crude Oil (CL), Natural Gas (NG), or VIX futures."
- "Analyze the US Treasury 2s10s and 5s30s yield curve—is this a bull steepener or bear steepener?"
- "Quantify ETF contango decay risk on USO, UNG, or UVXY before holding overnight."
- "Compare spot vs front-month vs 3-month futures basis for carry trades."

## What you need

- Futures curve contract prices (F1, F2, F3, F6) with days-to-expiry, OR FRED Treasury yields (DGS2, DGS5, DGS10, DGS30).
- **Free data:** FRED Public API (DGS2, DGS10, DGS30, T10Y2Y), Yahoo Finance Futures (CL=F, NG=F, GC=F, ZN=F), Cboe VX futures settlement prices

## Steps

1. For Futures Curves: compute Front-to-Second spread S = (F2 - F1) / F1 and Annualized Roll Yield = ((F1 - F2) / F2) * (365 / (DTE2 - DTE1)). Positive = Backwardation (long carry tailwind); Negative = Contango (long carry headwind / short carry tailwind).
2. Quantify ETF Roll-Drag Impact: show exact annualized % bleed suffered by long-only futures ETFs (e.g., UNG, VXX, UVXY) when rolling up a steep contango curve.
3. For Treasury Curves: pull FRED DGS2, DGS5, DGS10, DGS30, calculate 2s10s and 5s30s spreads (bps), and classify the 20-day curve regime into the 4 Macro Quadrants: Bull Steepener (yields down, 2y faster—recession/Fed cuts), Bear Steepener (yields up, 10y/30y faster—inflation/fiscal risk), Bull Flattener, or Bear Flattener.
4. Compute DV01-neutral hedge ratios for steepener/flattener futures spreads (e.g., ZT vs ZN vs ZB).
5. Translate curve structure into actionable equity/gold/USD cross-asset implications.

## What to give back

- | Contract / Tenor | Price / Yield | Spread vs Front (bps/%) | Annualized Roll Yield | Structure State |
- Yield Curve Quadrant Diagnosis (Bull/Bear Steepener/Flattener) & Cross-Asset Impact.
- Actionable Carry / Spread Blueprint & Roll-Date Warnings.

## Rules

- Never treat VIX spot as a tradeable asset—VIX ETFs and options price off VIX futures (VX1/VX2), not spot VIX.
- Account for seasonality in Natural Gas (winter vs shoulder months) and agricultural futures before calling contango 'abnormal'.
- Always check DV01 parity before trading multi-tenor bond spreads.

## Example

```text
Run treasury-futures-roll-contango pulling FRED DGS2, DGS5, DGS10, DGS30 over the last 60 trading days plus front/second month CL and VX futures prices. Classify the Treasury curve quadrant and compute annualized VIX/CL roll yields.
```
