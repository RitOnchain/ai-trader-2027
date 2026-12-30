---
name: flow-wf16-daily-eod-automated-trade-journal-process-audit
description: "Logs every trade after the close, saves charts, grades your rules, and updates risk and tax records. Use when a trader says something like: 'Close out my trading day.'"
license: MIT
metadata:
  title: "Daily EOD Automated Trade Journal & Process Audit"
  group: "Workflows"
  gate: "A"
  id: "WF-016"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF16 Daily EOD Automated Trade Journal & Process Audit

## What it does

Logs every trade after the close, saves charts, grades your rules, and updates risk and tax records.

**In detail:** Collects all fills, draws the entry and exit charts, scores rule-following from 0 to 100%, records the day's risk limits, and updates the tax ledger.

## When to run it

- **Run it** daily, after the close, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[JRNL-01 Automated API Fill Ingestor & Tagger](../desk-jrnl-01-automated-api-fill-ingestor-tagger/SKILL.md).** Brings in every fill and turns it into clean journal entries.
2. **[JRNL-02 Rule-Adherence & Process Grader](../desk-jrnl-02-rule-adherence-process-grader/SKILL.md).** Grades how well you followed your plan, apart from whether you made money.
3. **[JRNL-06 Screenshot & Replay Archive Builder](../desk-jrnl-06-screenshot-replay-archive-builder/SKILL.md).** Saves a marked-up chart of every trade, so you can review by eye.
4. **[RISK-07 Independent Risk Audit Reporter](../desk-risk-07-independent-risk-audit-reporter/SKILL.md).** Writes a daily report that shows whether every limit held.
5. **[TAX-01 Continuous Trade & Cost-Basis Ledger](../desk-tax-01-continuous-trade-cost-basis-ledger/SKILL.md).** Keeps one full record of every trade, fee and transfer for tax time.

## If something goes wrong

Flag missing fills or anything that does not match the broker, and check it the next morning.

## What to give back

- Day report: result, rule score, limits held, missing fills.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
