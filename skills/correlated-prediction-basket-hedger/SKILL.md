---
name: correlated-prediction-basket-hedger
description: "Constructs logical-consistency baskets across correlated prediction markets (conditional ladders, mutually exclusive groups) and cross-asset hedges pairing Polymarket binary contracts with crypto/equity options or perps. Use when a trader asks: Combine bets safely"
license: MIT
effort: xhigh
metadata:
  title: "Combine bets safely"
  category: "Polymarket"
  markets: "Polymarket, Crypto, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Correlated Multi-Outcome Basket Hedger

**Combine bets safely** Spots markets that contradict each other and builds the hedge.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a few related markets. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Check if these correlated Polymarket BTC target markets (e.g., >$120K by Q2 vs >$120K by Dec) violate monotonicity."
- "Build a cross-asset hedge using Polymarket binary contracts against my equity/crypto portfolio."
- "Find Dutch-book or logical-dominance mispricings across related macro prediction markets."
- "Optimize weights across a 3-contract correlated event basket to isolate pure alpha."

## What you need

- Set of 2-10 logically linked Polymarket contracts (date ladders, threshold ladders, conditional events) OR portfolio exposure + binary hedge market.
- **Free data:** Polymarket Gamma API, Yahoo Finance (yfinance), Binance Public API

## Steps

1. Audit Monotonicity & Logical Dominance Constraints: (1) Date Ladder: P(Event by Dec) MUST >= P(Event by June); (2) Threshold Ladder: P(BTC > $100K) MUST >= P(BTC > $120K); (3) Subset Rule: P(A and B) MUST <= min(P(A), P(B)). Flag any inverted pricing as a strict Dominance Arbitrage (Long Superset + Short Subset).
2. Construct Synthetic Range/Spread Payoffs: e.g., Buy P(Event by Dec) + Sell P(Event by June) creates a pure binary payoff on the event occurring strictly in H2, priced at Spread_Cost.
3. For Cross-Asset Portfolio Hedging (e.g., hedging tariff/Fed/regulatory risk): compute Hedge Ratio = Portfolio_Event_Drawdown_$ / (1 - Binary_Ask_Price) and compare cost efficiency vs SPY/BTC put options.
4. Model Complete Joint Payoff Matrix across all mutually exclusive world states (State 1..State K) verifying worst-case loss, zero-cost convexity, and capital margin requirements.
5. Output exact leg sizes, net cost, and worst/best state PnL.

## What to give back

- | World State | Leg 1 PnL | Leg 2 PnL | Leg 3 / Portfolio PnL | Net Basket PnL |
- Logical Dominance / Monotonicity Violations Detected (if any).
- Exact Basket Execution Weights & Capital Efficiency vs Vanilla Options.

## Rules

- Verify identical resolution criteria across every leg of a date or threshold ladder—different underlying price feeds break dominance.
- Beware correlation breakdown in cross-asset hedges (e.g., a 'Fed cuts' binary pays YES while stocks STILL fall due to recession shock).
- Account for locked collateral across multiple legs when computing net Return on Capital.

## Example

```text
Run correlated-prediction-basket-hedger across Polymarket's BTC threshold ladder (>$100K, >$120K, >$150K) and date ladder (by June vs by Dec). Detect any monotonicity inversions and construct the highest-convexity range spread.
```
