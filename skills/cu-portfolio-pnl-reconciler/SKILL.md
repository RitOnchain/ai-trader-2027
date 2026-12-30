---
name: cu-portfolio-pnl-reconciler
description: "Reads open positions across 1-3 brokerage/exchange portfolio tabs via Opus 5.6 Computer Use to compile one unified Net Exposure, Unrealized PnL, Margin Utilization, and Stop-Loss Coverage audit. Use when a trader asks: Check all my open trades"
license: MIT
effort: high
metadata:
  title: "Check all my open trades"
  category: "Hands-free"
  markets: "Stocks, Crypto, Futures, Options"
  computer-use: "yes"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Broker Portfolio & Open-P&L Visual Reconciler

**Check all my open trades** Total risk across accounts, and any trade with no stop.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your broker tabs open. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.
6. Stay read-only on screen: look, scroll and switch tabs. Never click buy, sell, close, cancel or submit, and stop at any login or pop-up.

## When to use

- "Read my open Alpaca/IBKR and Binance portfolio tabs and reconcile my total net exposure and unrealized PnL."
- "Audit all my open positions on screen—are any missing a resting hard stop-loss order?"
- "Check my combined margin utilization and daily PnL across my open trading tabs against my daily loss limit."
- "Export my current live positions from screen into a clean CSV for my risk dashboard."

## What you need

- 1-3 already-logged-in read-only broker/exchange portfolio & open-orders tabs visible on screen, plus user's hard risk limits.
- **Free data:** Open Broker / Exchange Portfolio Tabs (Read-Only Computer Use), Local Risk Limits Config

## Steps

1. Capture the Positions table AND Working/Open Orders table on each open broker/exchange tab without clicking any Close/Cancel/Flatten buttons.
2. Extract every active position: Venue, Symbol, Side, Qty, Avg Entry, Mark Price, Notional Value ($), Unrealized PnL ($ and %), and Liquidation Price (if perps/margin).
3. Cross-check every open position against the Working Orders tab to flag UNPROTECTED POSITIONS (open positions with zero resting stop-loss order attached—Severity: CRITICAL).
4. Aggregate Cross-Venue Totals: Combined Net Equity, Gross Long Exposure, Gross Short Exposure, Net Beta/Directional Exposure, Total Daily PnL (Realized + Unrealized), and Margin Utilization %.
5. Compare Combined Daily PnL and Position Sizes against user's Circuit-Breaker Guardrails (the drawdown-circuit-breaker-guardrails skill) and flag any breaches immediately.

## What to give back

- | Venue | Symbol | Side | Notional ($) | Unrealized PnL ($) | Stop Order Attached? | Distance to Stop/Liq | Risk Status |
- Unified Cross-Venue Summary (Total NLV, Gross/Net Exposure, Combined Daily PnL vs Circuit-Breaker Limit).
- CRITICAL ALERTS: Unprotected Positions & Margin/Concentration Warnings.

## Rules

- ABSOLUTE READ-ONLY RULE: NEVER click Close, Flatten, Cancel, Reverse, or Submit buttons on any broker/exchange screen. Report alerts so the human acts.
- NEVER read, capture, or log API key pages, account numbers, SSNs, or password managers.
- Verify currency denomination (USD vs USDT vs EUR vs INR) before summing cross-venue totals.

## Example

```text
Run cu-portfolio-pnl-reconciler across my open broker Positions and Open Orders tabs (strictly read-only). Reconcile unified net exposure, total daily PnL vs my -$1,500 daily stop, and flag any open position missing a hard stop order.
```
