---
name: flow-wf31-forensic-value-trap-promoter-insider-quality-screen
description: "Checks cash flow, insiders, price and short interest before you look at the chart. Use when a trader says something like: 'Is this stock healthy enough to hold?'"
license: MIT
metadata:
  title: "Forensic Value-Trap & Promoter/Insider Quality Screen"
  group: "Workflows"
  gate: "A"
  id: "WF-031"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF31 Forensic Value-Trap & Promoter/Insider Quality Screen

## What it does

Checks cash flow, insiders, price and short interest before you look at the chart.

**In detail:** Screens stocks for cash flow, new shares, groups of insider buys (Form 4) and squeeze risk before you look at a chart.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[FUND-01 Forensic Quality & Value-Trap Filter](../desk-fund-01-forensic-quality-value-trap-filter/SKILL.md).** Checks if a cheap-looking company is healthy, or cheap for a reason.
2. **[FUND-02 Insider, 13F & Buyback Flow Tracker](../desk-fund-02-insider-13f-buyback-flow-tracker/SKILL.md).** Follows real insider buying, large fund positions and company buybacks.
3. **[FUND-03 Valuation & Relative Multiples Engine](../desk-fund-03-valuation-relative-multiples-engine/SKILL.md).** Compares a company's price with its rivals and its own history.
4. **[FUND-07 Short-Interest & Squeeze Risk Analyst](../desk-fund-07-short-interest-squeeze-risk-analyst/SKILL.md).** Measures how crowded the short side is and how costly it is to stay short.
5. **[SCRN-01 Nightly Multi-Market Universe Scanner](../desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md).** Scans your markets after the close and ranks the best 15 setups.

## If something goes wrong

Reject stocks that fail the health check, or where founders have pledged more than 30% of their shares.

## What to give back

- PASS, WATCH or VETO for each stock, with the reason.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Form 4:** the US report of a trade by a company insider.
