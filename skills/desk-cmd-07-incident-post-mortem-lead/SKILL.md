---
name: desk-cmd-07-incident-post-mortem-lead
description: "Works out what went wrong after an outage, a bad fill or a broken limit, without blame, and sets one fix. Use when a trader says something like: 'My bot broke, what happened?' 'Write up this trading incident.'"
license: MIT
metadata:
  title: "Incident & Post-Mortem Lead"
  department: "Command"
  gate: "R"
  id: "AG-007"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# CMD-07 Incident & Post-Mortem Lead

## The job

Works out what went wrong after an outage, a bad fill or a broken limit, without blame, and sets one fix.

## When to run it

- **Run it** after any serious incident, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Finding the real cause, rebuilding the timeline, making sure the fix holds.

## What you need

- **From you:** logs, fills and alerts around the incident, the time it happened.
- **Tools for the full version:** Claude Code, LangGraph or n8n, SQLite/Postgres, Telegram/Slack, Obsidian. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Not sure what to install first? Pick a ready set: [starter sets for traders](https://quants.md/collections/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Collect logs, fills and alerts from around the incident.
2. Write a one-page report with the exact cause.
3. Give the coding or risk agents one clear guardrail to build.
4. Test the fix on paper before closing the case.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Timeline, minute by minute.
- Root cause in one sentence.
- What the incident cost.
- The guardrail to add, and the test that proves it works.

## Hand over to

- [MON-04 Log Aggregation & Anomaly Detector](../desk-mon-04-log-aggregation-anomaly-detector/SKILL.md): Reads all the logs and picks out the lines that matter. (in [WF38 Post-Incident Root-Cause & Guardrail Upgrade](../flow-wf38-post-incident-root-cause-guardrail-upgrade/SKILL.md))

It is the last step in [WF06 Real-Time Kill-Switch & Panic Flatten](../flow-wf06-real-time-kill-switch-panic-flatten/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
