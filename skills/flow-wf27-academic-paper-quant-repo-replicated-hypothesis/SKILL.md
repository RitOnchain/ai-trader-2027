---
name: flow-wf27-academic-paper-quant-repo-replicated-hypothesis
description: "Reads new research, strips the hype, checks costs, and writes a small test notebook. Use when a trader says something like: 'Turn this paper into something I can test.'"
license: MIT
metadata:
  title: "Academic Paper & Quant Repo to Replicated Hypothesis"
  group: "Workflows"
  gate: "A"
  id: "WF-027"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF27 Academic Paper & Quant Repo to Replicated Hypothesis

## What it does

Reads new research, strips the hype, checks costs, and writes a small test notebook.

**In detail:** Reads selected papers and popular projects, removes the hype, checks if anything is left after costs, and writes a clean notebook that repeats the result.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[LRN-06 Academic Paper & Book Distiller](../desk-lrn-06-academic-paper-book-distiller/SKILL.md).** Turns a research paper or a trading book into an idea you can test yourself.
2. **[IDEA-06 X & Quant Community Signal Harvester](../desk-idea-06-x-quant-community-signal-harvester/SKILL.md).** Takes a strategy from a post or an open project, removes the hype, and keeps only what can be tested.
3. **[IDEA-01 Hypothesis Card Architect](../desk-idea-01-hypothesis-card-architect/SKILL.md).** Turns a hunch into a one-page idea card that can be proved wrong.
4. **[STRAT-06 Cost & Turnover Viability Modeler](../desk-strat-06-cost-turnover-viability-modeler/SKILL.md).** Checks if the average gain per trade is bigger than the cost of trading.
5. **[CODE-01 Modular Strategy Engineer](../desk-code-01-modular-strategy-engineer/SKILL.md).** Writes the strategy in clean parts, so signals, size, risk and orders never get mixed up.

## If something goes wrong

Log it in the list of failed ideas (IDEA-04) if the data costs more than one trader can afford.

## What to give back

- Idea card and notebook, or a note on why it was dropped.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
