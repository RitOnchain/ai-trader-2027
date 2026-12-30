---
name: desk-code-05-git-experiment-config-librarian
description: "Records the code, data and settings behind every test and every live run. Use when a trader says something like: 'Which version made this result?' 'Keep track of my backtests.'"
license: MIT
metadata:
  title: "Git, Experiment & Config Librarian"
  department: "Coding"
  gate: "A"
  id: "AG-075"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# CODE-05 Git, Experiment & Config Librarian

## The job

Records the code, data and settings behind every test and every live run.

## When to run it

- **Run it** after every test or live run, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Version history, test logs, repeatable runs.

## What you need

- **From you:** the project folder, and the latest result.
- **Tools for the full version:** Claude Code, Python/Polars, NautilusTrader, Freqtrade, Pine Script v6, Git, pytest. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Fingerprint the data, code and settings of every backtest.
2. Save every run in a log that is never edited (SQLite or MLflow).
3. Fix the version of every package (uv.lock or Docker).
4. Tag every live version with the one to go back to.

## Problems it fixes

- **Problem:** You cannot tell which version of the code made which result.
  **Fix:** Save every rule sheet, setting, data set and live version with its own tag.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Run card: code version, data, settings, result.
- How to repeat it.
- The version to roll back to.

## Hand over to

- [CODE-06 Edge-Case & Resilience Test Writer](../desk-code-06-edge-case-resilience-test-writer/SKILL.md): Writes tests for the ugly cases: missing prices, halts, half-filled orders and lost connections. (in [WF34 Broker SDK / Strategy Release Staging & Soak](../flow-wf34-broker-sdk-strategy-release-staging-soak/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
