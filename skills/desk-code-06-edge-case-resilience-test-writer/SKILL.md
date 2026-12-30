---
name: desk-code-06-edge-case-resilience-test-writer
description: "Writes tests for the ugly cases: missing prices, halts, half-filled orders and lost connections. Use when a trader says something like: 'Will my bot survive bad data?' 'Write tests for my bot.'"
license: MIT
metadata:
  title: "Edge-Case & Resilience Test Writer"
  department: "Coding"
  gate: "A"
  id: "AG-076"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# CODE-06 Edge-Case & Resilience Test Writer

## The job

Writes tests for the ugly cases: missing prices, halts, half-filled orders and lost connections.

## When to run it

- **Run it** on every code change, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Tests for bad data, fake brokers, restart checks.

## What you need

- **From you:** the bot's code.
- **Tools for the full version:** Claude Code, Python/Polars, NautilusTrader, Freqtrade, Pine Script v6, Git, pytest. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Feed the bot missing prices, spikes and gaps.
2. Fake half-filled orders, rejections and server errors (HTTP 429 and 504).
3. Restart it with a position open and check that nothing doubles.
4. Allow paper trading only when 100% of the risk tests pass.

## Problems it fixes

- **Problem:** A small bug, such as a missing price or dividing by zero, crashes the bot in the middle of a trade.
  **Fix:** Test the odd cases: no volume, halts, empty order books.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: case, expected, result.
- Test files.
- What must be fixed before paper trading.

## Hand over to

- [PAPER-06 Release & Dependency Soak Manager](../desk-paper-06-release-dependency-soak-manager/SKILL.md): Tests every update for 48 hours on paper before it replaces the live version. (in [WF34 Broker SDK / Strategy Release Staging & Soak](../flow-wf34-broker-sdk-strategy-release-staging-soak/SKILL.md))
- [PAPER-05 Chaos & Crash-Recovery Tester](../desk-paper-05-chaos-crash-recovery-tester/SKILL.md): Breaks the bot on purpose in paper mode to see if it recovers cleanly. (in [WF38 Post-Incident Root-Cause & Guardrail Upgrade](../flow-wf38-post-incident-root-cause-guardrail-upgrade/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
