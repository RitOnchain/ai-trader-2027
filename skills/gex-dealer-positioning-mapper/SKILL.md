---
name: gex-dealer-positioning-mapper
description: "Computes strike-by-strike dealer Gamma Exposure (GEX), Zero-Gamma Flip level, Call Wall, Put Wall, and Net GEX regime to distinguish low-vol pinning days from high-vol gamma-squeeze trend days. Use when a trader asks: Where will price get pinned?"
license: MIT
effort: xhigh
metadata:
  title: "Where will price get pinned?"
  category: "Options & futures"
  markets: "Options, Stocks, Futures"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Gamma Exposure (GEX) & Dealer Positioning Mapper

**Where will price get pinned?** The gamma walls and flip level for SPY, QQQ or a stock.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Compute today's SPX/SPY GEX profile: Zero-Gamma flip, Call Wall, Put Wall, and net dealer gamma."
- "Are market makers long gamma (mean-reversion/pin) or short gamma (volatility expansion) on QQQ?"
- "Map the top 5 gamma-magnet strikes for this Friday's OPEX on NVDA."
- "Build a GEX-guided intraday support/resistance map from the live options chain."

## What you need

- Underlying symbol (SPY, QQQ, SPX, NVDA, etc.), spot price, and options chain (strike, expiry, type, OI, IV, gamma) from yfinance/CBOE.
- **Free data:** Yahoo Finance Options Chain (yfinance), CBOE Delayed Quotes (Free), Tradier Sandbox API

## Steps

1. Pull active options chains across 0DTE, weekly, and nearest monthly expirations; compute Black-Scholes Gamma per strike if missing from free feed.
2. Apply standard dealer positioning convention (dealers net long calls sold by investors / net short puts bought by investors): Call_GEX(K) = +Gamma * Call_OI * 100 * Spot^2 * 0.01; Put_GEX(K) = -Gamma * Put_OI * 100 * Spot^2 * 0.01 (dollar gamma per 1% move).
3. Sum Net_GEX(K) across all strikes to locate: (1) Total Net GEX (Positive = volatility dampening/mean-reversion; Negative = volatility amplifying/trend expansion), (2) Call Wall (highest positive GEX strike = upside resistance/pin), (3) Put Wall (most negative GEX strike = downside support/acceleration line), and (4) Zero-Gamma / Gamma Flip Price (spot level where aggregate net GEX crosses 0).
4. Weight near-dated expirations (0DTE-7DTE) separately from monthly OPEX to isolate today's immediate dealer hedging flows.
5. Translate dealer regime into exact trading rules: Above Gamma Flip (fade extremes, sell spreads, expect pin near Call Wall/Max Pain); Below Gamma Flip (trade momentum breakouts, widen stops, avoid fading moves).

## What to give back

- | Key GEX Level | Strike / Price | Net Dollar GEX ($M / 1% move) | Dealer Hedging Behavior |
- Top 8 Strike-by-Strike GEX Profile Table & Net Regime Verdict (Positive Pin vs Negative Expansion).
- Intraday Playbook anchored to Gamma Flip, Call Wall, and Put Wall + Python GEX Calculator.

## Rules

- Explicitly note the standard dealer assumption (investors long puts / short calls) can invert during retail call-buying manias (e.g., meme/AI squeezes where dealers are SHORT calls and must chase upside).
- Free options OI updates once daily overnight; intraday 0DTE volume shifts positioning faster than morning OI reflects.
- Never treat a Call Wall as an unbreakable ceiling—a decisive break above a short-dealer Call Wall triggers violent upside gamma acceleration.

## Example

```text
Run gex-dealer-positioning-mapper on SPY using yfinance options chains (nearest 4 expirations). Calculate strike-by-strike dollar GEX, locate Zero-Gamma Flip, Call Wall, Put Wall, and output the intraday regime playbook.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
