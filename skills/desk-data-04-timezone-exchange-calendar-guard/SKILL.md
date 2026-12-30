---
name: desk-data-04-timezone-exchange-calendar-guard
description: "Keeps times and trading hours right across markets, including holidays and clock changes. Use when a trader says something like: 'When does this market open in my time zone?' 'Are there market holidays this week?'"
license: MIT
metadata:
  title: "Timezone & Exchange Calendar Guard"
  department: "Market data"
  gate: "A"
  id: "AG-018"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# DATA-04 Timezone & Exchange Calendar Guard

## The job

Keeps times and trading hours right across markets, including holidays and clock changes.

## When to run it

- **Run it** daily, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Time zones, market calendars, clock changes.

## What you need

- **From you:** markets you trade, your time zone, any data you want checked.
- **Tools for the full version:** Databento, Polygon.io, OpenBB, CCXT, cryptofeed, DuckDB, Polars, Parquet. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Store all times in UTC.
2. Apply the right trading hours for NSE, NYSE, CME, Eurex and 24/7 crypto.
3. Keep early and late trading out of rules meant for the main session.
4. Warn about half days and holidays.

## Problems it fixes

- **Problem:** Time zones, clock changes and early or late bars get mixed into the main session.
  **Fix:** Store all times in UTC and use a proper exchange calendar.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Session table in your time zone.
- Holidays and half days ahead.
- Bars that fall outside normal hours.

## Hand over to

- [MAC-01 Economic Calendar & Blackout Guard](../desk-mac-01-economic-calendar-blackout-guard/SKILL.md): Lists the big scheduled releases and gives you clear no-trade windows around them. (in [WF01 Pre-Market Morning Desk Brief](../flow-wf01-pre-market-morning-desk-brief/SKILL.md))
- [SCRN-01 Nightly Multi-Market Universe Scanner](../desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md): Scans your markets after the close and ranks the best 15 setups. (in [WF29 India NSE/BSE SEBI-Compliant Retail Algo Loop](../flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop/SKILL.md))
- [SEC-01 API Key Vault & Permission Auditor](../desk-sec-01-api-key-vault-permission-auditor/SKILL.md): Checks that keys are encrypted, locked to your address, and can never withdraw money. (in [WF40 New Market Onboarding & Venue Spec Certification](../flow-wf40-new-market-onboarding-venue-spec-certification/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
