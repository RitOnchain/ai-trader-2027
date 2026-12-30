---
name: desk-paper-05-chaos-crash-recovery-tester
description: "Breaks the bot on purpose in paper mode to see if it recovers cleanly. Use when a trader says something like: 'What if my internet dies mid-trade?' 'Test how my bot recovers.'"
license: MIT
metadata:
  title: "Chaos & Crash-Recovery Tester"
  department: "Paper trading"
  gate: "A"
  id: "AG-089"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PAPER-05 Chaos & Crash-Recovery Tester

## The job

Breaks the bot on purpose in paper mode to see if it recovers cleanly.

## When to run it

- **Run it** before a strategy goes live, then monthly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Crash drills, recovery, no double orders.

## What you need

- **From you:** the bot, running in paper mode.
- **Tools for the full version:** Alpaca Paper, IBKR Paper, Freqtrade dry-run, NautilusTrader Sandbox, Docker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Stop the bot in the middle of a paper order and check that it recovers.
2. Cut the live feed for 5 minutes, and fake a server timeout (HTTP 504).
3. Check that no order was sent twice.
4. Check that the emergency close works under stress.

## Problems it fixes

- **Problem:** You never tested what happens after a crash, a half-filled order or a restart.
  **Fix:** Break it on purpose on paper: stop it mid-order, cut the internet for 5 minutes, check that it recovers.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: drill, what happened, pass or fail.
- Duplicate orders found.
- Time to recover.
- Fix list.

## Hand over to

- [PAPER-03 Micro-Live Canary Controller](../desk-paper-03-micro-live-canary-controller/SKILL.md): Moves a strategy that passed paper to 5 to 10% of its planned size, to learn the true costs. (in [WF08 Paper Soak to Chaos Drill to Micro-Live Promotion Gate](../flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate/SKILL.md))
- [RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md): Checks every order against hard limits before it goes out. (in [WF38 Post-Incident Root-Cause & Guardrail Upgrade](../flow-wf38-post-incident-root-cause-guardrail-upgrade/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Paper fills are kinder than real ones. Say so when you report results.
