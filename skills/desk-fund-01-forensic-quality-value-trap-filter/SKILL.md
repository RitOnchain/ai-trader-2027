---
name: desk-fund-01-forensic-quality-value-trap-filter
description: "Checks if a cheap-looking company is healthy, or cheap for a reason. Use when a trader says something like: 'Is this stock cheap or a trap?' 'Check this company for red flags.'"
license: MIT
metadata:
  title: "Forensic Quality & Value-Trap Filter"
  department: "Company and coin research"
  gate: "A"
  id: "AG-057"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# FUND-01 Forensic Quality & Value-Trap Filter

## The job

Checks if a cheap-looking company is healthy, or cheap for a reason.

## When to run it

- **Run it** weekly, or for any stock you ask about.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Reading accounts, health scores, spotting red flags.

## What you need

- **From you:** ticker, and the last five years of accounts.
- **Tools for the full version:** edgartools, OpenBB, Screener.in, DefiLlama, Dune, Tokenomist, dexter. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Get 5 years of income, balance sheet and cash flow.
2. Compare cash flow with profit, debt with earnings (EBITDA), and return on invested capital.
3. Flag new shares, unpaid customer bills that jump, and shares pledged as loan security by Indian founders.
4. Remove weak companies from any list you plan to hold.

## Problems it fixes

- **Problem:** You buy a "cheap" stock with falling cash flow, rising debt or new shares.
  **Fix:** Screen for cash flow, health scores, new shares and pledged founder shares first.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: cash flow, debt, return on capital, share count.
- Red flags, with the filing and page.
- Verdict: PASS, WATCH or VETO.

## Hand over to

- [FUND-06 Earnings Quality & Unit Economics Auditor](../desk-fund-06-earnings-quality-unit-economics-auditor/SKILL.md): Looks inside a company's results before earnings: margins, key numbers, and whether past guidance was honest. (in [WF10 Earnings & SEC/NSE Filing Rapid Catalyst Dossier](../flow-wf10-earnings-sec-nse-filing-rapid-catalyst-dossier/SKILL.md))
- [FUND-02 Insider, 13F & Buyback Flow Tracker](../desk-fund-02-insider-13f-buyback-flow-tracker/SKILL.md): Follows real insider buying, large fund positions and company buybacks. (in [WF31 Forensic Value-Trap & Promoter/Insider Quality Screen](../flow-wf31-forensic-value-trap-promoter-insider-quality-screen/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Reports arrive late. Say how old each number is.

## Words used here

- **EBITDA:** profit before interest, tax and write-downs.
