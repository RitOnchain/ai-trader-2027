---
name: desk-btest-03-cross-sectional-robustness-tester
description: "Runs the same rules on 20 to 100 similar markets without changing anything. Use when a trader says something like: 'Does it work on other stocks too?' 'Is this only good on one ticker?'"
license: MIT
metadata:
  title: "Cross-Sectional Robustness Tester"
  department: "Backtesting"
  gate: "A"
  id: "AG-080"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# BTEST-03 Cross-Sectional Robustness Tester

## The job

Runs the same rules on 20 to 100 similar markets without changing anything.

## When to run it

- **Run it** during testing, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Testing on similar markets, removing lucky trades.

## What you need

- **From you:** the rules, and a list of similar markets.
- **Tools for the full version:** NautilusTrader, VectorBT, QuantConnect Lean, Qlib, QuantStats, Optuna, Python scipy. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Run the same rules on the whole group without changing a setting.
2. Check the result again without the 3 best trades.
3. Check that the middle market in the group is still positive.
4. Flag strategies that work on one ticker only.

## Problems it fixes

- **Problem:** You tune a strategy on one ticker, such as NVDA or Bitcoin.
  **Fix:** Run the same rules on 20 to 100 similar names. A real edge usually shows up in more than one.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: market, trades, average result.
- Share of markets with a positive result.
- Result without the three best trades.
- Verdict: general or lucky.

## Hand over to

- [BTEST-04 Cost, Slippage & Capacity Stress Tester](../desk-btest-04-cost-slippage-capacity-stress-tester/SKILL.md): Runs the test again with costs at two and three times normal.
- [BTEST-07 Adversarial Red-Team Quant](../desk-btest-07-adversarial-red-team-quant/SKILL.md): Acts as a harsh reviewer whose only job is to find reasons to say no.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- A good past result does not promise a good future one. Say so.
