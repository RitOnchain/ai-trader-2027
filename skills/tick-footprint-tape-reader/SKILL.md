---
name: tick-footprint-tape-reader
description: "Interprets diagonal bid/ask footprint imbalances, stacked imbalances, unfinished auctions, Point of Control migrations, and trapped buyers/sellers at candle extremes. Use when a trader asks: Read the tape"
license: MIT
effort: high
metadata:
  title: "Read the tape"
  category: "Charts"
  markets: "Futures, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Tick & Footprint Tape Reading Interpreter

**Read the tape** Shows who is trapped and where big orders are defending.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a coin or a footprint screenshot. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Read this 5M ES footprint chart and spot trapped buyers or stacked imbalances."
- "Build a footprint imbalance matrix from the last 15 minutes of BTC aggTrades."
- "Check if this swing low printed an unfinished auction or clean zero-print rejection."
- "Analyze delta flip and volume absorption on this breakout bar."

## What you need

- Either a footprint chart screenshot OR raw tick/aggTrades stream (price, qty, isBuyerMaker) grouped into fixed tick increments.
- Imbalance ratio threshold (default 300%, i.e., 3:1 diagonal ratio).
- **Free data:** Binance Public aggTrades, Bybit Public Trades, User Footprint Chart Screenshots

## Steps

1. Bucket trades into discrete price levels (tick size) per bar, separating Volume_at_Bid (aggressive sells) vs Volume_at_Ask (aggressive buys).
2. Compute diagonal imbalances: Buy Imbalance if Ask_Vol(P) >= 3.0 * Bid_Vol(P - 1 tick); Sell Imbalance if Bid_Vol(P) >= 3.0 * Ask_Vol(P + 1 tick) with minimum volume filter.
3. Detect Stacked Imbalances: 3 or more consecutive price ticks with same-side diagonal imbalances—mark the zone as an institutional defense shelf.
4. Audit Candle Extremes for Trapped Traders & Unfinished Auctions: Trapped Buyers = heavy positive ask volume at the high wick followed by negative bar delta & lower close; Unfinished Auction = non-zero volume on BOTH bid and ask at the exact bar high/low (often revisited).
5. Track Intra-Bar POC Migration: rising POCs across consecutive bars confirm initiative buying; high-volume POC trapped inside a long upper wick signals aggressive buyer exhaustion.
6. Output an actionable Tape Verdict with exact defense levels and invalidation ticks.

## What to give back

- | Bar Timestamp | Bar Delta | Max/Min Delta | Bar POC | Stacked Imbalances | Extreme Status (Finished/Unfinished/Trapped) |
- Tape Reading Synthesis: Who is in control, where traders are trapped, and exact entry/stop ticks.

## Rules

- Do not over-interpret single-tick imbalances on thin overnight sessions; apply a minimum lot/USD volume floor per tick.
- Tick aggregation choice matters: explicitly state the tick-grouping size used (e.g., $10 bins on BTC, 1-tick on ES).
- Unfinished auctions are magnets, not guaranteed reversals—always pair with HTF structure.

## Example

```text
Run tick-footprint-tape-reader on the last 1,000 Binance BTCUSDT futures aggTrades grouped into $5 price bins over 5-minute bars. Identify stacked 3:1 imbalances, trapped traders, and unfinished auctions.
```
