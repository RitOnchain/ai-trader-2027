---
name: flow-wf18-weekly-sunday-edge-attribution-leak-plugger-review
description: "Finds what made and lost money this week and picks one leak to fix. Use when a trader says something like: 'Do my Sunday review.'"
license: MIT
metadata:
  title: "Weekly Sunday Edge Attribution & Leak-Plugger Review"
  group: "Workflows"
  gate: "A"
  id: "WF-018"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF18 Weekly Sunday Edge Attribution & Leak-Plugger Review

## What it does

Finds what made and lost money this week and picks one leak to fix.

**In detail:** Results by setup, hour and kind of market, how much of each move you kept, a drift check on each strategy, the biggest habit leak, and the top 3 jobs for next week.

## When to run it

- **Run it** every Sunday, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[JRNL-03 MFE/MAE & Exit-Efficiency Analyzer](../desk-jrnl-03-mfe-mae-exit-efficiency-analyzer/SKILL.md).** Measures how far trades ran for you and against you, to judge stops and exits.
2. **[JRNL-04 Weekly Edge Attribution & Leak Plugger](../desk-jrnl-04-weekly-edge-attribution-leak-plugger/SKILL.md).** Breaks results down by setup, hour, day and market to find the leak.
3. **[JRNL-05 Edge Decay & Strategy Retirement Monitor](../desk-jrnl-05-edge-decay-strategy-retirement-monitor/SKILL.md).** Checks if live results have drifted away from what testing showed. *Stop here for a clear yes.*
4. **[PSYC-07 Weekly Behavioral Pattern Synthesizer](../desk-psyc-07-weekly-behavioral-pattern-synthesizer/SKILL.md).** Finds the habit that costs you the most money each week.
5. **[CMD-06 Weekly Desk CEO Reviewer](../desk-cmd-06-weekly-desk-ceo-reviewer/SKILL.md).** Writes one honest page about your week: results, broken rules, and what to work on next.

## If something goes wrong

If the drift check says a strategy is fading, start WF19 for it.

## What to give back

- Results by setup and hour, the biggest leak, strategies that are fading, and three jobs for next week.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
