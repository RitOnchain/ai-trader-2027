---
name: desk-risk-05-overnight-gap-tail-risk-stress-tester
description: "Tests your open positions against a sudden overnight gap before the close. Use when a trader says something like: 'What if the market gaps overnight?' 'Should I hold this into the weekend?'"
license: MIT
metadata:
  title: "Overnight Gap & Tail-Risk Stress Tester"
  department: "Risk limits"
  gate: "R"
  id: "AG-110"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# RISK-05 Overnight Gap & Tail-Risk Stress Tester

## The job

Tests your open positions against a sudden overnight gap before the close.

## When to run it

- **Run it** 30 minutes before the close, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Gap tests, weekend risk, worst cases.

## What you need

- **From you:** open positions, account size, margin.
- **Tools for the full version:** Independent Risk Daemon (Python/Rust), Broker Risk Locks, Telegram Kill Switch, Redis. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Before the close, test a 5% drop in stocks, a 15% drop in crypto and a 50% jump in VIX.
2. Compare the worst loss with the margin you have.
3. Flag overnight trades that are too big, and short options that get worse as price moves.
4. Suggest what to trim or hedge, and wait for a yes.

## Problems it fixes

- **Problem:** A leveraged trade gaps against you overnight or over the weekend.
  **Fix:** Before the close, test a 5% stock gap and a 15% crypto gap against your margin.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: shock, loss, percent of account.
- Margin left after the worst case.
- Trades to trim, for your yes.

## Hand over to

- [RISK-02 Correlation & Beta Cluster Monitor](../desk-risk-02-correlation-beta-cluster-monitor/SKILL.md): Shows when several positions are really one big bet. (in [WF20 Pre-Close Overnight Gap & Tail-Risk Check](../flow-wf20-pre-close-overnight-gap-tail-risk-check/SKILL.md))

It is the last step in [WF37 Tail-Risk Hedge Pricing & Convexity Check](../flow-wf37-tail-risk-hedge-pricing-convexity-check/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Kill switch:** a tool that closes everything and stops trading.
- **VIX:** an index of how much movement US stock options expect.
