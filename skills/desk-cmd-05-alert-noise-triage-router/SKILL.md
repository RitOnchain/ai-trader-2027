---
name: desk-cmd-05-alert-noise-triage-router
description: "Cuts alert noise: removes repeats, ranks what is left by urgency, and saves the small stuff for one daily digest. Use when a trader says something like: 'I get too many alerts, which ones matter?' 'Sort my alerts.'"
license: MIT
metadata:
  title: "Alert & Noise Triage Router"
  department: "Command"
  gate: "A"
  id: "AG-005"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# CMD-05 Alert & Noise Triage Router

## The job

Cuts alert noise: removes repeats, ranks what is left by urgency, and saves the small stuff for one daily digest.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Removing repeats, ranking urgency, respecting quiet hours.

## What you need

- **From you:** a list or screenshot of your alerts, your quiet hours.
- **Tools for the full version:** Claude Code, LangGraph or n8n, SQLite/Postgres, Telegram/Slack, Obsidian. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Not sure what to install first? Pick a ready set: [starter sets for traders](https://quants.md/collections/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Remove repeated alerts.
2. Send the most urgent ones (P0: risk limits and the kill switch) to the phone at once.
3. Hold low-priority research notes (P2) for one end-of-day digest.
4. Each week, count how many alerts led to action.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Act now: the few that need you.
- Read later: one grouped digest.
- Muted: what was dropped and why.
- Share of alerts you acted on this week.

## Hand over to

- [PSYC-06 Loss-Recovery & Drawdown Coach](../desk-psyc-06-loss-recovery-drawdown-coach/SKILL.md): Walks you back to trading after a heavy loss, in small steps. (in [WF06 Real-Time Kill-Switch & Panic Flatten](../flow-wf06-real-time-kill-switch-panic-flatten/SKILL.md))

It is the last step in [WF17 Real-Time Tilt & Overtrading Intervention](../flow-wf17-real-time-tilt-overtrading-intervention/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **P0:** the most urgent kind of alert.
- **Kill switch:** a tool that closes everything and stops trading.
