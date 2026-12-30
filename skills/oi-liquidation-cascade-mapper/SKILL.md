---
name: oi-liquidation-cascade-mapper
description: "Diagnoses Open Interest vs Price 4-quadrant positioning (new longs, new shorts, short-covering, long-liquidation), estimates leverage-tier liquidation clusters, and predicts flush-and-reclaim squeezes. Use when a trader asks: Where will traders get wiped out?"
license: MIT
effort: high
metadata:
  title: "Where will traders get wiped out?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Open Interest & Liquidation Cascade Mapper

**Where will traders get wiped out?** Maps the liquidation zones above and below price.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a coin. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Price is rising and OI is surging on BTC—is this healthy or an overcrowded long trap?"
- "Map the estimated 10x, 25x, and 50x liquidation magnet zones above and below ETH."
- "Check if today's dump cleared out excess OI (leverage flush) for a clean bounce."
- "Run a 4-quadrant OI + Funding + Price positioning audit on SOL perps."

## What you need

- Symbol(s), 4H/1D OHLCV, Open Interest history (USD and coin-denominated), Funding Rate, and Long/Short Account Ratio.
- **Free data:** Binance Futures Public API (/fapi/v1/openInterest, /futures/data/openInterestHist), Bybit V5 Open Interest, Hyperliquid Meta/AssetCtxs

## Steps

1. Evaluate coin-denominated OI (not just USD OI, which inflates mechanically when price rises) alongside price change over 4H, 24H, and 7D windows.
2. Classify the 4-Quadrant Positioning Matrix: (1) Price Up + Coin-OI Up + High Funding = Aggressive New Longs (squeeze risk if stalled), (2) Price Up + Coin-OI Down = Short Covering Rally, (3) Price Down + Coin-OI Up + Negative Funding = Aggressive New Shorts (short-squeeze fuel), (4) Price Down + Coin-OI Down = Long Liquidation Flush.
3. Compute OI-to-Market-Cap Ratio and 24h OI Z-Score (> +2.0σ flags dangerously crowded leverage).
4. Estimate Major Liquidation Magnet Bands from recent high-volume consolidation POCs: Long liquidations cluster at -2% (50x), -4% (25x), -9.5% (10x) below entry clusters; Short liquidations cluster at +2%, +4%, +9.5% above.
5. Detect a Clean Flush-and-Reclaim Signal: sudden >= 8% coin-OI drop inside 1-4 hours + funding reset toward 0% + candle reclaim of swept support.
6. Output directional squeeze probabilities and exact sweep-target levels.

## What to give back

- | Asset | 24h Price % | 24h Coin-OI % | Funding (Ann.) | OI Z-Score | Positioning Quadrant |
- Estimated Liquidation Cluster Map (Above Spot vs Below Spot at 50x/25x/10x).
- Squeeze Playbook: Flush-Reclaim Long Trigger vs Overcrowded Long Unwind Short Trigger.

## Rules

- Always measure Open Interest in COIN units (BTC/ETH/SOL) alongside USD; USD-denominated OI rises automatically with price even when zero new contracts open.
- Never treat estimated liquidation heatmaps as exact exchange internal orderbooks—they are probabilistic clusters.
- Rising price + rising OI is NOT automatically bullish when funding is extreme (> +40% APR) and spot CVD is flat.

## Example

```text
Run oi-liquidation-cascade-mapper on BTCUSDT, ETHUSDT, and SOLUSDT using Binance Futures public OI history, funding rates, and 4H klines. Classify the 4-quadrant state and map 10x/25x/50x liquidation magnets.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
