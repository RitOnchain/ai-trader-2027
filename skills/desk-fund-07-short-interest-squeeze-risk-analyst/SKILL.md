---
name: desk-fund-07-short-interest-squeeze-risk-analyst
description: "Measures how crowded the short side is and how costly it is to stay short. Use when a trader says something like: 'Could this stock squeeze?' 'Is it dangerous to short this?'"
license: MIT
metadata:
  title: "Short-Interest & Squeeze Risk Analyst"
  department: "Company and coin research"
  gate: "A"
  id: "AG-063"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# FUND-07 Short-Interest & Squeeze Risk Analyst

## The job

Measures how crowded the short side is and how costly it is to stay short.

## When to run it

- **Run it** daily, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Short interest, borrow costs, squeeze risk.

## What you need

- **From you:** ticker.
- **Tools for the full version:** edgartools, OpenBB, Screener.in, DefiLlama, Dune, Tokenomist, dexter. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Get short interest, days to cover and the borrow fee.
2. Flag high squeeze risk: more than 20% of the float sold short and a rising fee.
3. Warn against shorting small, crowded names.
4. List events that could start a squeeze.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: share of float sold short, days to cover, borrow fee.
- Squeeze risk: low, medium or high.
- Events that could start it.
- Warning if you plan to short.

## Hand over to

- [SCRN-01 Nightly Multi-Market Universe Scanner](../desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md): Scans your markets after the close and ranks the best 15 setups. (in [WF31 Forensic Value-Trap & Promoter/Insider Quality Screen](../flow-wf31-forensic-value-trap-promoter-insider-quality-screen/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Reports arrive late. Say how old each number is.

## Words used here

- **Days to cover:** how many days short sellers would need to buy back.
