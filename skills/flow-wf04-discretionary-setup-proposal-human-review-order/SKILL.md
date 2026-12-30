---
name: flow-wf04-discretionary-setup-proposal-human-review-order
description: "Takes one setup through trend, grade, stop, size and risk checks, then drafts an order for you to approve. Use when a trader says something like: 'Check this setup and draft the order.'"
license: MIT
metadata:
  title: "Discretionary Setup Proposal to Human-Review Order"
  group: "Workflows"
  gate: "R"
  id: "WF-004"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF04 Discretionary Setup Proposal to Human-Review Order

## What it does

Takes one setup through trend, grade, stop, size and risk checks, then drafts an order for you to approve.

**In detail:** The bigger trend has to agree. The stop and target come from ATR. Risk is 0.5% of the account. The trade must also pass the group limit and the order check.

## When to run it

- **Run it** when a setup alert fires, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[SCRN-06 Pre-Breakout Proximity Alert Engine](../desk-scrn-06-pre-breakout-proximity-alert-engine/SKILL.md).** Warns you when a setup gets close to its level, not after it has run.
2. **[TECH-02 Multi-Timeframe Alignment Agent](../desk-tech-02-multi-timeframe-alignment-agent/SKILL.md).** Checks the weekly, daily, hourly and entry charts to see if they point the same way.
3. **[TECH-04 Structured Numerical Chart Analyst](../desk-tech-04-structured-numerical-chart-analyst/SKILL.md).** Reads the actual price data, not the picture, and grades the setup.
4. **[TECH-05 Volatility & ATR Stop-Target Architect](../desk-tech-05-volatility-atr-stop-target-architect/SKILL.md).** Sets a stop and targets that fit how much this market really moves.
5. **[SIZE-01 Fixed-Fractional & Volatility-Target Sizer](../desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md).** Works out exact size from your account, your stop, and the share you are willing to lose.
6. **[RISK-02 Correlation & Beta Cluster Monitor](../desk-risk-02-correlation-beta-cluster-monitor/SKILL.md).** Shows when several positions are really one big bet.
7. **[RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md).** Checks every order against hard limits before it goes out.
8. **[EXEC-06 Human-Review & AI-Partition Router](../desk-exec-06-human-review-ai-partition-router/SKILL.md).** Prepares the order and waits for you, unless you have set up a small, capped account for automation. *Stop here for a clear yes.*

## If something goes wrong

If TECH-02 or RISK-03 says no, drop the order and record the reason.

## What to give back

- A draft order waiting for your yes, or a rejection with the reason.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **ATR:** average true range, the size of a normal bar or day; used to set stops.
