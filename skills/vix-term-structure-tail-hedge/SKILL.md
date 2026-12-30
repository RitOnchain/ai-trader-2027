---
name: vix-term-structure-tail-hedge
description: "Monitors VIX9D/VIX/VIX3M term-structure ratios and VVIX to time portfolio tail-risk hedges—designing cost-efficient put spreads, put backspreads, VIX call spreads, and zero-cost collars. Use when a trader asks: Insure my portfolio"
license: MIT
effort: xhigh
metadata:
  title: "Insure my portfolio"
  category: "Options & futures"
  markets: "Options, Stocks, Futures"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# VIX Term Structure & Tail-Risk Hedge Designer

**Insure my portfolio** Compares three crash hedges inside your budget.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: portfolio size and budget. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Check VIX9D/VIX and VIX/VIX3M right now—is volatility signaling hidden stress or cheap hedging?"
- "Design a tail-risk hedge for a $250K equity portfolio targeting <= 1.5% annual drag."
- "Compare SPY 90-day 15-delta put spreads vs VIX call ratio spreads for crash protection."
- "When should I monetize (take profits on) my tail hedges during a market selloff?"

## What you need

- Portfolio value ($), portfolio beta to SPY, max annual hedge budget (% of NLV), and live ^VIX9D, ^VIX, ^VIX3M, ^VVIX readings.
- **Free data:** FRED (VIXCLS), Yahoo Finance (^VIX, ^VIX9D, ^VIX3M, ^VIX6M, SPY via yfinance), CBOE Public VIX Central Data

## Steps

1. Compute Volatility Regime Ratios: VIX9D/VIX (short-term panic gauge), VIX/VIX3M (< 0.88 complacency/cheap hedges; 0.88-0.98 normal contango; > 1.00 backwardation/active panic), and VVIX (vol-of-vol).
2. Compute Portfolio Tail Exposure: estimate dollar loss under a -10%, -20%, and -30% SPY drawdown adjusted by portfolio Beta.
3. Design 3 Competing Hedge Structures sized to the user's annual budget (e.g., 1.5%-2.0%/yr): (A) Rolling 60-90 DTE SPY Put Debit Spread (e.g., -5% / -15% strikes), (B) Zero-Cost Collar (sell 15-20d OTM call to fund 15-20d OTM put), and (C) VIX 60-90 DTE OTM Call Spread / 1x2 Backspread.
4. Simulate Exact Crash Payoff ($ and % portfolio offset) for all 3 structures under -10%, -20%, and -30% SPY shock scenarios (accounting for VIX spike convexity).
5. Define Strict Monetization Rules: roll hedges at 30 DTE during calm regimes; monetize 50% of hedge gains when VIX/VIX3M > 1.15 or VIX > 35 to redeploy cash into discounted equities.

## What to give back

- | Vol Index / Ratio | Current Level | Regime Threshold | Signal |
- | Hedge Structure | Annual Cost (% NLV) | -10% Crash Offset | -20% Crash Offset | -30% Crash Offset | Best Use Case |
- Recommended Hedge Blueprint & Monetization/Roll Calendar.

## Rules

- Never buy expensive tail hedges AFTER VIX has already spiked > 35 and VIX/VIX3M is > 1.15—hedges must be bought when VIX is cheap (< 16) and monetized during panic.
- Never leave hedges unmonetized until expiration; VIX spikes mean-revert brutally fast.
- Avoid inverse/leveraged VIX ETNs for long-term hedging due to structural tracking error and call risk.

## Example

```text
Run vix-term-structure-tail-hedge pulling ^VIX9D, ^VIX, ^VIX3M, and SPY options via yfinance for a $200,000 portfolio (1.25 beta, 1.5%/yr hedge budget). Compare SPY put spread, collar, and VIX call spread crash offsets.
```
