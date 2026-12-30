---
name: global-central-bank-liquidity-tracker
description: "Computes US Net Liquidity (Fed Balance Sheet - TGA - ON RRP) and G4 Global Central Bank Liquidity impulse (Fed + ECB + BOJ + PBOC in USD terms) with 10-to-12-week lead-lag mapping for BTC and Nasdaq. Use when a trader asks: Are central banks adding money?"
license: MIT
effort: high
metadata:
  title: "Are central banks adding money?"
  category: "Stocks & macro"
  markets: "Macro, Crypto, Stocks, Forex, Commodities"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Global Central Bank (Fed / BOJ / ECB / PBOC) Liquidity Tracker

**Are central banks adding money?** US and global liquidity in one score for BTC and Nasdaq.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: what you need most. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Calculate current US Net Liquidity (WALCL - TGA - RRP) and 4-week/12-week impulse from FRED."
- "Is global central bank liquidity expanding or contracting right now for BTC and QQQ?"
- "Track Treasury General Account (TGA) refills/drains and Reverse Repo (RRP) depletion impact."
- "Monitor BOJ yen carry-trade stress (USDJPY + JGB yields) and global M2 momentum."

## What you need

- FRED weekly/daily series: WALCL (Fed Total Assets), WTREGEN (Treasury General Account), RRPONTSYD (ON RRP), ECBASSETSW, JPNASSETS, DEXJPUS, DEXUSEU.
- **Free data:** FRED Public API (WALCL, WTREGEN, RRPONTSYD, ECBASSETSW, JPNASSETS, DEXJPUS, DEXUSEU)

## Steps

1. Pull latest FRED data and compute US Net Liquidity: US_Net_Liq = WALCL - WTREGEN - RRPONTSYD (all normalized to USD billions).
2. Compute 1-week, 4-week, and 13-week Rate-of-Change ($B and %) in US Net Liquidity, separating each driver (Fed QT pace vs TGA tax-season drains/spending injections vs ON RRP buffer release).
3. Convert ECB (EUR * DEXUSEU) and BOJ (JPY / DEXJPUS) balance sheets to USD terms to compute G3/G4 USD Global Liquidity Impulse (noting FX valuation effects when DXY surges/falls).
4. Audit Yen Carry-Trade Stress Gauge: track USDJPY 20-day velocity and US-Japan 2Y/10Y rate differential—flag rapid USDJPY drops (> -3% in 5 days) as acute global cross-asset deleveraging risk.
5. Map the 8-to-12-week Liquidity Lead-Lag Signal into a -5 to +5 Macro Liquidity Score for high-beta assets (BTC, QQQ, Gold).

## What to give back

- | Liquidity Component | Latest ($B) | 4-Week Delta ($B) | 13-Week Delta ($B) | Impulse Direction |
- US Net Liquidity & G4 Global Liquidity Score (-5 to +5) + Yen Carry-Trade Stress Status.
- 4-to-12 Week Positioning Bias for BTC, Nasdaq (QQQ), and Gold.

## Rules

- Always check unit scaling on FRED series (WALCL is in millions, WTREGEN in millions, RRPONTSYD in billions, ECBASSETSW in millions of euros, JPNASSETS in 100 million yen)—unit mismatch errors ruin the formula!
- Note FRED weekly reporting lags (Fed H.4.1 releases Thursdays 4:30 PM ET for Wednesday balance sheet).
- Global liquidity sets the multi-month tide, not next Tuesday's intraday candle—never use weekly balance sheets for 5-minute entries.

## Example

```text
Run global-central-bank-liquidity-tracker pulling FRED WALCL, WTREGEN, RRPONTSYD, ECBASSETSW, JPNASSETS, DEXJPUS, and DEXUSEU. Normalize all units to USD billions, compute 4W/13W US Net Liquidity & G3 impulse, and score BTC/QQQ tailwinds.
```
