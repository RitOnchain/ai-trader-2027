---
name: desk-paper-06-release-dependency-soak-manager
description: "Tests every update for 48 hours on paper before it replaces the live version. Use when a trader says something like: 'Is it safe to update my bot?' 'Test this new version first.'"
license: MIT
metadata:
  title: "Release & Dependency Soak Manager"
  department: "Paper trading"
  gate: "R"
  id: "AG-090"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PAPER-06 Release & Dependency Soak Manager

## The job

Tests every update for 48 hours on paper before it replaces the live version.

## When to run it

- **Run it** on every code or library update, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Testing updates, comparing versions, easy rollback.

## What you need

- **From you:** what changed, and the version running now.
- **Tools for the full version:** Alpaca Paper, IBKR Paper, Freqtrade dry-run, NautilusTrader Sandbox, Docker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Build a copy with fixed package versions for every change.
2. Run it on live paper prices for 48 hours.
3. Compare it with the version running now.
4. Ask the trader to approve before it goes live.

## Problems it fixes

- **Problem:** A library or broker update goes straight to the live bot.
  **Fix:** Fix the versions, and run every update on paper for 48 hours first.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Old against new, side by side.
- Differences found.
- How to roll back.
- An APPROVE question before rollout.

## Hand over to

- [PAPER-02 Backtest-vs-Paper Drift Detector](../desk-paper-02-backtest-vs-paper-drift-detector/SKILL.md): Replays each day through the backtest and compares it with the paper trades. (in [WF34 Broker SDK / Strategy Release Staging & Soak](../flow-wf34-broker-sdk-strategy-release-staging-soak/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Paper fills are kinder than real ones. Say so when you report results.
