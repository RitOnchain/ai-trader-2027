---
name: liquidity-sweep-detector
description: "Detects engineered stop runs above equal highs (EQH), below equal lows (EQL), and prior session extremes (PDH/PDL/PWH/PWL) to capture reversal entries. Use when a trader asks: Was that a stop hunt?"
license: MIT
effort: high
metadata:
  title: "Was that a stop hunt?"
  category: "Charts"
  markets: "Crypto, Futures, Forex, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Liquidity Sweep & Stop-Hunt Detector

**Was that a stop hunt?** Tells a fake break that grabs your stop from a real one.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Did BTC just sweep the Asian session lows or break down for real?"
- "Identify equal highs and resting buy-side liquidity pools on ES 15M."
- "Scan this 5M chart for a classic Turtle Soup / stop-hunt reversal."
- "Check if AAPL swept prior day high (PDH) with absorption volume."

## What you need

- Symbol, execution timeframe (1M-1H), and key session reference levels (PDH, PDL, Asia/London H/L, PWH, PWL).
- OHLCV + volume bars from exchange API or yfinance.
- **Free data:** Binance Public REST API, Hyperliquid Info API, Yahoo Finance (yfinance)

## Steps

1. Map resting liquidity pools: Equal Highs/Lows within 0.15% tolerance (min 2 touches), Prior Day High/Low (PDH/PDL), Prior Week High/Low, and Session High/Low.
2. Detect sweep events where Candle High > Pool_Level (buy-side sweep) or Candle Low < Pool_Level (sell-side sweep) while the candle body closes strictly back inside the prior range.
3. Calculate the Wick-to-Body Ratio (WBR = Sweep_Wick / max(Body, 0.0001)) and Relative Volume (RVOL = Bar_Vol / SMA20_Vol). Valid institutional sweeps require WBR >= 1.5 and RVOL >= 1.4.
4. Confirm reversal intent via Market Structure Shift (MSS) on the next 1-3 bars: an opposing displacement candle closing beyond the internal swing that preceded the sweep.
5. Compute trap depth (distance beyond liquidity pool in ATR multiples) to distinguish shallow retail stop-hunts (0.1-0.6 ATR) from genuine trend breakouts (> 1.2 ATR body close).
6. Define reversal entry on the first pullback into the MSS FVG/midpoint with stop strictly beyond the sweep wick extreme.

## What to give back

- | Pool Type (EQH/EQL/PDH/PDL) | Pool Price | Sweep Extreme | Close Inside? | WBR | RVOL | MSS Confirmed? |
- Reversal Playbook: Direction, Entry Zone, Hard Stop (Sweep Extreme + tick buffer), Opposing Liquidity Target, Est. R:R.

## Rules

- Never fade a sweep during tier-1 macro releases (CPI, NFP, FOMC) within the first 15 minutes; genuine repricing mimics sweeps on LTF.
- If price closes its body outside the liquidity pool and holds for 2 consecutive bars, reclassify as Breakout Continuation and abort fade.
- Require minimum 2.0R to the nearest opposing liquidity pool before recommending a reversal.

## Example

```text
Run liquidity-sweep-detector on BTCUSDT 15M using the last 96 Binance candles. Check PDH, PDL, and equal highs/lows within 0.15%, calculate WBR and RVOL on any pierce, and verify whether MSS confirmed.
```
