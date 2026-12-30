---
name: flow-wf39-quarterly-deep-dive-tearsheet-stage-graduation
description: "Looks at 90 days of results, your rules and your savings to decide if you move up. Use when a trader says something like: 'Am I ready for the next stage?'"
license: MIT
metadata:
  title: "Quarterly Deep-Dive Tearsheet & Stage Graduation"
  group: "Workflows"
  gate: "H"
  id: "WF-039"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF39 Quarterly Deep-Dive Tearsheet & Stage Graduation

## What it does

Looks at 90 days of results, your rules and your savings to decide if you move up.

**In detail:** Looks at 90 days of results after tax against the benchmark, checks that 12 to 24 months of living costs are set aside, and decides if you move from one stage (0 to 4) to the next.

## When to run it

- **Run it** every quarter, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

**Set up:** New to this? Read the short setup guides first: [setup guides for traders](https://quants.md/learn/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[JRNL-07 Quarterly Deep-Dive Performance Report](../desk-jrnl-07-quarterly-deep-dive-performance-report/SKILL.md).** Writes a full report of your quarter, the way a fund would.
2. **[PORT-01 Benchmark & Alpha Attribution Engine](../desk-port-01-benchmark-alpha-attribution-engine/SKILL.md).** Compares your trading, after costs and tax, with simply holding the index.
3. **[PORT-07 Long-Term Compounding & Runway Planner](../desk-port-07-long-term-compounding-runway-planner/SKILL.md).** Checks that your living costs are covered first, so you never trade with rent money. *The trader does this step.*
4. **[LRN-01 Curriculum & Stage Coach](../desk-lrn-01-curriculum-stage-coach/SKILL.md).** Coaches you through stages 0 to 4, one at a time, so you learn costs, sizing and survival before you use real money.
5. **[CMD-06 Weekly Desk CEO Reviewer](../desk-cmd-06-weekly-desk-ceo-reviewer/SKILL.md).** Writes one honest page about your week: results, broken rules, and what to work on next.

## If something goes wrong

Stay at this stage if the rule score is under 85%, or if the worst drawdown was bigger than planned.

## What to give back

- MOVE UP, STAY or STEP BACK, with the numbers.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Most day traders lose money. Never rush anyone towards real money.

## Words used here

- **Drawdown:** how far the account is below its highest point.
