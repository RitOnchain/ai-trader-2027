---
name: desk-fund-02-insider-13f-buyback-flow-tracker
description: "Follows real insider buying, large fund positions and company buybacks. Use when a trader says something like: 'Are insiders buying this stock?' 'What are the big funds adding?'"
license: MIT
metadata:
  title: "Insider, 13F & Buyback Flow Tracker"
  department: "Company and coin research"
  gate: "A"
  id: "AG-058"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# FUND-02 Insider, 13F & Buyback Flow Tracker

## The job

Follows real insider buying, large fund positions and company buybacks.

## When to run it

- **Run it** daily, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Insider filings, fund filings, buybacks.

## What you need

- **From you:** ticker or watchlist.
- **Tools for the full version:** edgartools, OpenBB, Screener.in, DefiLlama, Dune, Tokenomist, dexter. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Filter SEC Form 4 and Indian insider filings for open-market buys by top managers.
2. Leave out automatic 10b5-1 sales and option exercises.
3. Track large new positions in quarterly 13F filings.
4. Flag open share buyback windows.

## Problems it fixes

- **Problem:** You ignore what insiders, big funds and the company itself are buying.
  **Fix:** Track groups of open-market insider buys and big fund moves next to the chart.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: person, role, date, amount, open-market or not.
- Clusters of buyers.
- Fund changes last quarter, with the reporting delay.
- Buyback window.

## Hand over to

- [FUND-03 Valuation & Relative Multiples Engine](../desk-fund-03-valuation-relative-multiples-engine/SKILL.md): Compares a company's price with its rivals and its own history. (in [WF31 Forensic Value-Trap & Promoter/Insider Quality Screen](../flow-wf31-forensic-value-trap-promoter-insider-quality-screen/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Reports arrive late. Say how old each number is.

## Words used here

- **Form 4:** the US report of a trade by a company insider.
- **10b5-1:** a trading plan that insiders set up in advance.
- **13F:** a report of what big US funds hold, up to 45 days late.
