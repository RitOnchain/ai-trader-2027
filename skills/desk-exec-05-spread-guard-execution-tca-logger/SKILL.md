---
name: desk-exec-05-spread-guard-execution-tca-logger
description: "Stops entries while spreads are too wide, and measures what each fill really cost. Use when a trader says something like: 'How much did slippage cost me?' 'Is the spread too wide right now?'"
license: MIT
metadata:
  title: "Spread Guard & Execution TCA Logger"
  department: "Placing orders"
  gate: "A"
  id: "AG-096"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# EXEC-05 Spread Guard & Execution TCA Logger

## The job

Stops entries while spreads are too wide, and measures what each fill really cost.

## When to run it

- **Run it** all the time, with a weekly report, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Spread limits, fill quality, worst hours.

## What you need

- **From you:** your fills with times, and the price when you decided.
- **Tools for the full version:** IBKR API/MCP, Alpaca API/MCP, CCXT, Hyperliquid SDK, Kite/Dhan API, NautilusTrader. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Block entries while the spread is more than 2 times normal.
2. Record the price at the signal, at arrival and at the fill.
3. Each week, work out slippage by venue, symbol and hour.
4. Tell the strategy and backtest agents if live costs are higher than tested.

## Problems it fixes

- **Problem:** You chase fills in the first 1 to 5 minutes, when spreads are 3 to 5 times wider.
  **Fix:** Wait until the spread is back to normal, unless the strategy is built for the open.
- **Problem:** You never measure the gap between the price you wanted and the price you got.
  **Fix:** Record the decision, arrival and fill price for every order.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Spread now against normal: open or blocked.
- Table: trade, decision price, fill, cost.
- Worst hours and venues.
- Real cost against the backtest.

## Hand over to

- [NEWS-04 Second-Order Catalyst & Sympathy Mapper](../desk-news-04-second-order-catalyst-sympathy-mapper/SKILL.md): Looks past the headline for related stocks and slower moves after a big surprise. (in [WF21 Macro Event Blackout & Post-Release Re-Entry](../flow-wf21-macro-event-blackout-post-release-re-entry/SKILL.md))
- [DATA-07 Order-Book & Tick Recorder](../desk-data-07-order-book-tick-recorder/SKILL.md): Records the order book and trades for your symbols, so test costs match real ones. (in [WF35 Execution TCA & Slippage Feedback Loop](../flow-wf35-execution-tca-slippage-feedback-loop/SKILL.md))

It is the last step in [WF05 Autonomous Bounded-Partition Execution](../flow-wf05-autonomous-bounded-partition-execution/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
- **Slippage:** the gap between the price you expected and the price you got.
