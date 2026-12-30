---
name: short-interest-squeeze-analyzer
description: "Screens high-short-interest equities by Short % of Float, Days-to-Cover (DTC), options gamma/call-skew fuel, technical trigger, and mandatory S-3/ATM dilution-overhang risk checks. Use when a trader asks: Is this a real short squeeze?"
license: MIT
effort: high
metadata:
  title: "Is this a real short squeeze?"
  category: "Stocks & macro"
  markets: "Stocks, Options"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Short-Interest & Squeeze Setup Analyzer

**Is this a real short squeeze?** Scores the setup and checks if the company can sell shares into it.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a stock. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Analyze whether this heavily shorted stock is a genuine short-squeeze setup or a dying value trap."
- "Check Short % of Float, Days-to-Cover, and whether management has an active S-3 ATM offering ready to dilute any spike."
- "Score this watchlist of high-short-interest stocks from 0-100 on squeeze mechanics."
- "Find the exact technical breakout level where short sellers hit maximum pain."

## What you need

- Ticker(s), short interest & float stats (yfinance/FINRA), daily OHLCV, options call OI, and recent SEC EDGAR S-3/424B5 filings.
- **Free data:** FINRA Bi-Monthly Short Interest (Free), Yahoo Finance Key Stats (yfinance), SEC EDGAR S-3 / ATM Shelf Filings

## Steps

1. Extract Structural Squeeze Fuel: Short % of Float (threshold >= 15%, explosive >= 25%), Days-to-Cover = Short_Shares / 30d_Avg_Daily_Volume (threshold >= 5.0 days), and Float Size (< 50M shares amplifies convexity).
2. Audit the #1 Squeeze Killer — Dilution & Cash-Runway Check: inspect SEC EDGAR for active S-3 shelf registrations, At-The-Market (ATM) equity programs, or convertible bonds with near-spot conversion prices. Companies with < 9 months cash runway routinely dump new shares directly into a +40% squeeze, killing it instantly.
3. Check Technical & Catalyst Trigger: never buy a high-short stock in a freefall downtrend; require base formation + reclaim of 20D/50D SMA on >= 2.0x RVOL (or an unexpected earnings/contract catalyst forcing shorts offside).
4. Check Options Gamma Fuel: inspect near-term OTM call Open Interest vs daily volume (high OTM call clustering creates dealer gamma-squeeze feedback).
5. Compute Squeeze Quality Score (0-100) and define strict risk rules (hard stop below base low, aggressive scale-out into +30%/+60% parabolic climaxes).

## What to give back

- | Ticker | Short % Float | Days to Cover | Active S-3/ATM Risk | Cash Runway | Technical Trigger | Squeeze Score |
- Max-Pain Short-Cover Trigger Price, Dilution Trap Warning, and Scale-Out Exit Ladder.

## Rules

- High short interest alone is NEVER a buy signal—most 30%-shorted stocks are headed to bankruptcy; require an active technical reclaim or fundamental surprise.
- ALWAYS check SEC EDGAR for open S-3/ATM dilution shelves before sizing into a small-cap squeeze.
- Never hold a parabolic short-squeeze spike without trailing stops; once forced short-covering exhausts, squeezes retrace 60-80% violently.

## Example

```text
Run short-interest-squeeze-analyzer on GME, CVNA, UPST, and BYND using yfinance short-float/volume stats and SEC EDGAR S-3 filing checks. Score squeeze mechanics 0-100 and flag any active ATM dilution traps.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
