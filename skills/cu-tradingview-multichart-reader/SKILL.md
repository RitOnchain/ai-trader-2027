---
name: cu-tradingview-multichart-reader
description: "Uses Opus 5.6 native Computer Use to read live multi-pane TradingView layouts on screen, cycle timeframes (1D -over 4H -over 15M -over 5M), transcribe exact indicator/price states, and compile a synchronized multi-TF confluence sheet. Use when a trader asks: Read my TradingView for me"
license: MIT
effort: high
metadata:
  title: "Read my TradingView for me"
  category: "Hands-free"
  markets: "Stocks, Crypto, Futures, Forex"
  computer-use: "yes"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Live TradingView Multi-Chart Screen Reader

**Read my TradingView for me** Claude flips through your charts and ranks the setups.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: TradingView open on screen. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.
6. Stay read-only on screen: look, scroll and switch tabs. Never click buy, sell, close, cancel or submit, and stop at any login or pop-up.

## When to use

- "Look at my open TradingView window and run a full 1D/4H/15M confluence read on the active chart."
- "Cycle through my top 5 watchlist tickers in TradingView and score each setup A/B/C."
- "Read the current chart on screen, check my custom indicators, and alert me if price is at a POI."
- "Inspect my 4-pane TradingView layout and summarize alignment across all 4 panes."

## What you need

- Open TradingView desktop app or browser tab visible on screen (read-only navigation).
- **Free data:** Local TradingView Desktop / Browser Window (Native Opus 5.6 Computer Use)

## Steps

1. Capture the active TradingView viewport via native Computer Use, verifying exact ticker symbol, exchange, current price, active timeframe(s), and visible indicator legend values in the top-left data strip.
2. If single-pane layout: use TradingView keyboard shortcuts (e.g., type timeframe + Enter: 1D, 240, 15, 5) to capture and inspect HTF -> MTF -> LTF sequentially without altering user drawings or indicator settings.
3. For each timeframe, transcribe exact price vs visible MAs/VWAP, structural trend, key horizontal levels, and sub-pane readings (RSI/CVD/Volume) strictly from rendered pixels.
4. If scanning a watchlist: press Down-Arrow to step cleanly through the first N watchlist symbols (default N=5, max N=15 per run) logging each ticker's alignment score.
5. Compile a synchronized Multi-Timeframe Confluence Table and rank the top 1-2 actionable setups with exact alert prices.

## What to give back

- | Ticker | 1D Bias | 4H Bias | 15M Structure | Indicator State | Nearest Key Level | Setup Grade |
- Top Actionable Setup Breakdown (Exact Prices Read from Screen, Trigger, Invalidation).

## Rules

- STRICTLY READ-ONLY: never click TradingView's Buy/Sell broker execution panel, never delete user drawings, and never modify saved chart layouts.
- Verify the exact ticker and timeframe label on every screenshot before transcribing values to avoid stale-frame mixups.
- Stop immediately if TradingView shows a login prompt, CAPTCHA, or unexpected modal.

## Example

```text
Run cu-tradingview-multichart-reader on my open TradingView window. Step through the first 5 tickers in my right-hand watchlist across 1D, 4H, and 15M timeframes without modifying any drawings, and return a ranked setup confluence table.
```
