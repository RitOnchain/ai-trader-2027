---
name: desk-btest-05-monte-carlo-tail-risk-simulator
description: "Shuffles your trades 10,000 times to show the worst falls you should expect. Use when a trader says something like: 'How bad could it get?' 'What is my worst drawdown?'"
license: MIT
metadata:
  title: "Monte Carlo & Tail-Risk Simulator"
  department: "Backtesting"
  gate: "A"
  id: "AG-082"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# BTEST-05 Monte Carlo & Tail-Risk Simulator

## The job

Shuffles your trades 10,000 times to show the worst falls you should expect.

## When to run it

- **Run it** during testing, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Shuffling trades, worst cases, chance of ruin.

## What you need

- **From you:** list of trade results, account size, risk per trade.
- **Tools for the full version:** NautilusTrader, VectorBT, QuantConnect Lean, Qlib, QuantStats, Optuna, Python scipy. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Shuffle the trades 10,000 times and read the worst drawdown in the 95th and 99th percentile.
2. Shuffle in blocks too, so wild periods stay together.
3. Work out the chance of hitting your stop-out level.
4. Set the size so you survive the 99th percentile case.

## Problems it fixes

- **Problem:** You trust 25 trades from one good year.
  **Fix:** Ask for 100 to 200 separate trades, or 5 to 10 years, or 2 or more crypto cycles.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Typical, bad and very bad drawdown.
- Chance of hitting your stop-out level.
- The size that survives the very bad case.

## Hand over to

- [SIZE-02 Fractional Kelly & Edge-Confidence Sizer](../desk-size-02-fractional-kelly-edge-confidence-sizer/SKILL.md): Uses a small fraction of the Kelly formula to cap bet size.
- [BTEST-07 Adversarial Red-Team Quant](../desk-btest-07-adversarial-red-team-quant/SKILL.md): Acts as a harsh reviewer whose only job is to find reasons to say no.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- A good past result does not promise a good future one. Say so.

## Words used here

- **Drawdown:** how far the account is below its highest point.
