---
name: unusual-options-activity-filter
description: "Filters raw options flow for genuine directional institutional bets—separating aggressive ask-side opening sweeps from hedged stock-replacement collars, multi-leg spreads, and closing orders. Use when a trader asks: Is that big options bet real?"
license: MIT
effort: high
metadata:
  title: "Is that big options bet real?"
  category: "Options & futures"
  markets: "Options, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Unusual Options Activity (UOA) & Sweep Filter

**Is that big options bet real?** Separates real bets from hedges and spreads.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker or a flow list. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Audit these unusual options sweeps on AMD and META—which ones are real directional bets vs hedges?"
- "Scan yfinance options chains for contracts where today's Volume > 3x Open Interest and premium > $250K."
- "Check if this $2M put sweep on SPY is bearish speculation or a delta-hedged institutional collar."
- "Grade these 10 UOA alerts from highest to lowest institutional conviction."

## What you need

- Options chain snapshot (strike, expiry, volume, OI, bid, ask, last, IV) or pasted UOA flow feed.
- **Free data:** Yahoo Finance Options Chain (yfinance), Barchart/CBOE Free Public UOA Tables, User Flow Tape Paste

## Steps

1. Apply Hard Opening-Flow Filters: Volume / Open_Interest >= 1.5 (confirms fresh opening positions, not closing old OI), Total Notional Premium >= $150K (single-name) or >= $1M (ETFs), and DTE between 7 and 180 days (filter out pure 0DTE retail lottery noise unless institutional size).
2. Infer Trade Aggression & Side: Fill >= Ask (Aggressive Buy-to-Open), Fill <= Bid (Aggressive Sell-to-Open—do NOT misread sold calls as bullish!), Mid-price fills (flag as ambiguous/spread leg).
3. Check for Spread / Hedge Footprints: look for matching-size, same-timestamp prints at adjacent strikes (vertical spread), opposite option types (risk reversal/collar), or paired equity dark-pool block (covered call / married put).
4. Check Pre-Catalyst Timing & OTM Asymmetry: flag 15-35 delta OTM sweeps expiring right after an earnings/FDA/M&A window as highest-information bets.
5. Score each flow print 0-100 on Conviction (Vol/OI ratio, Ask-side aggression, Clean single-leg status, Chart alignment, Unusual IV uptick on print).

## What to give back

- | Ticker | Contract | Vol / OI | Est. Premium | Side (Ask/Bid) | Leg Type | Conviction (0-100) |
- Top 3 Actionable Institutional Flows with Exact Invalidation (e.g., if OI fails to rise tomorrow morning, abort).

## Rules

- Always verify next-morning Open Interest delta: if a massive sweep does NOT increase OI the next morning, it was a closing trade or intraday flip—never hold blindly.
- Never assume big OTM put buying on SPY/QQQ is a crash call; institutions routinely buy puts as portfolio tail hedges against massive long equity books.
- Avoid chasing illiquid contracts with bid-ask spreads > 10% of option mid-price.

## Example

```text
Run unusual-options-activity-filter on NVDA, AMD, PLTR, and COIN using yfinance live options chains (7DTE-60DTE). Isolate contracts with Volume > 2x OI and > $200K estimated premium, filter out likely spreads, and score conviction.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
