---
name: vertical-spread-condor-optimizer
description: "Optimizes strike selection, wing width, DTE (30-45 DTE sweet spot), probability of profit (POP), Expected Value (EV), and Return on Risk (ROR) across vertical spreads and iron condors. Use when a trader asks: Pick the best spread"
license: MIT
effort: high
metadata:
  title: "Pick the best spread"
  category: "Options & futures"
  markets: "Options, Stocks, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Vertical Spread & Iron Condor Risk Optimizer

**Pick the best spread** Ranks strikes by payoff, odds and liquidity.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a ticker and your view. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Find the highest Expected Value bull put spread on SPY between 30 and 45 DTE."
- "Optimize strike widths and deltas for a neutral iron condor on QQQ."
- "Compare a 5-wide vs 10-wide credit spread on AAPL by ROR, POP, and liquidity."
- "Give me exact entry credit, 50% profit take, and defensive roll/stop rules."

## What you need

- Underlying ticker, directional bias (Bullish, Bearish, Neutral), target DTE window (default 30-45 DTE), and max risk per spread ($).
- **Free data:** Yahoo Finance Options Chain (yfinance), Deribit Public API

## Steps

1. Pull live options chain for the target DTE window and filter out strikes with Open Interest < 200 or Bid-Ask spread > 8% of mid-price.
2. Evaluate candidate structures: Credit Spreads (short 15-30 delta, long 5-15 delta), Debit Spreads (long 55-65 delta ITM, short 25-35 delta OTM), or Iron Condors (short 15-20 delta call & put wings).
3. Compute exact metrics for each candidate: Net Credit/Debit, Max Profit, Max Loss, Return on Risk (ROR = Max_Profit / Max_Loss), Breakeven(s), Black-Scholes Probability of Profit (POP), and Expected Value EV = (POP * Avg_Win) - ((1 - POP) * Avg_Loss).
4. Verify Credit-to-Width Ratio for credit spreads: target >= 28%-35% of wing width at 30 delta (avoid selling $0.40 on a $5-wide spread with poor tail R:R).
5. Define Mechanical Management Rules: close credit spreads at 50% max profit or 21 DTE (before gamma risk accelerates); stop/adjust if short strike is breached or loss hits 2x credit.
6. Rank the top 3 optimal strike combinations.

## What to give back

- | Rank | Structure & Strikes | DTE | Net Price | Max Risk | ROR % | POP % | Est. EV | Liquidity |
- Top Pick Trade Ticket & Mechanical Management Plan (Profit Target, 21-DTE Exit, Stop/Roll Trigger).

## Rules

- Never optimize solely for high POP (e.g., 95% POP selling 5-delta pennies in front of a steamroller); always inspect ROR and negative skew tail risk.
- Reject multi-leg spreads where bid-ask slippage across 4 legs consumes > 15% of net credit.
- Check ex-dividend dates before shorting ITM/near-ATM call spreads on dividend-paying equities (early assignment risk).

## Example

```text
Run vertical-spread-condor-optimizer on QQQ using yfinance 30-45 DTE options chains for a neutral Iron Condor with $500 max risk per contract. Rank the top 3 delta/width combinations by EV, ROR, and POP.
```
