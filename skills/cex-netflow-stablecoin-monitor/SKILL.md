---
name: cex-netflow-stablecoin-monitor
description: "Tracks aggregate stablecoin supply growth (USDT/USDC/USDe), CEX reserve inflows/outflows, and spot ETF daily netflows to gauge structural dry powder vs sell-side supply overhangs. Use when a trader asks: Is new money coming in?"
license: MIT
effort: medium
metadata:
  title: "Is new money coming in?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# CEX Exchange Netflow & Stablecoin Inflow Monitor

**Is new money coming in?** Stablecoin supply and exchange flows in one simple score.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: what you need most. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Is fresh stablecoin liquidity entering crypto right now or stalling?"
- "Check 7-day and 30-day USDT + USDC supply velocity via DefiLlama."
- "Analyze CEX BTC/ETH reserve trends and spot ETF netflow momentum."
- "Give me a structural crypto liquidity score for the next 2-4 weeks."

## What you need

- Target window (7d, 30d, 90d) and focus assets (BTC, ETH, SOL, aggregate stablecoins).
- **Free data:** DefiLlama Stablecoins & CEX Transparency Free API, CoinMetrics Community API, Blockchain.com Free API

## Steps

1. Pull total stablecoin circulating supply and 7d/30d net mints/burns from DefiLlama free /stablecoins API broken down by USDT, USDC, DAI/USDS, and USDe.
2. Compute Stablecoin Supply Ratio (SSR = BTC_MarketCap / Total_Stablecoin_Mcap) and 30-day Stablecoin Velocity (30d net inflow in $B).
3. Pull CEX Proof-of-Reserves / CEX netflow snapshots (DefiLlama CEX endpoints & CoinMetrics community metrics) to detect multi-day reserve drains (self-custody accumulation) vs inflows (distribution risk).
4. Incorporate Spot BTC/ETH ETF 5-day rolling netflow momentum (if provided or fetched from public trackers) to measure TradFi marginal bid.
5. Score Liquidity Impulse from -5 (severe stablecoin contraction + ETF outflows) to +5 (accelerating stablecoin mints + CEX reserve drains + ETF inflows).
6. Translate the liquidity regime into swing-trading posture (Aggressive Dip-Buying, Selective Rotation, or Defensive Cash).

## What to give back

- | Liquidity Metric | Current Value | 7d Delta | 30d Delta | Signal |
- Liquidity Impulse Score (-5 to +5) & Structural Regime Verdict.
- Swing Positioning Implications for BTC, ETH, and High-Beta Alts.

## Rules

- Do not confuse internal exchange wallet reorganizations with real market inflows; focus on 7-day smoothed trends rather than single-block spikes.
- Note that freshly minted USDT sitting in Tether Treasury is authorized-but-not-issued until transferred to exchanges/market makers.
- Liquidity is a medium-term tailwind/headwind (weeks), not an intraday timing trigger.

## Example

```text
Run cex-netflow-stablecoin-monitor pulling DefiLlama free stablecoin supply data (USDT, USDC, USDe) and 30-day net mint velocity. Compute the SSR trend and output the -5 to +5 Crypto Liquidity Impulse score.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
