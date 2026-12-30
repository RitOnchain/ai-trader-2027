---
name: desk-btest-04-cost-slippage-capacity-stress-tester
description: "Runs the test again with costs at two and three times normal. Use when a trader says something like: 'What if my trading costs double?' 'Are my backtest costs realistic?'"
license: MIT
metadata:
  title: "Cost, Slippage & Capacity Stress Tester"
  department: "Backtesting"
  gate: "A"
  id: "AG-081"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# BTEST-04 Cost, Slippage & Capacity Stress Tester

## The job

Runs the test again with costs at two and three times normal.

## When to run it

- **Run it** during testing, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Real costs, price impact, size limits.

## What you need

- **From you:** the strategy's trades, your fees, the typical spread.
- **Tools for the full version:** NautilusTrader, VectorBT, QuantConnect Lean, Qlib, QuantStats, Optuna, Python scipy. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Use your real fee tier and real spreads.
2. Run the test again with slippage at 2 and 3 times normal.
3. Cap order size at 1% of the bar's volume to see how big it can get.
4. Reject the strategy if it loses money at 2 times normal.

## Problems it fixes

- **Problem:** The backtest fills at perfect prices, with no spread, slippage or price impact.
  **Fix:** Test at 1, 2 and 3 times real costs. Drop anything that fails at 2 times.
- **Problem:** The backtest grows to 10 million dollars and still fills every order.
  **Fix:** Cap each order at 1 to 2% of volume and add the effect your own order has on price.
- **Problem:** Short trades ignore whether shares can be borrowed, and what that costs.
  **Fix:** Add borrow fees (5 to 50% a year for small stocks) and short only easy-to-borrow names.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: costs at 1x, 2x and 3x, and what is left.
- Largest size before you move the price.
- PASS only if the result is still positive at 2x.

## Hand over to

- [BTEST-07 Adversarial Red-Team Quant](../desk-btest-07-adversarial-red-team-quant/SKILL.md): Acts as a harsh reviewer whose only job is to find reasons to say no. (in [WF07 Hypothesis Card to Backtest to Red-Team Validation Pipeline](../flow-wf07-hypothesis-card-backtest-red-team-validation-pipeline/SKILL.md))
- [PAPER-01 Live-Feed Paper Runner](../desk-paper-01-live-feed-paper-runner/SKILL.md): Runs the strategy on live prices with pretend money for 30 to 60 days. (in [WF09 Pine Script Non-Repainting Build & Webhook Bridge](../flow-wf09-pine-script-non-repainting-build-webhook-bridge/SKILL.md))
- [STRAT-06 Cost & Turnover Viability Modeler](../desk-strat-06-cost-turnover-viability-modeler/SKILL.md): Checks if the average gain per trade is bigger than the cost of trading. (in [WF35 Execution TCA & Slippage Feedback Loop](../flow-wf35-execution-tca-slippage-feedback-loop/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- A good past result does not promise a good future one. Say so.

## Words used here

- **Slippage:** the gap between the price you expected and the price you got.
