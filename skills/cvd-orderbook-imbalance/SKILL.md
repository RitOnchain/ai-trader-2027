---
name: cvd-orderbook-imbalance
description: "Analyzes Cumulative Volume Delta (CVD), spot vs perp CVD divergence, bid-ask depth imbalance, and passive limit absorption to expose hidden institutional accumulation or distribution. Use when a trader asks: Who is really buying?"
license: MIT
effort: high
metadata:
  title: "Who is really buying?"
  category: "Charts"
  markets: "Crypto, Futures"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# CVD & Orderbook Imbalance Analyzer

**Who is really buying?** Compares real buying with leverage, so you spot weak rallies.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a coin. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Check if BTC spot CVD is diverging from perp CVD right now."
- "Detect passive bid absorption at this support level on ETHUSDT."
- "Calculate top-20 level orderbook imbalance and spoof wall risk on SOL."
- "Is this rally driven by aggressive market buys or short covering?"

## What you need

- Recent aggTrades (with buyerMaker flag) and L2 orderbook snapshot (top 20-50 levels) from Binance/Bybit/Hyperliquid public APIs.
- Optional: spot AND perpetual trade feeds for cross-venue CVD comparison.
- **Free data:** Binance Public REST/WebSocket (/api/v3/depth, /api/v3/aggTrades), Bybit Public V5 Orderbook, Hyperliquid L2 Book API

## Steps

1. Compute per-bar Volume Delta = (Aggressive Buy Volume - Aggressive Sell Volume) using taker-side flags, then integrate into Cumulative Volume Delta (CVD).
2. Detect Price-CVD Absorption Divergences: Bullish Absorption = price makes lower/equal low while CVD plunges sharply (passive bids absorbing aggressive market sells); Bearish Absorption = price stalls at highs while CVD surges (passive asks absorbing market buys).
3. Compare Spot CVD vs Perp CVD: Spot leading up + Perp flat/down = healthy organic accumulation; Perp leading up + Spot flat/down = fragile leverage-driven squeeze.
4. Compute Orderbook Imbalance Ratio OBI = (Sum_Bid_Qty_TopN - Sum_Ask_Qty_TopN) / (Sum_Bid_Qty_TopN + Sum_Ask_Qty_TopN) across bands (0.25%, 0.5%, 1.0%, 2.0% from mid-price).
5. Flag potential Spoof Walls: resting liquidity clusters > 5x average level size that sit > 0.5% away and pull/cancel as price approaches within 0.15%.
6. Synthesize an Order Flow Regime verdict: Organic Trend, Passive Absorption Reversal, Leverage Squeeze, or Balanced Churn.

## What to give back

- | Metric | Value | 24h / Session Trend | Signal |
- Orderbook Depth Imbalance Table across 0.25%, 0.5%, 1.0%, 2.0% bands.
- Absorption & Divergence Verdict with exact trigger price where passive walls either hold or break.

## Rules

- Never rely on a single L2 snapshot as permanent support/resistance; resting limit orders cancel in milliseconds.
- Account for fragmented liquidity across venues: single-exchange CVD can mislead if major flow is on Coinbase spot or CME.
- Do not call bearish absorption until price actually fails to make a new high on two successive aggressive buy bursts.

## Example

```text
Run cvd-orderbook-imbalance on BTCUSDT pulling Binance spot and futures aggTrades + L2 depth (top 50 levels). Compare spot vs perp CVD, compute OBI across 0.25%-2% bands, and diagnose absorption.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
