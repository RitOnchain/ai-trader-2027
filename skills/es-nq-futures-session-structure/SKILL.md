---
name: es-nq-futures-session-structure
description: "Maps overnight Globex inventory, RTH Opening Type, Initial Balance (IB: first 60 min) range extensions, Poor Highs/Lows, and tick/breadth internals for ES and NQ index futures. Use when a trader asks: Plan my ES and NQ session"
license: MIT
effort: high
metadata:
  title: "Plan my ES and NQ session"
  category: "Options & futures"
  markets: "Futures"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# ES / NQ Futures Session Structure (Globex / RTH / IB)

**Plan my ES and NQ session** Overnight levels, opening type and range targets.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: what you need most. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build today's ES and NQ futures pre-market session plan from Globex inventory and prior RTH."
- "Compute the 60-minute Initial Balance (IBH/IBL) and 1.5x/2.0x range extension targets on NQ."
- "Is Globex inventory net long or net short relative to prior RTH settle?"
- "Classify today's RTH day type (Normal, Trend, Neutral, Double Distribution) on ES."

## What you need

- ES=F / NQ=F intraday 5M/15M OHLCV bars covering prior RTH + overnight Globex + current RTH.
- **Free data:** Yahoo Finance Futures (ES=F, NQ=F via yfinance), FRED (Yields/VIX)

## Steps

1. Extract Key Reference Levels: Prior RTH High/Low/Close/Settle, Prior RTH VAH/VAL/POC, Overnight Globex High (ONH), Overnight Low (ONL), and Overnight Midpoint.
2. Diagnose Overnight Inventory: if > 70% of Globex bars traded above prior RTH settle, label Net Long Overnight Inventory (high odds of early RTH counter-rotation/inventory correction toward settle before trend resumes); opposite for Net Short.
3. Check Open Location vs Prior Value: Open Outside Range (Gap/Initiative), Open Inside Range Outside Value, or Open Inside Value (Balanced/Rotational).
4. Compute Initial Balance (09:30-10:30 ET): IBH, IBL, IB Width = IBH - IBL, compared to 20-day average IB Width. Narrow IB (< 0.7x avg) signals high probability of a 1.5x-2.0x Range Extension.
5. Classify developing Day Type: Normal Variation, Trend Day (one-timeframing on 30M bars), Double Distribution, or Neutral Day.
6. Map exact RTH execution triggers: Overnight High/Low sweeps, Halfback (50% session retracement), and IB extension targets.

## What to give back

- | Session Reference | ES Price | NQ Price | Auction Significance |
- Overnight Inventory Diagnosis & Opening Type Classification.
- IB Extension Ladder (IBH/IBL, 1.5x, 2.0x) & Two-Sided RTH Execution Plan.

## Rules

- Always note contract roll dates (March/June/Sept/Dec third Friday) when continuous tickers (ES=F) shift basis.
- Respect CME/US equity market halts and 16:00-17:00 ET maintenance breaks.
- Never short a confirmed one-timeframing Trend Day simply because price looks 'extended' vs prior RTH high.

## Example

```text
Run es-nq-futures-session-structure on ES=F and NQ=F using yfinance 5M bars from the last 48 hours. Extract prior RTH levels, Globex ONH/ONL, overnight inventory bias, and 1.5x/2.0x IB extension targets.
```
