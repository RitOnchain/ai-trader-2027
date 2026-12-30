---
name: memecoin-narrative-momentum-screener
description: "Filters early-to-mid-stage memecoin momentum using buy/sell tx ratio, unique maker velocity, volume-to-FDV acceleration, and holder retention while rejecting wash-traded traps. Use when a trader asks: Is this memecoin hype real?"
license: MIT
effort: medium
metadata:
  title: "Is this memecoin hype real?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Memecoin Narrative & Momentum Screener

**Is this memecoin hype real?** Filters out bot volume and scores the true momentum.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a chain or a token. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Screen trending Solana and Base memecoins on DexScreener for genuine organic momentum."
- "Rank the top 5 narrative leaders right now by Volume/FDV and unique buyer velocity."
- "Check if this memecoin breakout has organic buyer breadth or bot wash volume."
- "Find mid-cap ($5M-$100M FDV) memes pulling back to 50% retracement on shrinking sell volume."

## What you need

- Target chain(s) (Solana, Base, Ethereum), FDV filter band (e.g., $2M-$150M), and DexScreener boost/trending pairs.
- **Free data:** DexScreener Public API, CoinGecko Free API, Pump/Raydium Public Data

## Steps

1. Pull live pair metrics from DexScreener API: FDV, Liquidity USD, 5M/1H/6H/24H Volume, Price Change, and Buys vs Sells transaction counts.
2. Apply Hard Anti-Wash Filters: Liquidity >= $150K, Liquidity/FDV >= 4%, 24H Vol/FDV >= 0.35, Buy-to-Sell tx ratio >= 1.15 on active impulse, and exclude pairs where average tx size is suspiciously uniform (volume bot signature).
3. Score Narrative Momentum (0-100): +25 Volume acceleration (1H vol annualized > 2x 24H avg), +25 Pullback survival (survived first -50% shakeout and reclaimed prior high), +20 Cross-venue expansion (CEX perp/spot listing potential), +15 Unique buyer breadth, +15 Safety pass (cross-check with the dex-token-rug-forensic-auditor skill).
4. Identify the Category Beta Leader vs Laggard Sympathy Plays within each active narrative.
5. Enforce strict asymmetric exit rules: scale out initial principal at 2x, trail remainder with 4H structural low.

## What to give back

- | Token | Chain | FDV | Liquidity | 24h Vol/FDV | 1H Buy/Sell | Momentum Score | Stage |
- Top 3 Actionable Setups with Entry Pullback Zone, Hard Invalidation, and 2x Principal-Extraction Plan.

## Rules

- Mandatory pre-trade pairing with the dex-token-rug-forensic-auditor skill before allocating any capital.
- Cap single-memecoin exposure strictly at 0.5%-1.5% of total portfolio; treat downside as -100% tail risk.
- Never chase green 1H candles > +150% off base without waiting for a 30-50% retrace and volume stabilization.

## Example

```text
Run memecoin-narrative-momentum-screener on trending Solana pairs ($5M-$100M FDV, >$250K liquidity) via DexScreener API. Filter out wash-volume profiles, score organic momentum 0-100, and rank the top 5 leaders.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
