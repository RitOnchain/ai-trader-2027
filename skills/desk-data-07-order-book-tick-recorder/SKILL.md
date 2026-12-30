---
name: desk-data-07-order-book-tick-recorder
description: "Records the order book and trades for your symbols, so test costs match real ones. Use when a trader says something like: 'Record the order book for my symbols.' 'What spread should my backtest use?'"
license: MIT
metadata:
  title: "Order-Book & Tick Recorder"
  department: "Market data"
  gate: "A"
  id: "AG-021"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# DATA-07 Order-Book & Tick Recorder

## The job

Records the order book and trades for your symbols, so test costs match real ones.

## When to run it

- **Run it** all the time, for the symbols you trade, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Recording depth, measuring spreads, saving space.

## What you need

- **From you:** symbols, hours, storage space.
- **Tools for the full version:** Databento, Polygon.io, OpenBB, CCXT, cryptofeed, DuckDB, Polars, Parquet. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Record the best prices and the depth behind them for the symbols you trade.
2. Work out the usual spread and depth for each hour.
3. Pass those real spreads to the backtest agents.
4. Delete old raw files when space runs low.

## Problems it fixes

- **Problem:** A short-term backtest without order book data is fiction.
  **Fix:** Record the order book for 30 days or more, or buy only the slices you need.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Files saved, with times.
- Typical spread and depth by hour.
- The cost number to use in backtests.
- What was deleted to save space.

## Hand over to

- [BTEST-04 Cost, Slippage & Capacity Stress Tester](../desk-btest-04-cost-slippage-capacity-stress-tester/SKILL.md): Runs the test again with costs at two and three times normal. (in [WF35 Execution TCA & Slippage Feedback Loop](../flow-wf35-execution-tca-slippage-feedback-loop/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
