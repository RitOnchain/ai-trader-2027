---
name: flow-wf35-execution-tca-slippage-feedback-loop
description: "Compares real trading costs with the numbers in the backtest each week. Use when a trader says something like: 'Are my real costs worse than I tested?'"
license: MIT
metadata:
  title: "Execution TCA & Slippage Feedback Loop"
  group: "Workflows"
  gate: "A"
  id: "WF-035"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF35 Execution TCA & Slippage Feedback Loop

## What it does

Compares real trading costs with the numbers in the backtest each week.

**In detail:** Compares this week's real slippage with the number in the backtest, updates the cost tables, and moves expensive orders to limit orders.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[EXEC-05 Spread Guard & Execution TCA Logger](../desk-exec-05-spread-guard-execution-tca-logger/SKILL.md).** Stops entries while spreads are too wide, and measures what each fill really cost.
2. **[DATA-07 Order-Book & Tick Recorder](../desk-data-07-order-book-tick-recorder/SKILL.md).** Records the order book and trades for your symbols, so test costs match real ones.
3. **[BTEST-04 Cost, Slippage & Capacity Stress Tester](../desk-btest-04-cost-slippage-capacity-stress-tester/SKILL.md).** Runs the test again with costs at two and three times normal.
4. **[STRAT-06 Cost & Turnover Viability Modeler](../desk-strat-06-cost-turnover-viability-modeler/SKILL.md).** Checks if the average gain per trade is bigger than the cost of trading.

## If something goes wrong

Pause the live strategy if real slippage is more than 2 times what the test allowed.

## What to give back

- Cost table by market and hour, and updated test settings.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Slippage:** the gap between the price you expected and the price you got.
