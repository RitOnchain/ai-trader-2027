---
name: sector-rotation-intermarket-dashboard
description: "Tracks cross-asset risk-on/risk-off signals (DXY, 10Y yields, Copper/Gold, High-Yield Credit HYG/LQD, XLY/XLP, IWM/SPY) to diagnose the business-cycle quadrant and lead sector rotation. Use when a trader asks: Where is the money rotating?"
license: MIT
effort: high
metadata:
  title: "Where is the money rotating?"
  category: "Stocks & macro"
  markets: "Stocks, Macro, Commodities, Forex, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Sector Rotation & Intermarket Correlation Dashboard

**Where is the money rotating?** Risk-on or risk-off, and which sectors are leading.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: what you need most. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Run a full intermarket macro dashboard across DXY, 10Y yields, Gold, Oil, Credit Spreads, and US sectors."
- "Are credit spreads (HYG/LQD) and XLY/XLP confirming this stock market rally or diverging?"
- "Classify the current business-cycle phase (Early Expansion, Mid-Cycle, Late-Cycle Inflation, Recession) from intermarket ratios."
- "Which sectors and asset classes have the strongest macro tailwinds this month?"

## What you need

- 90-252 days of daily OHLCV via yfinance for SPY, QQQ, IWM, TLT, HYG, LQD, GLD, COPX/HG=F, USO, UUP/DX-Y.NYB, BTC-USD, and 11 SPDR Sector ETFs.
- **Free data:** Yahoo Finance (yfinance: SPY, QQQ, IWM, DXY, ^TNX, GLD, USO, HYG, LQD, XL* ETFs), FRED (BAMLH0A0HYM2 Credit Spreads)

## Steps

1. Compute 6 Core Intermarket Risk Ratios and their 20D/50D trends: (1) Risk Appetite: XLY/XLP (Discretionary vs Staples), (2) Credit Stress: HYG/LQD & FRED High-Yield OAS, (3) Growth vs Inflation: Copper/Gold (HG=F / GC=F), (4) Breadth: RSP/SPY & IWM/SPY, (5) Financial Conditions: DXY + 10Y Yield impulse, and (6) High-Beta Liquidity Proxy: BTC / Gold.
2. Detect Cross-Asset Divergences: e.g., SPY making new highs while HYG/LQD breaks down and XLU/XLP outperform = classic institutional stealth distribution.
3. Classify the Active Business-Cycle Regime: Reflation/Early Expansion (Tech, Discretionary, Small Caps, Crypto), Mid-Cycle Growth (Industrials, Financials, Semis), Late-Cycle Stagflation (Energy, Commodities, Gold, Healthcare), or Contraction/Deflation (Long Treasuries TLT, Utilities, Staples, USD).
4. Compute rolling 30-day Cross-Asset Correlation Matrix to flag regime shifts (e.g., positive vs negative Stock-Bond correlation).
5. Output a clear Overweight / Neutral / Underweight Sector & Asset Allocation Matrix.

## What to give back

- | Intermarket Ratio | Current Level | 20d Trend | 50d Trend | Risk Signal (Risk-On/Off) |
- Business-Cycle Classification & Divergence Alerts.
- Overweight vs Underweight Sector & Cross-Asset Allocation Table.

## Rules

- Never act on a single-day intermarket ratio move; require 5-to-20-day trend confirmation and structural S/R breaks.
- Remember that Stock-Bond correlation flips positive during high-inflation regimes—TLT does not hedge equities when inflation is re-accelerating.
- Always check credit spreads (HYG/LQD and HY OAS) first; credit markets consistently lead equity tops by weeks.

## Example

```text
Run sector-rotation-intermarket-dashboard pulling 1Y yfinance data for SPY, IWM, RSP, TLT, HYG, LQD, GLD, HG=F, UUP, BTC-USD, and all 11 XL* sector ETFs. Score all 6 intermarket ratios, detect divergences, and classify the business-cycle quadrant.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
