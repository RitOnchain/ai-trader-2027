---
name: chart-screenshot-forensic-reader
description: "Performs structured visual forensics on raw chart screenshots—extracting exact price levels, trendlines, candle psychology, indicator states, and invalidation zones without hallucinating numbers. Use when a trader asks: Read my chart screenshot"
license: MIT
effort: high
metadata:
  title: "Read my chart screenshot"
  category: "Charts"
  markets: "Stocks, Crypto, Futures, Forex, Options"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Candlestick & Chart Screenshot Forensic Reader

**Read my chart screenshot** Drop in an image, get the levels, both sides of the trade and a grade.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a chart screenshot. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Read this TradingView screenshot and give me a full trade plan."
- "Audit my chart markup—am I missing a key resistance or divergence?"
- "Extract the exact support, resistance, and candle signal from this image."
- "Grade this chart setup A/B/C and tell me where I'm wrong."

## What you need

- 1 to 3 chart screenshots (PNG/JPG/WebP) with visible price axis and timeframe label.
- Optional: user's directional thesis or current position entry price.
- **Free data:** User-Provided Chart Screenshots, TradingView Exports

## Steps

1. Read and transcribe chart metadata strictly from the image: Ticker, Exchange, Timeframe, Current Price, visible Moving Averages/Indicators, and Y-axis scale increments.
2. Mark unreadable or cropped elements explicitly as [UNREADABLE]—never extrapolate hidden candles or guess obscured price ticks.
3. Analyze the last 5-10 candles for price-action intent: Pin Bars/Rejection Wicks, Engulfing Bars, Inside Bar Compression (NR4/NR7), Exhaustion Climax, or Failed Breakouts.
4. Identify visible structural levels: Horizontal S/R flips, trendline touches (require >= 3 touches for validity), visible chart patterns (flags, wedges, H&S, double tops), and volume histogram anomalies.
5. Cross-check any visible sub-panes (RSI, MACD, Volume, CVD) against price for hidden or regular divergence.
6. Synthesize a balanced Bull Case, Bear Case, and Setup Grade (A+/A/B/C/NO-TRADE) with concrete if-then triggers.

## What to give back

- Chart Metadata Block (Ticker, TF, Spot Price, Visible Indicators, Readability Warnings).
- | Level Type | Exact Price (from Y-axis) | Visual Evidence | Role |
- Candle Psychology Verdict, Bull vs Bear Scenarios, Setup Grade, and Specific Trigger/Invalidation Levels.

## Rules

- Never fabricate price levels if the Y-axis is cropped or blurred; demand a cleaner screenshot or numeric quote.
- Explicitly state that visual chart analysis lacks live orderbook/spread context and cannot verify exact fill liquidity.
- Avoid confirmation bias: if the user asks 'is this a long?', present the strongest counter-thesis first.

## Example

```text
Run chart-screenshot-forensic-reader on the attached chart image. Transcribe the visible levels from the Y-axis, analyze the last 5 candles and volume sub-pane, and grade the setup with exact bull/bear triggers.
```
