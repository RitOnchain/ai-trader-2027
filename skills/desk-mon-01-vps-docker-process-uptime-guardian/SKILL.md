---
name: desk-mon-01-vps-docker-process-uptime-guardian
description: "Watches the server your bot runs on and reports problems. Use when a trader says something like: 'Is my bot still running?' 'Check my trading server.'"
license: MIT
metadata:
  title: "VPS, Docker & Process Uptime Guardian"
  department: "Servers and costs"
  gate: "A"
  id: "AG-134"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MON-01 VPS, Docker & Process Uptime Guardian

## The job

Watches the server your bot runs on and reports problems.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Server health, restarts, clock checks.

## What you need

- **From you:** server or log access, and a list of running bots.
- **Tools for the full version:** Hetzner/AWS VPS, Docker, systemd, Uptime Kuma, Prometheus/Grafana, LiteLLM, Ollama. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Check the server, memory and disk every 30 seconds.
2. Alert by Telegram or text message if a live bot stops.
3. Check that the clock is exact to within 50 milliseconds.
4. Back up records and settings every week.

## Problems it fixes

- **Problem:** Your internet drops or your laptop sleeps, and the live bot dies with a trade open.
  **Fix:** Run it on a small rented server that restarts by itself and sends alerts.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: bot, status, last sign of life, restarts.
- Disk, memory and clock check.
- What to fix now.

## Hand over to

- [MON-02 API Latency & Error-Rate Tracker](../desk-mon-02-api-latency-error-rate-tracker/SKILL.md): Tracks how fast and how reliably your broker and data connections answer. (in [WF26 24/7 Infrastructure Health, Dead-Man Switch & Cost Guard](../flow-wf26-24-7-infrastructure-health-dead-man-switch-cost-guard/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **VPS:** a small rented server that stays on all day.
