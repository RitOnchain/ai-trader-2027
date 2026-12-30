---
name: flow-wf34-broker-sdk-strategy-release-staging-soak
description: "Tests any new version for two days on paper before it replaces the old one. Use when a trader says something like: 'Update my bot safely.'"
license: MIT
metadata:
  title: "Broker SDK / Strategy Release Staging & Soak"
  group: "Workflows"
  gate: "R"
  id: "WF-034"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF34 Broker SDK / Strategy Release Staging & Soak

## What it does

Tests any new version for two days on paper before it replaces the old one.

**In detail:** Fixes the package versions, runs all tests including the look-ahead check, runs 48 hours on live paper prices, and compares with the live version before you approve.

## When to run it

- **Run it** on every code or library update, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[MON-07 Broker & Exchange API Changelog Watcher](../desk-mon-07-broker-exchange-api-changelog-watcher/SKILL.md).** Watches for changes in broker tools, fees and connections before they cause trouble.
2. **[CODE-05 Git, Experiment & Config Librarian](../desk-code-05-git-experiment-config-librarian/SKILL.md).** Records the code, data and settings behind every test and every live run.
3. **[CODE-06 Edge-Case & Resilience Test Writer](../desk-code-06-edge-case-resilience-test-writer/SKILL.md).** Writes tests for the ugly cases: missing prices, halts, half-filled orders and lost connections.
4. **[PAPER-06 Release & Dependency Soak Manager](../desk-paper-06-release-dependency-soak-manager/SKILL.md).** Tests every update for 48 hours on paper before it replaces the live version. *Stop here for a clear yes.*
5. **[PAPER-02 Backtest-vs-Paper Drift Detector](../desk-paper-02-backtest-vs-paper-drift-detector/SKILL.md).** Replays each day through the backtest and compares it with the paper trades.

## If something goes wrong

If anything looks wrong, go straight back to the last version that worked.

## What to give back

- Side-by-side report, and a choice: approve or roll back.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Look-ahead:** using data the strategy could not have known yet.
