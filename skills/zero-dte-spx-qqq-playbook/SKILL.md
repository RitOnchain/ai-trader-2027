---
name: zero-dte-spx-qqq-playbook
description: "Builds a structured 0DTE SPX/SPY/QQQ execution playbook combining VIX1D expected move, GEX walls, 15M Opening Range, and strict time-of-day theta/gamma windows with defined-risk spreads. Use when a trader asks: Plan my 0DTE day"
license: MIT
effort: high
metadata:
  title: "Plan my 0DTE day"
  category: "Options & futures"
  markets: "Options, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# 0DTE SPX / QQQ Intraday Playbook

**Plan my 0DTE day** Today's expected move, the time windows and a max-loss rule.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: SPX, SPY or QQQ. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build today's 0DTE SPX/SPY playbook using VIX1D expected move and key gamma levels."
- "Should I trade a 0DTE iron fly, credit spread, or directional debit spread today?"
- "Calculate the 1-sigma intraday expected range on SPX from the ATM 0DTE straddle."
- "Give me strict time-of-day windows and max-loss stop rules for 0DTE."

## What you need

- SPY/SPX/QQQ spot price, ATM 0DTE straddle price (or VIX1D), overnight High/Low, prior close, and scheduled macro events (10:00 AM / 2:00 PM ET).
- **Free data:** Yahoo Finance (yfinance), CBOE Delayed Quotes, Yahoo Finance (^VIX, ^VIX1D)

## Steps

1. Compute Today's 1-Sigma Expected Move (EM): EM = 0.85 * ATM_0DTE_Straddle_Price (or Spot * (VIX1D / 100) / sqrt(252)). Plot +/-0.5 EM, +/-1.0 EM, and +/-1.5 EM bands.
2. Check Scheduled Macro Landmines: if CPI, PPI, NFP, or FOMC occurs today, ban morning short-gamma/iron-condor entries until 15 minutes post-release.
3. Overlay GEX Regime (the gex-dealer-positioning-mapper skill) + First 15-Minute Opening Range: Positive GEX + tight OR (< 0.4 EM) favors defined-risk Iron Fly / 10-15 delta Credit Spreads outside +/-1.0 EM; Negative GEX + trend OR breakout favors directional ATM/slightly-OTM Debit Spreads.
4. Enforce Time-of-Day Regime Windows (US Eastern): 09:30-09:45 (Observe only, wide spreads), 09:45-11:30 (Primary directional trend / ORB window), 11:30-14:00 (Midday theta decay / mean-reversion window), 14:00-15:45 (Power-hour gamma acceleration—close short-gamma risk before 15:30 ET to avoid pin/assignment risk).
5. Set Hard Mechanical Exits: Credit spreads take profit at 50% max credit, hard stop at 2x credit received; Debit spreads scale out 50% at +50% and trail stop at breakeven.

## What to give back

- | Intraday Level | Price | EM Multiple | Playbook Role |
- Time-of-Day Execution Schedule (09:30 to 16:00 ET) & Structure Selection.
- Defined-Risk Order Blueprint (Exact Strikes, Max Risk $, Profit Target, Hard Stop).

## Rules

- NEVER trade naked/undefined-risk short 0DTE options; always cap tail risk with defined-risk wings (spreads/condors/butterflies).
- Always close SPY/QQQ 0DTE spreads before 15:45 ET to eliminate after-hours pin and exercise/assignment risk (or use cash-settled SPX/XSP).
- Cap total daily 0DTE risk at <= 1.0% of account equity; gamma accelerates exponentially in the final 2 hours.

## Example

```text
Run zero-dte-spx-qqq-playbook for SPY today using yfinance 0DTE options chain and VIX1D. Compute the ATM straddle expected move, map +/-0.5/1.0 EM levels, select credit vs debit regime, and output the defined-risk intraday plan.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
