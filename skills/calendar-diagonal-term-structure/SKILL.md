---
name: calendar-diagonal-term-structure
description: "Scans forward volatility term structures for calendar and diagonal (PMCC/PMCP) opportunities—exploiting front-vs-back IV kinks, faster near-term theta decay, and positive vega expansion. Use when a trader asks: Covered calls on a budget"
license: MIT
effort: high
metadata:
  title: "Covered calls on a budget"
  category: "Options & futures"
  markets: "Options, Stocks, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Calendar, Diagonal & Volatility Term-Structure Trader

**Covered calls on a budget** Builds a poor man's covered call and checks a big rally can't hurt you.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a stock. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build a Poor Man's Covered Call (PMCC) diagonal on NVDA with zero upside cap loss."
- "Find calendar spread setups where front-month IV is elevated relative to back-month IV."
- "Model vega and theta exposure for a 14DTE/45DTE ATM calendar spread on SPY."
- "Audit whether my diagonal spread has hidden debit-exceeds-width upside risk."

## What you need

- Underlying ticker, bias (Neutral Calendar vs Directional Diagonal/PMCC), front DTE, back DTE, and options chains.
- **Free data:** Yahoo Finance Options Chain (yfinance), Deribit Public API

## Steps

1. Map ATM Implied Volatility across expirations (14D, 30D, 60D, 90D, 180D) to compute Term Structure Spread = IV_Front - IV_Back and Forward Implied Volatility between expiries.
2. For Neutral Calendars: target positive IV_Front - IV_Back (or flat low-IV regimes where vega expansion helps) selling 14-30 DTE ATM and buying 45-75 DTE same strike. Compute net Theta/Vega ratio and breakeven range at front expiry.
3. For Directional Diagonals (PMCC/PMCP): buy 75-85 delta LEAPS/back-month (90-180 DTE) and sell 25-35 delta front-month (21-45 DTE). Enforce the Golden PMCC Rule: Net_Debit < (Short_Strike - Long_Strike), where Net_Debit = Long_Premium_Paid - Short_Credit. The credit is already inside Net_Debit, so never add it again. Then a sudden rally STILL ends in a net profit.
4. Stress-test the spread across +/- 5 vol-point IV shifts (since calendars are net Long Vega—a sharp IV crush hurts calendars!).
5. Set profit target at 25%-35% return on debit and exit/roll prior to front-month expiration week.

## What to give back

- | Expiry | DTE | ATM IV | Term Spread vs Back | Role |
- Recommended Calendar/Diagonal Ticket (Long Leg, Short Leg, Net Debit, Net Delta/Theta/Vega, PMCC Upside-Safety Check).
- PnL Matrix across Spot (-10% to +10%) x IV Shift (-5 to +5 pts).

## Rules

- Never open a PMCC where Net Debit exceeds the width between strikes—an upside gap will cause a painful loss on a 'bullish' trade.
- Never buy a long-vega calendar right before an earnings crush unless the short front leg captures the earnings event and the long back leg is far enough out to minimize vega drop.
- Always close or roll the short leg before expiration to avoid naked short assignment.

## Example

```text
Run calendar-diagonal-term-structure on MSFT using yfinance options chains to design a compliant Poor Man's Covered Call (120-180 DTE long / 30-45 DTE short). Verify the Golden PMCC upside-safety rule and output the spot x IV PnL matrix.
```
