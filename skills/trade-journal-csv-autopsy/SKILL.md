---
name: trade-journal-csv-autopsy
description: "Performs a deep quantitative autopsy on raw broker/exchange trade CSV exports—segmenting expectancy by setup, ticker, hour-of-day, day-of-week, hold time, long-vs-short, and MAE/MFE to isolate exact PnL leaks. Use when a trader asks: Where am I losing money?"
license: MIT
effort: xhigh
metadata:
  title: "Where am I losing money?"
  category: "Risk & journal"
  markets: "Stocks, Crypto, Futures, Forex, Options"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Trade Journal CSV Autopsy & Edge-Leak Finder

**Where am I losing money?** Drop in your trade history, get your 3 biggest leaks.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your trades as a CSV. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Run a full forensic autopsy on my last 200 trades CSV and find where I'm leaking money."
- "Segment my trade history by hour of day, day of week, long vs short, and hold duration."
- "Calculate my actual Expectancy, Profit Factor, SQN, and what my PnL would be if I cut my worst 2 leaks."
- "Analyze my MAE/MFE to tell me if my stops are too tight or if I'm cutting winners too early."

## What you need

- CSV trade log (symbol, side, entry_time, exit_time, entry_px, exit_px, qty, pnl_net, fees, optional setup_tag/MAE/MFE).
- **Free data:** User Broker / TradingView / Exchange Trade History CSV

## Steps

1. Parse and normalize the CSV, reconstructing round-trip trades if raw fill logs are provided, and compute headline KPIs: Total Trades, Net PnL, Gross Profit/Loss, Fee Drag (% of Gross Profit), Win Rate, Avg Win, Avg Loss, Payoff Ratio, Expectancy ($ and R), Profit Factor, Sharpe, and Van Tharp SQN.
2. Slice Expectancy across 6 Diagnostic Dimensions: (1) Time-of-Day / Session Window, (2) Day-of-Week, (3) Asset/Ticker, (4) Long vs Short, (5) Holding Duration buckets (<15m, 15m-2h, 2h-1d, >1d), and (6) Setup Tag (if present).
3. Identify the Top 3 Profit Engines (highest positive expectancy buckets) and Top 3 Equity Leaks (buckets with negative expectancy bleeding the account).
4. Run Counterfactual Equity Simulation: compute exact net PnL, Win Rate, and Max DD if the trader had simply ELIMINATED the Top 2 leaks (e.g., no trades after 14:00 ET, no counter-trend shorts).
5. Audit Execution Hygiene (if MAE/MFE available): flag 'Stops Too Tight' (high % of losers that later hit target), 'Premature Profit-Taking' (Avg MFE > 2x realized exit), and 'Loser Averaging / Hopium' (losing trades held 3x longer than winners).
6. Deliver a 3-Rule Concrete Prescription for the next 30 trades.

## What to give back

- Headline KPI Scorecard Table (Net PnL, Win%, PF, Expectancy, SQN, Fee Drag %).
- 6-Dimension Expectancy Breakdown Tables highlighting Top 3 Engines vs Top 3 Leaks.
- Counterfactual PnL Improvement Table ('Actual' vs 'After Cutting Top 2 Leaks') & 3-Rule Action Plan.

## Rules

- Never draw hard conclusions from buckets with < 10 trades—flag small-sample buckets explicitly as [LOW SAMPLE].
- Verify whether CSV PnL is gross or net of commissions/funding; high-frequency accounts often look profitable gross while bleeding out on taker fees.
- Avoid generic advice ('manage risk better'); every rule must tie directly to a specific measured number in the user's CSV.

## Example

```text
Run trade-journal-csv-autopsy on my uploaded broker_trades_2026.csv. Segment expectancy by hour-of-day, day-of-week, ticker, side, and hold duration; quantify fee drag; run the counterfactual leak-removal simulation; and give 3 strict rules.
```
