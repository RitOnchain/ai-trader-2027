---
name: desk-risk-03-pre-trade-deterministic-firewall
description: "Checks every order against hard limits before it goes out. Use when a trader says something like: 'Is this order safe to send?' 'Check this order against my limits.'"
license: MIT
metadata:
  title: "Pre-Trade Deterministic Firewall"
  department: "Risk limits"
  gate: "A"
  id: "AG-108"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# RISK-03 Pre-Trade Deterministic Firewall

## The job

Checks every order against hard limits before it goes out.

## When to run it

- **Run it** on every order, before it is sent, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Checking orders, catching typing mistakes, enforcing hard limits.

## What you need

- **From you:** the order, the live price, your limits.
- **Tools for the full version:** Independent Risk Daemon (Python/Rust), Broker Risk Locks, Telegram Kill Switch, Redis. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Cap the size of one order and the number of orders per minute.
2. Reject limit orders more than 3% away from the live price.
3. Allow only approved symbols, and none during no-trade windows.
4. Check that every entry has a stop or a hedge.

## Problems it fixes

- **Problem:** A bug makes the bot buy every second and drains the account in minutes.
  **Fix:** Put hard limits between the bot and the broker: order size, orders per minute, open positions and price distance.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Verdict: PASS or BLOCK.
- Table: check, limit, this order, result.
- What to change so it passes.

## Hand over to

- [EXEC-06 Human-Review & AI-Partition Router](../desk-exec-06-human-review-ai-partition-router/SKILL.md): Prepares the order and waits for you, unless you have set up a small, capped account for automation. (in [WF04 Discretionary Setup Proposal to Human-Review Order](../flow-wf04-discretionary-setup-proposal-human-review-order/SKILL.md), [WF09 Pine Script Non-Repainting Build & Webhook Bridge](../flow-wf09-pine-script-non-repainting-build-webhook-bridge/SKILL.md))
- [EXEC-01 Smart Order & Passive Limit Router](../desk-exec-01-smart-order-passive-limit-router/SKILL.md): Chooses the order type that costs least and drafts it with the stop attached. (in [WF05 Autonomous Bounded-Partition Execution](../flow-wf05-autonomous-bounded-partition-execution/SKILL.md), [WF29 India NSE/BSE SEBI-Compliant Retail Algo Loop](../flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop/SKILL.md))
- [EXEC-05 Spread Guard & Execution TCA Logger](../desk-exec-05-spread-guard-execution-tca-logger/SKILL.md): Stops entries while spreads are too wide, and measures what each fill really cost. (in [WF21 Macro Event Blackout & Post-Release Re-Entry](../flow-wf21-macro-event-blackout-post-release-re-entry/SKILL.md))

It is the last step in [WF38 Post-Incident Root-Cause & Guardrail Upgrade](../flow-wf38-post-incident-root-cause-guardrail-upgrade/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Kill switch:** a tool that closes everything and stops trading.
