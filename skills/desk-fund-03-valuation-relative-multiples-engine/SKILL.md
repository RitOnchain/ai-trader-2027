---
name: desk-fund-03-valuation-relative-multiples-engine
description: "Compares a company's price with its rivals and its own history. Use when a trader says something like: 'Is this stock expensive?' 'What growth is priced in?'"
license: MIT
metadata:
  title: "Valuation & Relative Multiples Engine"
  department: "Company and coin research"
  gate: "A"
  id: "AG-059"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# FUND-03 Valuation & Relative Multiples Engine

## The job

Compares a company's price with its rivals and its own history.

## When to run it

- **Run it** when you plan to hold for days or weeks, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Comparing rivals, price history, working backwards from price.

## What you need

- **From you:** ticker, and three to five rivals.
- **Tools for the full version:** edgartools, OpenBB, Screener.in, DefiLlama, Dune, Tokenomist, dexter. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Build a table of rivals.
2. Work out how much growth today's price already assumes.
3. Flag prices far outside the company's own 5-year range.
4. Sum up the bull and bear case in 5 bullets.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: company, EV/EBITDA, EV/Sales, price to free cash flow.
- The growth today's price already assumes.
- Bull and bear case in five bullets.

## Hand over to

- [FUND-07 Short-Interest & Squeeze Risk Analyst](../desk-fund-07-short-interest-squeeze-risk-analyst/SKILL.md): Measures how crowded the short side is and how costly it is to stay short. (in [WF31 Forensic Value-Trap & Promoter/Insider Quality Screen](../flow-wf31-forensic-value-trap-promoter-insider-quality-screen/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Reports arrive late. Say how old each number is.

## Words used here

- **EBITDA:** profit before interest, tax and write-downs.
