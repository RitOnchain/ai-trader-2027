---
name: altcoin-beta-btcd-rotation
description: "Tracks BTC Dominance (BTC.D), ETH/BTC, TOTAL3/BTC, and rolling 30-day altcoin beta to time capital rotation cleanly between BTC safety, large-cap L1s, and high-beta altcoin seasons. Use when a trader asks: Is it alt season yet?"
license: MIT
effort: medium
metadata:
  title: "Is it alt season yet?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Altcoin Beta & BTC Dominance Rotation Planner

**Is it alt season yet?** BTC dominance and alt strength, turned into a simple split.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: nothing, or your alts. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Is it BTC season or Altcoin rotation season right now based on BTC.D and ETH/BTC?"
- "Compute rolling 30-day beta and upside/downside capture of SOL, SUI, AVAX, and LINK vs BTC."
- "Build a dynamic portfolio allocation split across BTC, ETH, and alts for the current regime."
- "Which altcoins have high upside beta to BTC rallies but low downside beta on dumps?"

## What you need

- BTC.D / global market cap data (CoinGecko /global), ETH/BTC, and 90-180 days of daily OHLCV for target altcoin basket + BTC.
- **Free data:** CoinGecko Free Global & Market API, Binance Public REST API, Yahoo Finance (yfinance)

## Steps

1. Analyze the 3 Macro Rotation Pillars: (1) BTC Dominance trend vs 50D/200D SMA, (2) ETH/BTC structural trend, and (3) Altcoin Breadth (% of top-50 alts outperforming BTC over trailing 30 and 90 days).
2. Classify the Crypto Capital Rotation Quadrant: Phase 1 (BTC Leadership: BTC up + BTC.D up), Phase 2 (Large-Cap Catch-Up: BTC consolidating + ETH/SOL/BTC rising), Phase 3 (Broad Altseason: BTC.D breaking down + >65% alts beating BTC), Phase 4 (Risk-Off Bleed: BTC down + alts bleeding 2x-3x faster).
3. Compute rolling 30-day Beta, Upside Capture Beta (beta on BTC green days), and Downside Capture Beta (beta on BTC red days) for every watchlist altcoin.
4. Compute Asymmetric Beta Ratio = Upside_Beta / Downside_Beta; prioritize alts with Ratio > 1.25 (institutional accumulation signature).
5. Output a concrete Portfolio Weighting Prescription (BTC % / Majors % / High-Beta Alts % / Stablecoins %) with exact rotation triggers.

## What to give back

- | Asset | 30d Beta vs BTC | Upside Beta | Downside Beta | Asymmetry Ratio | 30d RS vs BTC | Tier |
- Current Crypto Rotation Phase (1-4) & Recommended Portfolio Weighting Split.
- Exact Invalidation Triggers to Rotate Back to BTC/Stables.

## Rules

- Never stay heavily overweight illiquid alts when BTC is breaking below key HTF support—altcoin correlations spike toward 1.0 on crashes with 2x-4x downside beta.
- Do not call 'Altseason' off a single 48-hour ETH/BTC bounce; require multi-week breadth > 50% and BTC.D structural lower high.
- Adjust beta calculations for freshly listed tokens with < 60 days of history.

## Example

```text
Run altcoin-beta-btcd-rotation using Binance 90-day daily bars for BTCUSDT, ETHUSDT, SOLUSDT, SUIUSDT, LINKUSDT, AVAXUSDT, and AAVEUSDT plus CoinGecko global BTC.D. Compute upside/downside beta and output the rotation allocation.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
