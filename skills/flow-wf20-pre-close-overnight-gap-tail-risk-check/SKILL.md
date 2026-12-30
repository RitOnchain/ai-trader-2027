---
name: flow-wf20-pre-close-overnight-gap-tail-risk-check
description: "Tests your open trades against a big overnight gap before the close. Use when a trader says something like: 'Should I hold this overnight?'"
license: MIT
metadata:
  title: "Pre-Close Overnight Gap & Tail-Risk Check"
  group: "Workflows"
  gate: "R"
  id: "WF-020"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF20 Pre-Close Overnight Gap & Tail-Risk Check

## What it does

Tests your open trades against a big overnight gap before the close.

**In detail:** Tests a 5% drop in stocks and a 15% drop in crypto against your open trades and the coming big releases, then suggests what to trim or hedge.

## When to run it

- **Run it** daily, 30 minutes before the close, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

**Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[RISK-05 Overnight Gap & Tail-Risk Stress Tester](../desk-risk-05-overnight-gap-tail-risk-stress-tester/SKILL.md).** Tests your open positions against a sudden overnight gap before the close. *Stop here for a clear yes.*
2. **[RISK-02 Correlation & Beta Cluster Monitor](../desk-risk-02-correlation-beta-cluster-monitor/SKILL.md).** Shows when several positions are really one big bet.
3. **[RISK-04 Margin, Leverage & Liquidation Guard](../desk-risk-04-margin-leverage-liquidation-guard/SKILL.md).** Watches margin and leverage, so one bad position cannot take the whole account.
4. **[MAC-01 Economic Calendar & Blackout Guard](../desk-mac-01-economic-calendar-blackout-guard/SKILL.md).** Lists the big scheduled releases and gives you clear no-trade windows around them.
5. **[DERIV-06 Futures Roll & Term-Structure Analyst](../desk-deriv-06-futures-roll-term-structure-analyst/SKILL.md).** Tells you when to move to the next futures contract and what it costs. *Stop here for a clear yes.*

## If something goes wrong

Send an alert if the tested loss is more than 4% of the account.

## What to give back

- Loss in each gap, margin left, and what to trim.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
