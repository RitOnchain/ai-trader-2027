---
name: flow-wf03-nightly-multi-market-universe-scan-liquidity-gate
description: "Cleans today's data after the close, drops thin names, ranks strength, and leaves you a short list for tomorrow. Use when a trader says something like: 'Scan the market for tomorrow.'"
license: MIT
metadata:
  title: "Nightly Multi-Market Universe Scan & Liquidity Gate"
  group: "Workflows"
  gate: "A"
  id: "WF-003"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF03 Nightly Multi-Market Universe Scan & Liquidity Gate

## What it does

Cleans today's data after the close, drops thin names, ranks strength, and leaves you a short list for tomorrow.

**In detail:** Updates the local price history, fixes splits and futures rolls, removes names that are hard to trade, ranks sector strength, and saves the short list for the next day.

## When to run it

- **Run it** daily, after the close, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[DATA-02 Historical Lakehouse Builder](../desk-data-02-historical-lakehouse-builder/SKILL.md).** Stores clean price history on your own computer, so tests are fast and repeatable.
2. **[DATA-03 Corporate Action & Roll Normalizer](../desk-data-03-corporate-action-roll-normalizer/SKILL.md).** Fixes price history for splits, dividends and futures rolls, and stamps company numbers with the date they became public.
3. **[SCRN-01 Nightly Multi-Market Universe Scanner](../desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md).** Scans your markets after the close and ranks the best 15 setups.
4. **[SCRN-02 Liquidity & Tradability Gate](../desk-scrn-02-liquidity-tradability-gate/SKILL.md).** Removes anything too thin or too expensive to trade before you waste time on it.
5. **[SCRN-03 Sector & Relative Strength Matrix](../desk-scrn-03-sector-relative-strength-matrix/SKILL.md).** Ranks sectors, industries and crypto groups from strongest to weakest.
6. **[TECH-03 Objective Key-Level & VWAP Mapper](../desk-tech-03-objective-key-level-vwap-mapper/SKILL.md).** Marks levels that the market itself made, not hand-drawn lines.

## If something goes wrong

If a download fails, try again with longer waits. If it still fails, use the last clean copy and say so.

## What to give back

- Short list of up to 15 names with levels, and a note of what was filtered out.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
