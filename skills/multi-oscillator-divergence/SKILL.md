---
name: multi-oscillator-divergence
description: "Programmatically detects regular and hidden bullish/bearish divergences across RSI(14), MACD(12,26,9) histogram, and On-Balance Volume (OBV) with swing-alignment validation. Use when a trader asks: Spot a tired trend"
license: MIT
effort: medium
metadata:
  title: "Spot a tired trend"
  category: "Charts"
  markets: "Crypto, Stocks, Futures, Forex"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Multi-Oscillator Divergence Scanner (RSI / MACD / OBV)

**Spot a tired trend** Checks RSI, MACD and OBV for the divergences that count.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: one or more tickers. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan BTC 4H and 1D for triple divergence across RSI, MACD, and OBV."
- "Check if AAPL has a hidden bullish divergence supporting trend continuation."
- "Audit my watchlist for confirmed bearish RSI/OBV divergences at resistance."
- "Is this RSI divergence on ETH valid or already broken?"

## What you need

- 1 to 10 symbols, timeframe(s), and last 120-200 OHLCV bars from yfinance or Binance.
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API

## Steps

1. Compute RSI(14), MACD(12,26,9) line & histogram, and OBV over the bar series.
2. Extract confirmed price swing highs/lows (N=3 fractal) within the last 5-50 bars and pair each price pivot with the exact indicator reading within +/- 2 bars.
3. Detect Regular Divergences (reversal): Bearish = Price HH + Indicator LH; Bullish = Price LL + Indicator HL. Detect Hidden Divergences (continuation): Bullish = Price HL + Indicator LL; Bearish = Price LH + Indicator HH.
4. Validate strict anti-noise rules: (a) no intermediate candle broke the divergence trendline between pivot 1 and pivot 2, (b) for regular RSI divergence, Pivot 1 must be in extreme territory (>68 or <32), and (c) lookback separation is 5-40 bars.
5. Score Confluence: Single indicator (+1), Dual (+2), Triple RSI+MACD+OBV (+3), plus +1 if occurring at a major HTF S/R level.
6. Require a price-action confirmation trigger (e.g., break of immediate micro-structure or close across 9 EMA) before entry.

## What to give back

- | Symbol | TF | Type (Reg/Hidden, Bull/Bear) | Pivot 1 -> Pivot 2 | RSI | MACD Hist | OBV | Confluence Score |
- Top Ranked Divergence Setups with confirmation trigger and divergence invalidation level.

## Rules

- Never short a parabolic uptrend solely because of a single regular RSI divergence; oscillators can print 3-4 consecutive divergences in strong trends.
- Require OBV confirmation or HTF structural resistance before acting on LTF oscillator divergences.
- Mark a divergence INVALID immediately if the indicator prints a new extreme beyond Pivot 1.

## Example

```text
Run multi-oscillator-divergence on BTCUSDT, ETHUSDT, SOLUSDT, and AVAXUSDT using Binance 4H candles (last 150 bars). Flag any valid regular or hidden divergences across RSI, MACD, and OBV.
```
