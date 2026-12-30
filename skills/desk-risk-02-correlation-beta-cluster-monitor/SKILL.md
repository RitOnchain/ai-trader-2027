---
name: desk-risk-02-correlation-beta-cluster-monitor
description: "Shows when several positions are really one big bet. Use when a trader says something like: 'Are all my trades the same bet?' 'Am I too concentrated?'"
license: MIT
metadata:
  title: "Correlation & Beta Cluster Monitor"
  department: "Risk limits"
  gate: "A"
  id: "AG-107"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# RISK-02 Correlation & Beta Cluster Monitor

## The job

Shows when several positions are really one big bet.

## When to run it

- **Run it** before every trade, and every hour, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Linked positions, market exposure, sector caps.

## What you need

- **From you:** open positions with sizes.
- **Tools for the full version:** Independent Risk Daemon (Python/Rust), Broker Risk Locks, Telegram Kill Switch, Redis. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Check how closely all open positions moved together over 30 days.
2. Cap total market exposure and the share in one sector.
3. Block a new trade that adds to a group already at its limit.
4. Warn when links between markets rise above 0.75.

## Problems it fixes

- **Problem:** You hold 6 "different" trades that are all one bet on the market going up.
  **Fix:** Measure how they move together over 30 days and cap the group.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Groups that move together.
- Real exposure compared with the market.
- New trades to block.
- The smallest change that fixes it.

## Hand over to

- [RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md): Checks every order against hard limits before it goes out. (in [WF04 Discretionary Setup Proposal to Human-Review Order](../flow-wf04-discretionary-setup-proposal-human-review-order/SKILL.md))
- [RISK-04 Margin, Leverage & Liquidation Guard](../desk-risk-04-margin-leverage-liquidation-guard/SKILL.md): Watches margin and leverage, so one bad position cannot take the whole account. (in [WF20 Pre-Close Overnight Gap & Tail-Risk Check](../flow-wf20-pre-close-overnight-gap-tail-risk-check/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Kill switch:** a tool that closes everything and stops trading.
