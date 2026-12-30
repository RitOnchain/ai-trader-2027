---
name: prediction-catalyst-watchlist-builder
description: "Builds a timestamped 7-to-14-day catalyst calendar linking upcoming scheduled releases (CPI, FOMC, Supreme Court, SEC deadlines, earnings) directly to liquid Polymarket contracts with pre-planned If-Then price targets. Use when a trader asks: What moves markets this week?"
license: MIT
effort: medium
metadata:
  title: "What moves markets this week?"
  category: "Polymarket"
  markets: "Polymarket, Stocks, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Breaking-News Latency & Catalyst Watchlist Builder

**What moves markets this week?** Every release, its official source and an if-this-then-that plan.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: what you need most. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build my 14-day Polymarket catalyst calendar with exact UTC release times and primary-source links."
- "Create an If-Then reaction sheet for tomorrow's CPI / FOMC release on Polymarket."
- "Which liquid Polymarket contracts have binary resolution catalysts in the next 7 days?"
- "Map the exact primary-source URLs that move these 5 prediction markets fastest."

## What you need

- Time horizon (7-14 days), focus sectors (Macro, Crypto, Politics, Tech/Earnings), and minimum market liquidity ($50K+).
- **Free data:** Polymarket Gamma API, FRED Release Calendar, SEC EDGAR / Federal Reserve / Court Dockets

## Steps

1. Pull active Polymarket markets resolving or facing scheduled interim milestones within the next 7-14 days with > $50K liquidity.
2. Map every market to its exact Primary Source of Truth (e.g., bls.gov for CPI/NFP, federalreserve.gov for FOMC, supremecourt.gov for rulings, sec.gov for filings, official exchange feeds) and exact UTC release timestamp.
3. Pre-compute Conditional If-Then Fair Value Tables BEFORE the event (e.g., If Core CPI <= 0.2% MoM -> Fair Value YES = 82c; If 0.3% -> 55c; If >= 0.4% -> 20c) so execution is instant and unemotional when the print hits.
4. Identify Secondary/Laggard Markets that reprice 30-180 seconds slower than the headline market (e.g., 'How many total cuts in 2026?' lags 'Next FOMC cut?' immediately after CPI).
5. Set pre-event limit-order traps (resting bids/asks outside consensus) to catch panicked retail market-order overshoots.

## What to give back

- | Date & Time (UTC / the trader's local time) | Catalyst Event | Primary Source | Target Polymarket Contract(s) | Current Odds | Liquidity |
- Pre-Built If-Then Fair Value Matrix for the Top 3 Imminent Catalysts.
- Laggard-Contract Spillover Opportunities & Resting Limit Trap Levels.

## Rules

- Never trade off unverified social-media rumors during high-stakes releases; anchor execution strictly to the named Primary Source.
- Account for Polymarket's short matching delay on certain fast-moving sports/live markets and gas/RPC congestion during peak news bursts.
- Cancel stale resting limit orders immediately if a catalyst is delayed or rescheduled.

## Example

```text
Run prediction-catalyst-watchlist-builder for the next 14 days covering US macro releases (CPI, PCE, NFP, FOMC) and top crypto regulatory/price Polymarket contracts. Include exact times in UTC and my local time, primary sources, and If-Then fair-value tables.
```
