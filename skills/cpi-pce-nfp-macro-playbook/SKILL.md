---
name: cpi-pce-nfp-macro-playbook
description: "Builds pre-release scenario matrices for Tier-1 US macro prints (CPI, Core PCE, NFP)—mapping surprise tiers against 2Y Treasury yields, DXY, ES/NQ, Gold, and BTC with post-release whipsaw rules. Use when a trader asks: Get ready for CPI and jobs day"
license: MIT
effort: high
metadata:
  title: "Get ready for CPI and jobs day"
  category: "Stocks & macro"
  markets: "Stocks, Futures, Forex, Crypto, Macro"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# CPI / PCE / NFP Macro Release Playbook

**Get ready for CPI and jobs day** Five outcomes, and what each could do to stocks, gold and BTC.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the event. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build my pre-release scenario playbook for tomorrow's 8:30 AM ET US CPI print."
- "Create a 5-tier surprise matrix for Friday's Non-Farm Payrolls (NFP) across ES, NQ, DXY, 2Y yields, and BTC."
- "Analyze the trailing 6-month trend in Core CPI, Supercore services, and Shelter before the release."
- "How do I avoid getting chopped by the 8:30 AM macro algos and trade the real 9:45 AM trend?"

## What you need

- Event type (CPI, Core PCE, or NFP), consensus forecast, prior print, whisper range, and current 2Y yield / DXY / SPX / BTC levels.
- **Free data:** FRED Public API (CPIAUCSL, CPILFESL, PCEPILFE, PAYEMS, UNRATE), BLS / BEA Public Releases, Yahoo Finance (yfinance)

## Steps

1. Pull the last 12 months of the target series from FRED to compute 3-month and 6-month annualized momentum (catching inflection points before YoY base effects show them).
2. Identify the Current Macro Regime (Inflation-Dominant: 'Good news is bad news' vs Growth-Scare: 'Bad news is bad news') by checking the trailing 60-day correlation between 2Y Treasury yields and SPX.
3. Build a 5-Tier Quantitative Surprise Matrix (Hot Tail >= +0.2% / +100K, Slightly Hot, Inline, Slightly Cool, Cold Tail <= -0.2% / -100K) specifying exact expected directional reaction for: US 2Y Yield (bps), DXY, ES/NQ, Gold, and BTC.
4. Highlight Under-the-Hood Sub-Components that routinely reverse the initial headline spike (e.g., CPI: Supercore Services ex-Housing & Owners' Equivalent Rent; NFP: prior 2-month revisions, Unemployment Rate U3, and Average Hourly Earnings MoM).
5. Enforce the Anti-Whipsaw Execution Protocol: zero market orders from T-5m to T+10m (algo stop-hunt zone); wait for 09:45 ET RTH confirmation to see whether the 08:30 AM impulse holds above/below post-release VWAP.

## What to give back

- | Surprise Tier | Headline / Core Print | 2Y Yield Move | DXY | ES / NQ | Gold | BTC | Probability |
- Under-the-Hood Sub-Component Watchlist (What Reverses the Headline Spike).
- T-5m to T+90m Anti-Whipsaw Execution Timeline.

## Rules

- Never place tight stops inside the 08:30:00-08:35:00 ET release window—liquidity thins 80% and spreads gap through stops on both sides.
- Always verify whether the market is in an Inflation-Fear or Recession-Fear regime; a weak NFP is bullish in an inflation regime (Fed cuts) but violently bearish in a recession regime.
- Check prior-month revisions immediately—a 'hot' NFP paired with -80K downward revisions often fades completely.

## Example

```text
Run cpi-pce-nfp-macro-playbook for upcoming US CPI pulling the last 12 months of CPIAUCSL and CPILFESL from FRED plus 60-day 2Y-vs-SPX correlation. Build the 5-tier cross-asset surprise matrix and 08:30-10:00 ET execution protocol.
```
