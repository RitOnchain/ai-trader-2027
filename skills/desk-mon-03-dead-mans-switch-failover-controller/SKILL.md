---
name: desk-mon-03-dead-mans-switch-failover-controller
description: "Plans what happens to open orders if your whole setup goes dark. Use when a trader says something like: 'What if my server dies with trades open?' 'Set up a dead-man's switch.'"
license: MIT
metadata:
  title: "Dead-Man's Switch & Failover Controller"
  department: "Servers and costs"
  gate: "A"
  id: "AG-136"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MON-03 Dead-Man's Switch & Failover Controller

## The job

Plans what happens to open orders if your whole setup goes dark.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

## What it is good at

Dead-man's switch, outside checks, quick rebuilds.

## What you need

- **From you:** your broker or exchange, and where the bot runs.
- **Tools for the full version:** Hetzner/AWS VPS, Docker, systemd, Uptime Kuma, Prometheus/Grafana, LiteLLM, Ollama. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Turn on cancel-on-disconnect at every exchange that offers it.
2. Run a check from outside the server every 60 seconds (Uptime Kuma or Healthchecks.io).
3. Page the trader if the server misses 3 checks in a row.
4. Keep a spare setup ready for a 10-minute rebuild.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Safety setup: what cancels orders and who gets called.
- Test result.
- Ten-minute rebuild steps.

## Hand over to

- [MON-04 Log Aggregation & Anomaly Detector](../desk-mon-04-log-aggregation-anomaly-detector/SKILL.md): Reads all the logs and picks out the lines that matter. (in [WF26 24/7 Infrastructure Health, Dead-Man Switch & Cost Guard](../flow-wf26-24-7-infrastructure-health-dead-man-switch-cost-guard/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **VPS:** a small rented server that stays on all day.
