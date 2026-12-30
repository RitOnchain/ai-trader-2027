---
name: flow-wf26-24-7-infrastructure-health-dead-man-switch-cost-guard
description: "Watches the server, the connections, the backups and the AI bills day and night. Use when a trader says something like: 'Keep my bot and server healthy.'"
license: MIT
metadata:
  title: "24/7 Infrastructure Health, Dead-Man Switch & Cost Guard"
  group: "Workflows"
  gate: "A"
  id: "WF-026"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF26 24/7 Infrastructure Health, Dead-Man Switch & Cost Guard

## What it does

Watches the server, the connections, the backups and the AI bills day and night.

**In detail:** Watches the server, connection speed, an outside "still alive" check, nightly encrypted backups, and the daily AI spending cap.

## When to run it

- **Run it** all the time, with a daily summary, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[MON-01 VPS, Docker & Process Uptime Guardian](../desk-mon-01-vps-docker-process-uptime-guardian/SKILL.md).** Watches the server your bot runs on and reports problems.
2. **[MON-02 API Latency & Error-Rate Tracker](../desk-mon-02-api-latency-error-rate-tracker/SKILL.md).** Tracks how fast and how reliably your broker and data connections answer.
3. **[MON-03 Dead-Man's Switch & Failover Controller](../desk-mon-03-dead-mans-switch-failover-controller/SKILL.md).** Plans what happens to open orders if your whole setup goes dark.
4. **[MON-04 Log Aggregation & Anomaly Detector](../desk-mon-04-log-aggregation-anomaly-detector/SKILL.md).** Reads all the logs and picks out the lines that matter.
5. **[MON-05 LLM & Cloud Spend Cost Controller](../desk-mon-05-llm-cloud-spend-cost-controller/SKILL.md).** Keeps AI and server bills under a limit you set.
6. **[MON-06 Database Backup & Disaster Recovery](../desk-mon-06-database-backup-disaster-recovery/SKILL.md).** Makes sure journals, records and settings are copied somewhere safe and can be restored.

## If something goes wrong

If 3 checks in a row are missed, page the trader and let the exchange cancel open orders.

## What to give back

- Health page: up or down, slow links, last backup, spend against the cap.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
