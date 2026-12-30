---
name: dark-pool-block-print-tracker
description: "Analyzes FINRA off-exchange ATS (dark pool) volume shares, FINRA daily short-sale volume ratios, and large institutional block levels to locate hidden institutional support/resistance shelves. Use when a trader asks: Where did the big blocks trade?"
license: MIT
effort: medium
metadata:
  title: "Where did the big blocks trade?"
  category: "Options & futures"
  markets: "Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Dark Pool & Institutional Block Print Tracker

**Where did the big blocks trade?** Dark pool levels, and what they mean once price reacts.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a stock. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Check FINRA daily off-exchange short volume ratio and dark pool accumulation on NVDA and SPY."
- "Analyze these large dark pool block prints—are they institutional accumulation or distribution?"
- "Build a dark-pool key-level shelf map from recent block volume clusters."
- "Explain whether a 60% FINRA short volume ratio actually means heavy shorting or market-maker liquidity."

## What you need

- Ticker(s), FINRA daily reg-SHO short volume data (free CDN), FINRA ATS weekly share, and daily OHLCV bars (yfinance).
- **Free data:** FINRA ATS Free Weekly Transparency Data, FINRA Daily Short Volume Files (Free), Yahoo Finance (yfinance)

## Steps

1. Fetch FINRA daily off-exchange Short Volume vs Total Off-Exchange Volume to compute the 20-day rolling Short Volume Ratio (SVR) and its Z-score (baseline SVR is ~45-50% due to market-maker mechanics; sustained > 60% with rising price often indicates aggressive institutional buying absorbed by MM shorting, while > 60% with falling price confirms distribution).
2. Identify Dark Pool Block Price Shelves: isolate top 3-5 price levels with largest single-print off-exchange block notional (> $10M single-name, > $100M ETF).
3. Apply the Institutional Shelf Rule: because dark pool prints occur at mid-price and are reported delayed, direction is NEVER known at print time—determine polarity strictly by subsequent price reaction (Price holds ABOVE block shelf = institutional accumulation support; Price breaks BELOW = institutional distribution resistance).
4. Cross-reference with FINRA Weekly ATS share % to spot sudden spikes in off-exchange institutional participation.
5. Output an actionable Block-Shelf Level Map with clear above/below pivot rules.

## What to give back

- | Ticker | 20d Avg SVR | Latest SVR | SVR Z-Score | Price Trend | Institutional Footprint |
- Key Dark Pool Block Shelves Table (Price Level, Notional, Date, Current Polarity: Support vs Resistance).
- Execution Pivot Rules anchored to top block shelves.

## Rules

- NEVER claim a dark pool print is 'definitely a buy' or 'definitely a sell' from the raw print alone—every block has both a buyer and a seller; polarity is revealed only by price acceptance above/below the print.
- NEVER confuse FINRA Daily Short Volume (which includes routine market-maker inventory fills) with bi-monthly Short Interest.
- Flag delayed reporting (up to 24h on certain late/T-code prints) so traders don't chase stale levels.

## Example

```text
Run dark-pool-block-print-tracker on SPY, QQQ, and NVDA using FINRA free daily short-volume files and yfinance 30-day daily bars. Compute rolling SVR Z-scores, diagnose institutional footprint, and define pivot rules.
```
