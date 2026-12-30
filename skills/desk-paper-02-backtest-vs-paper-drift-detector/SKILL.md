---
name: desk-paper-02-backtest-vs-paper-drift-detector
description: "Replays each day through the backtest and compares it with the paper trades. Use when a trader says something like: 'Does paper match the backtest?' 'Why are my paper trades different?'"
license: MIT
metadata:
  title: "Backtest-vs-Paper Drift Detector"
  department: "Paper trading"
  gate: "A"
  id: "AG-086"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PAPER-02 Backtest-vs-Paper Drift Detector

## The job

Replays each day through the backtest and compares it with the paper trades.

## When to run it

- **Run it** every night, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Comparing paper with the test, finding bugs.

## What you need

- **From you:** paper trades, backtest code, the day's data.
- **Tools for the full version:** Alpaca Paper, IBKR Paper, Freqtrade dry-run, NautilusTrader Sandbox, Docker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Each night, replay the day through the backtest.
2. Compare the time, direction and size of every signal.
3. Raise an alert if fewer than 98% match.
4. Compare paper slippage with the number used in the test.

## Problems it fixes

- **Problem:** Nobody checks if paper trades match what the backtest said for the same day.
  **Fix:** Compare them automatically every night.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Match rate, against the 98% line.
- Table of mismatches and causes.
- Slippage: expected against real.
- Verdict: OK or INVESTIGATE.

## Hand over to

- [PAPER-05 Chaos & Crash-Recovery Tester](../desk-paper-05-chaos-crash-recovery-tester/SKILL.md): Breaks the bot on purpose in paper mode to see if it recovers cleanly. (in [WF08 Paper Soak to Chaos Drill to Micro-Live Promotion Gate](../flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate/SKILL.md))
- [IDEA-04 Research Graveyard Curator](../desk-idea-04-research-graveyard-curator/SKILL.md): Keeps a record of every idea that failed and why, so you don't test it twice. (in [WF19 Strategy Edge-Decay Audit & Retirement Protocol](../flow-wf19-strategy-edge-decay-audit-retirement-protocol/SKILL.md))

It is the last step in [WF34 Broker SDK / Strategy Release Staging & Soak](../flow-wf34-broker-sdk-strategy-release-staging-soak/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Paper fills are kinder than real ones. Say so when you report results.

## Words used here

- **Slippage:** the gap between the price you expected and the price you got.
