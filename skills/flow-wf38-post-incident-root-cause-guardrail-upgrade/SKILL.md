---
name: flow-wf38-post-incident-root-cause-guardrail-upgrade
description: "Rebuilds what happened, adds a guardrail, and tests it before full size returns. Use when a trader says something like: 'Something broke, make sure it never happens again.'"
license: MIT
metadata:
  title: "Post-Incident Root-Cause & Guardrail Upgrade"
  group: "Workflows"
  gate: "R"
  id: "WF-038"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF38 Post-Incident Root-Cause & Guardrail Upgrade

## What it does

Rebuilds what happened, adds a guardrail, and tests it before full size returns.

**In detail:** Rebuilds the timeline, adds a fixed guardrail and a test, and proves it in a crash drill before full size comes back.

## When to run it

- **Run it** after any serious incident, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[CMD-07 Incident & Post-Mortem Lead](../desk-cmd-07-incident-post-mortem-lead/SKILL.md).** Works out what went wrong after an outage, a bad fill or a broken limit, without blame, and sets one fix. *Stop here for a clear yes.*
2. **[MON-04 Log Aggregation & Anomaly Detector](../desk-mon-04-log-aggregation-anomaly-detector/SKILL.md).** Reads all the logs and picks out the lines that matter.
3. **[CODE-06 Edge-Case & Resilience Test Writer](../desk-code-06-edge-case-resilience-test-writer/SKILL.md).** Writes tests for the ugly cases: missing prices, halts, half-filled orders and lost connections.
4. **[PAPER-05 Chaos & Crash-Recovery Tester](../desk-paper-05-chaos-crash-recovery-tester/SKILL.md).** Breaks the bot on purpose in paper mode to see if it recovers cleanly.
5. **[RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md).** Checks every order against hard limits before it goes out.

## If something goes wrong

Keep the strategy on paper until the new guardrail passes the drill.

## What to give back

- One-page report, the new guardrail, and the drill result.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
