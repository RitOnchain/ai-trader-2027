---
name: flow-wf01-pre-market-morning-desk-brief
description: "Gets you one page before the open: overnight moves, news times, the kind of market, key option levels and up to 15 setups. Use when a trader says something like: 'Run my morning brief.'"
license: MIT
metadata:
  title: "Pre-Market Morning Desk Brief"
  group: "Workflows"
  gate: "A"
  id: "WF-001"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF01 Pre-Market Morning Desk Brief

## What it does

Gets you one page before the open: overnight moves, news times, the kind of market, key option levels and up to 15 setups.

**In detail:** The brief fits on one page: overnight moves, no-trade windows around the biggest releases, the volatility label, option gamma levels, and the top 15 setups.

## When to run it

- **Run it** daily, 45 minutes before the open, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[CMD-01 Desk Orchestrator](../desk-cmd-01-desk-orchestrator/SKILL.md).** Turns your weekly plan and the market calendar into a short, ordered list of jobs for the day.
2. **[DATA-04 Timezone & Exchange Calendar Guard](../desk-data-04-timezone-exchange-calendar-guard/SKILL.md).** Keeps times and trading hours right across markets, including holidays and clock changes.
3. **[MAC-01 Economic Calendar & Blackout Guard](../desk-mac-01-economic-calendar-blackout-guard/SKILL.md).** Lists the big scheduled releases and gives you clear no-trade windows around them.
4. **[MAC-02 Volatility & Regime Classifier](../desk-mac-02-volatility-regime-classifier/SKILL.md).** Labels each market as trending, ranging, stressed or quiet, and says how much size fits.
5. **[MAC-03 Cross-Asset Lead-Lag Monitor](../desk-mac-03-cross-asset-lead-lag-monitor/SKILL.md).** Checks the dollar, bond yields, yen, oil, gold and Bitcoin for moves that could reach your market.
6. **[MAC-05 Global Session Handover Brief](../desk-mac-05-global-session-handover-brief/SKILL.md).** Sums up the sessions before yours in one minute of reading.
7. **[DERIV-01 Dealer Gamma (GEX) & Positioning Analyst](../desk-deriv-01-dealer-gamma-gex-positioning-analyst/SKILL.md).** Reads where options dealers may calm the price down or push it along.
8. **[SCRN-01 Nightly Multi-Market Universe Scanner](../desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md).** Scans your markets after the close and ranks the best 15 setups.

## If something goes wrong

If a data source fails, mark that part as missing and use the last saved levels, with their date.

## What to give back

- One page: today in three lines, no-trade windows, market label, key levels, setup list.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
