---
name: relative-strength-rotation
description: "Ranks assets by Mansfield Relative Strength, RS-line new highs vs benchmark (SPY/BTC), and Relative Rotation Graph (RRG) quadrants (Leading, Weakening, Lagging, Improving). Use when a trader asks: Find the strongest names"
license: MIT
effort: medium
metadata:
  title: "Find the strongest names"
  category: "Charts"
  markets: "Stocks, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Relative Strength & Leader/Laggard Rotation Scanner

**Find the strongest names** Ranks your watchlist from leader to laggard.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a watchlist. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Find which crypto majors are showing strongest relative strength vs BTC right now."
- "Rank the 11 S&P sector ETFs into RRG quadrants against SPY."
- "Which semiconductor stocks are making RS-line highs while SPY pulls back?"
- "Identify leading vs lagging pairs for a long-leader/short-laggard trade."

## What you need

- Watchlist of 5-30 symbols, benchmark ticker (SPY, QQQ, or BTCUSDT), and 90-252 days of daily OHLCV bars.
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API, CoinGecko Free API

## Steps

1. Compute the ratio series RS(t) = Asset_Close(t) / Benchmark_Close(t) for every symbol in the universe.
2. Calculate Mansfield Relative Strength MRS = ((RS / SMA52_RS) - 1) * 100 (or 50-day SMA on daily crypto) and RS Momentum = Rate-of-Change of MRS over 10 periods.
3. Classify each asset into RRG Quadrants: Leading (MRS > 0, Mom > 0), Weakening (MRS > 0, Mom < 0), Lagging (MRS < 0, Mom < 0), Improving (MRS < 0, Mom > 0).
4. Detect RS-Line Blue Sky Breakouts: assets whose RS ratio hit a 52-week/90-day high BEFORE price itself broke out (classic institutional accumulation footprint).
5. Check Down-Day Resilience: measure average asset return on the last 5 benchmark down-days (> -1%); true leaders hold flat or green when the index sells off.
6. Rank the universe from strongest leader to weakest laggard and flag top long/short rotation pairs.

## What to give back

- | Rank | Symbol | MRS | RS Momentum | RRG Quadrant | RS New High? | Down-Day Resilience |
- Rotation Narrative: Capital Inflow Quadrant, Top 3 Leaders to Buy on Pullbacks, Top 3 Laggards to Avoid/Short.

## Rules

- Filter out illiquid micro-caps (< $5M daily volume) whose RS spikes are artifacts of thin orderbooks.
- Beware late-stage Leading assets with extreme RSI (> 80) and decelerating RS Momentum—prefer early Improving-to-Leading transitions.
- Ensure exact timestamp alignment between asset and benchmark bars (especially across crypto vs equity holidays).

## Example

```text
Run relative-strength-rotation across XLK, XLF, XLE, XLV, XLI, XLY, XLP, XLU, XLB, XLRE, and XLC benchmarked against SPY using 1Y yfinance daily bars. Output RRG quadrants and top rotation picks.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
