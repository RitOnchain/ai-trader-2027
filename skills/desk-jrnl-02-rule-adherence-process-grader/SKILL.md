---
name: desk-jrnl-02-rule-adherence-process-grader
description: "Grades how well you followed your plan, apart from whether you made money. Use when a trader says something like: 'Did I follow my rules today?' 'Grade my trades.'"
license: MIT
metadata:
  title: "Rule-Adherence & Process Grader"
  department: "Journal"
  gate: "A"
  id: "AG-121"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# JRNL-02 Rule-Adherence & Process Grader

## The job

Grades how well you followed your plan, apart from whether you made money.

## When to run it

- **Run it** daily, after the close, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Grading process, spotting moved stops, counting the cost.

## What you need

- **From you:** your plan, and your trades.
- **Tools for the full version:** TradeZella or TraderSync or TradesViz or Edgewonk, Postgres/SQLite, Claude Code. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** On a phone? Copy a skill straight into Claude: [the 94 skills in tap-to-copy form](https://quants.md/opus-5.6/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Compare the real entry, stop and size with the plan.
2. Flag moved stops, early exits and revenge trades.
3. Give a weekly score from 0 to 100% next to the profit or loss.
4. Work out what broken rules cost each month.

## Problems it fixes

- **Problem:** You move your stop further away or add to a loser, hoping it comes back.
  **Fix:** Place the stop with the entry, and log every widened stop as a broken rule.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Score from 0 to 100.
- Table: trade, plan, what you did, rule broken.
- Money lost to broken rules.
- Good losses and lucky wins.

## Hand over to

- [JRNL-06 Screenshot & Replay Archive Builder](../desk-jrnl-06-screenshot-replay-archive-builder/SKILL.md): Saves a marked-up chart of every trade, so you can review by eye. (in [WF16 Daily EOD Automated Trade Journal & Process Audit](../flow-wf16-daily-eod-automated-trade-journal-process-audit/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
