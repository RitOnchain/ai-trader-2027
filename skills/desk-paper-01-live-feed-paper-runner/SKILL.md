---
name: desk-paper-01-live-feed-paper-runner
description: "Runs the strategy on live prices with pretend money for 30 to 60 days. Use when a trader says something like: 'Start paper trading my strategy.' 'How is my paper test going?'"
license: MIT
metadata:
  title: "Live-Feed Paper Runner"
  department: "Paper trading"
  gate: "A"
  id: "AG-085"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PAPER-01 Live-Feed Paper Runner

## The job

Runs the strategy on live prices with pretend money for 30 to 60 days.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Dry runs on live prices, order tracking, logs.

## What you need

- **From you:** finished code or rules, and a paper account.
- **Tools for the full version:** Alpaca Paper, IBKR Paper, Freqtrade dry-run, NautilusTrader Sandbox, Docker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Run the approved strategy on live prices in paper mode.
2. Record every signal, order and pretend fill.
3. Track errors and downtime.
4. Keep going for 30 to 60 days, or 50 trades or more.

## Problems it fixes

- **Problem:** You skip paper trading and put a new bot straight on full real money.
  **Fix:** Require 30 to 60 days, or 50 trades or more, on paper first.
- **Problem:** Exchange test sites have fake liquidity that looks nothing like the real market.
  **Fix:** Use live prices with a local paper engine instead.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Day count and trades so far.
- Table: signal, order, fill.
- Errors and downtime.
- Days left before it can move on.

## Hand over to

- [PAPER-02 Backtest-vs-Paper Drift Detector](../desk-paper-02-backtest-vs-paper-drift-detector/SKILL.md): Replays each day through the backtest and compares it with the paper trades. (in [WF08 Paper Soak to Chaos Drill to Micro-Live Promotion Gate](../flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate/SKILL.md))
- [RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md): Checks every order against hard limits before it goes out. (in [WF09 Pine Script Non-Repainting Build & Webhook Bridge](../flow-wf09-pine-script-non-repainting-build-webhook-bridge/SKILL.md))

It is the last step in [WF40 New Market Onboarding & Venue Spec Certification](../flow-wf40-new-market-onboarding-venue-spec-certification/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Paper fills are kinder than real ones. Say so when you report results.
