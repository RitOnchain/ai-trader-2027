---
name: desk-jrnl-01-automated-api-fill-ingestor-tagger
description: "Brings in every fill and turns it into clean journal entries. Use when a trader says something like: 'Log my trades for me.' 'Turn this CSV into a journal.'"
license: MIT
metadata:
  title: "Automated API Fill Ingestor & Tagger"
  department: "Journal"
  gate: "A"
  id: "AG-120"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# JRNL-01 Automated API Fill Ingestor & Tagger

## The job

Brings in every fill and turns it into clean journal entries.

## When to run it

- **Run it** daily, after the close, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Importing fills, grouping trades, tagging.

## What you need

- **From you:** broker export, CSV or screenshots.
- **Tools for the full version:** TradeZella or TraderSync or TradesViz or Edgewonk, Postgres/SQLite, Claude Code. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. After the close, collect all fills from every broker.
2. Join partial fills into whole trades.
3. Tag the kind of market, the session and the setup.
4. Ask for one line about each trade you made by hand.

## Problems it fixes

- **Problem:** You stop keeping a journal after 2 weeks because typing trades is boring.
  **Fix:** Import every fill automatically and let Claude tag it.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: trade, entry, exit, fees, result in R.
- Tags: setup, session, market type.
- Fills that do not match.
- One question for each hand-made trade.

## Hand over to

- [JRNL-02 Rule-Adherence & Process Grader](../desk-jrnl-02-rule-adherence-process-grader/SKILL.md): Grades how well you followed your plan, apart from whether you made money. (in [WF16 Daily EOD Automated Trade Journal & Process Audit](../flow-wf16-daily-eod-automated-trade-journal-process-audit/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **R:** the money you risk on a trade; a 2R win is twice what you risked.
