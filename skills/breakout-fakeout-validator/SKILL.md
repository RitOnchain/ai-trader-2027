---
name: breakout-fakeout-validator
description: "Scores live range breakouts across volume thrust, candle close location, volatility compression pre-breakout, and retest acceptance to filter high-odds breakouts from bull/bear traps. Use when a trader asks: Is this breakout real?"
license: MIT
effort: high
metadata:
  title: "Is this breakout real?"
  category: "Charts"
  markets: "Stocks, Crypto, Futures, Forex"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Breakout vs Fakeout Institutional Validator

**Is this breakout real?** Scores it from 0 to 100 before you chase it.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker and the level. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Is this breakout above $140 on NVDA real or a bull trap?"
- "Score this BTC range breakout on volume, close strength, and squeeze compression."
- "Audit whether SOL's breakdown below support is a fakeout or continuation."
- "Give me a 0-100 breakout conviction score and retest plan for SPY."

## What you need

- Symbol, timeframe, resistance/support level being broken, and last 60-120 OHLCV bars.
- **Free data:** Yahoo Finance (yfinance), Binance Public REST API

## Steps

1. Verify pre-breakout compression: check Bollinger Band Width percentile (last 100 bars) and ATR(14)/ATR(50) ratio. True energy builds when BBW < 25th percentile or NR7 compression occurred.
2. Score Breakout Bar Quality: Close Location Value CLV = (Close - Low) / (High - Low). Valid bullish breakouts require CLV >= 0.75 (bearish <= 0.25) and body >= 1.2x ATR(14).
3. Score Volume Thrust: RVOL = Breakout_Bar_Vol / SMA20_Vol. Require RVOL >= 1.8 for institutional sponsorship (flag RVOL < 1.2 as high fakeout risk).
4. Check Immediate Overhead/Underfoot Obstacles: measure distance to next HTF supply/demand or round-number liquidity. Reject breakouts with < 1.5R room before major HTF obstruction.
5. Check Retest Acceptance (if > 1 bar post-breakout): healthy retests pull back on < 0.6x breakout volume and hold the broken level on closing basis.
6. Compute composite Breakout Conviction Score (0-100) and assign verdict: High-Conviction Breakout (>=75), Wait for Retest (50-74), or Likely Fakeout / Fade Candidate (<50).

## What to give back

- | Validation Factor | Measured Metric | Threshold | Pass/Fail | Points |
- Composite Breakout Conviction Score (0-100) & Verdict.
- Two-Path Plan: Continuation Retest Entry vs Failed-Breakout Trap Reversal Trigger.

## Rules

- Never score a breakout before the breakout timeframe candle actually closes; intrabar wicks trigger the majority of retail fakeouts.
- Penalize breakouts occurring after 4+ consecutive extended trend bars (exhaustion breakouts fail at high rates).
- Check broader market beta (SPY/QQQ for stocks, BTC for alts); idiosyncratic breakouts fighting a -2% index selloff carry elevated failure risk.

## Example

```text
Run breakout-fakeout-validator on PLTR daily bars (yfinance) testing the breakout above its 60-day range high. Compute BBW percentile, CLV, RVOL, HTF room, and the 0-100 conviction score.
```
