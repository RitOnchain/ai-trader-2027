---
name: multi-leg-scaling-trailing-planner
description: "Engineers exact multi-tranche entry ladders (DCA/limit zones), partial profit-taking schedules (TP1/TP2/Runner), breakeven migration rules, and Chandelier/ATR/structural trailing stops while keeping total risk fixed at 1.0R. Use when a trader asks: Plan my entries and exits"
license: MIT
effort: medium
metadata:
  title: "Plan my entries and exits"
  category: "Risk & journal"
  markets: "Stocks, Crypto, Futures, Forex"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Multi-Leg Entry, Scaling & Trailing-Stop Planner

**Plan my entries and exits** Split entries, partial profits and a trailing stop at one fixed risk.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: entry zone and stop. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build a 3-tranche entry ladder and 3-tier take-profit plan keeping my total risk strictly at $1,000."
- "Calculate my blended average entry price and exact R-multiple payoff if I scale out 40% at 1.5R, 30% at 3R, and trail 30%."
- "Design a Chandelier ATR trailing stop vs 20-EMA trailing stop for my swing runner."
- "Compare single-entry vs 3-tranche limit scaling on this volatile crypto setup."

## What you need

- Direction (Long/Short), entry zone [E1, E2, E3], hard structural stop-loss price, total dollar risk budget ($), and ATR(14).
- **Free data:** User Entry/Stop/Target Levels, ATR / Volatility Data (yfinance / Binance)

## Steps

1. Allocate Tranche Weights across the entry zone (e.g., 40% at E1 market/top of POI, 35% at E2 50% CE, 25% at E3 bottom of POI) and solve exact unit sizes so that IF ALL 3 TRANCHES FILL and hit the identical hard stop, Total Loss == Exact Risk Budget (1.0R)—never accidentally 3x risk!
2. Compute exact Blended Average Entry Price at 1-tranche, 2-tranche, and full 3-tranche fills, plus exact unit-price levels for +1R, +2R, and +3R.
3. Design Asymmetric Partial Take-Profit Ladder: e.g., TP1 (35%-40% at 1.5R-2.0R -> funds trade & moves stop to breakeven), TP2 (35% at major opposing liquidity 3.0R), Runner (25%-30% trailed dynamically).
4. Specify Mechanical Runner Trail Logic: Chandelier Exit (Highest_High(22) - 3.0 * ATR(14)), 9/20 EMA closing trail, or HTF Swing-Low structure trail—never arbitrary mental stops.
5. Compute Blended Realized R-Multiple across partial-exit scenarios (Stopped out, TP1-only + BE, TP1+TP2, Full Runner).

## What to give back

- | Tranche / Leg | Trigger Price | Weight % | Units | Risk Contribution ($) | Action |
- | Exit Scenario | Blended R-Multiple | Net PnL ($) | Stop Migration Rule |
- Complete OCO / Limit Order Ticket Sheet ready for broker entry.

## Rules

- NEVER average down below your original structural invalidation stop—scaling in is ONLY permitted inside the pre-planned entry zone BEFORE the hard stop.
- Avoid moving stop to breakeven too early (e.g., at +0.5R); premature BE stops slash long-term expectancy by stopping out winners on normal noise.
- Verify minimum exchange order size so partial TP tranches don't get rejected for dust quantity.

## Example

```text
Run multi-leg-scaling-trailing-planner for an ETHUSDT long with $1,500 fixed risk budget, 3-tranche entry zone ($3,250, $3,180, $3,120), hard stop at $3,040, ATR(14)=$110, scaling out 40% at 2R, 35% at 3.5R, and Chandelier-trailing 25%.
```
