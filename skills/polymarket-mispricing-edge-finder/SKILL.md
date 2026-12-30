---
name: polymarket-mispricing-edge-finder
description: "Compares live Polymarket YES/NO orderbook implied probabilities against base rates, primary-source news, and quantitative models to isolate at least 8% Expected Value (EV) mispricings. Use when a trader asks: Is this Polymarket bet mispriced?"
license: MIT
effort: xhigh
metadata:
  title: "Is this Polymarket bet mispriced?"
  category: "Polymarket"
  markets: "Polymarket"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Polymarket Mispricing & News-to-Odds Edge Finder

**Is this Polymarket bet mispriced?** Your edge, the expected value and a safe stake.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a market link. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan Polymarket's top 20 active macro and crypto markets for mispriced odds vs current data."
- "Calculate my true Expected Value and fractional Kelly stake on this Polymarket contract."
- "Compare CME FedWatch / polling / official filing odds against live Polymarket CLOB midpoints."
- "Find Polymarket markets where breaking news hasn't been fully priced into the orderbook yet."

## What you need

- Polymarket market slug/URL or category filter (Macro, Crypto, Politics, Tech, Earnings), plus live CLOB bid/ask.
- **Free data:** Polymarket Gamma & CLOB Public API (gamma-api.polymarket.com, clob.polymarket.com), Public News/Official Feeds

## Steps

1. Query Polymarket Gamma API (gamma-api.polymarket.com/markets) and CLOB API (clob.polymarket.com/book) to fetch exact best Bid, best Ask, Midpoint, 24h Volume, Liquidity, and Resolution Date.
2. Convert executable Ask price (not midpoint!) into Implied Break-Even Probability P_market = Ask_Price (plus any taker fee/spread).
3. Construct an independent True Probability Estimate P_true anchored strictly in verifiable base rates, reference class frequencies, CME FedWatch / sportsbook consensus / official regulatory schedules, and primary news—never gut feeling.
4. Compute Edge = P_true - P_market, Expected Value EV = (P_true * (1 - P_market)) - ((1 - P_true) * P_market), and Annualized Return on Capital ROC_ann = (EV / P_market) * (365 / Days_to_Resolution).
5. Compute Quarter-Kelly Position Size: f* = 0.25 * ((P_true - P_market) / (1 - P_market)) capped at max 5% of bankroll per uncorrelated market.
6. Require minimum Edge >= 6%-8% AND Annualized ROC >= 25% to clear opportunity cost of locked USDC collateral.

## What to give back

- | Market | Side | Ask Price | P_market | P_true | Edge % | Days to Res | Ann. ROC | 0.25x Kelly % |
- Evidence Breakdown (Base Rate, Primary Sources, Key Disconfirming Risk).
- Execution Ticket: Limit Bid vs Taker Ask, Invalidation Trigger, Early-Exit Target.

## Rules

- Never use midpoint price to compute edge on wide orderbooks—always compute EV against executable Ask (for taker) or realistic passive Bid fill.
- Account for opportunity cost of capital: tying up USDC for 9 months at 94c to make 6c (8% annualized) underperforms T-bills while carrying 100% black-swan downside.
- Always run the resolution-rule-uma-auditor skill before sizing into any market with ambiguous wording.

## Example

```text
Run polymarket-mispricing-edge-finder on active Polymarket Fed rate-cut and BTC price-target markets via gamma-api.polymarket.com. Compare executable CLOB asks against CME FedWatch / options-implied probabilities and rank top EV trades.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
