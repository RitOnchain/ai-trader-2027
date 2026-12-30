---
name: earnings-iv-crush-straddle-builder
description: "Compares the options-implied earnings move against the stock's trailing 8-12 quarter realized earnings moves to identify overpriced IV-crush short-vol setups vs underpriced long-gamma straddles. Use when a trader asks: Plan an earnings trade"
license: MIT
effort: high
metadata:
  title: "Plan an earnings trade"
  category: "Options & futures"
  markets: "Options, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Earnings IV Crush & Straddle/Strangle Builder

**Plan an earnings trade** Shows if the market is pricing too big or too small a move.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a stock. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Compare NVDA's options-implied earnings move against its last 8 actual earnings moves."
- "Is earnings IV overpriced (sell iron condor/double calendar) or underpriced (buy straddle) on NFLX?"
- "Model exact post-earnings IV crush PnL across +/-15% stock move scenarios."
- "Build a defined-risk earnings play with breakevens outside the 8-quarter average move."

## What you need

- Ticker, earnings date/time (BMO/AMC), front-week ATM straddle price, back-month IV, and last 8-12 quarterly earnings gap dates.
- **Free data:** Yahoo Finance Options & Earnings History (yfinance), SEC EDGAR

## Steps

1. Compute Implied Earnings Move (IEM): IEM_% = (ATM_Call + ATM_Put) * 0.85 / Spot_Price (using the nearest post-earnings expiration).
2. Pull the last 8-12 historical earnings dates from yfinance and compute the actual 1-day post-earnings absolute % move (close-before to open-after AND close-before to close-after): Mean Move, Median Move, Max Move, and % of Quarters where Actual Move < Implied Move.
3. Compute the Overpricing Ratio = IEM_% / Historical_Mean_Move_%: Ratio >= 1.25 signals Overpriced IV (favors defined-risk Iron Condor / Iron Fly / Double Calendar); Ratio <= 0.85 signals Underpriced IV (favors Long Straddle/Strangle or Pre-Earnings Calendar).
4. Model Post-Earnings IV Crush: project front-week IV collapsing down to back-month/baseline IV (typically 40%-65% IV drop overnight) and compute exact Black-Scholes PnL matrix across -2.0x to +2.0x IEM.
5. Specify exact breakevens, max profit, max loss, and Kelly-capped position sizing (max 1-2% account risk per binary event).

## What to give back

- | Quarter | Earnings Date | Actual 1D Move (%) | Beat Implied? |
- Implied vs Historical Summary (IEM %, 8Q Mean, 8Q Max, Overpricing Ratio, Verdict).
- Recommended Defined-Risk Structure & Post-Crush PnL Scenario Matrix.

## Rules

- Never sell undefined-risk naked strangles into earnings—a single 3σ gap (e.g., +25% or -30%) wipes out years of small wins.
- Check whether the front expiration has 1 DTE vs 4 DTE after earnings; extra days after the announcement retain residual theta/gamma.
- Exit short-vol earnings trades promptly within the first 30-60 minutes after the post-earnings open once IV crush is harvested.

## Example

```text
Run earnings-iv-crush-straddle-builder on META using yfinance historical earnings dates (last 8 quarters) and current nearest post-earnings options chain. Compare implied vs realized moves and build the optimal defined-risk structure.
```
