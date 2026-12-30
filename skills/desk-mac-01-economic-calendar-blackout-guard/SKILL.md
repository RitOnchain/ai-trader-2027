---
name: desk-mac-01-economic-calendar-blackout-guard
description: "Lists the big scheduled releases and gives you clear no-trade windows around them. Use when a trader says something like: 'Any big news today?' 'When should I stay out of the market?'"
license: MIT
metadata:
  title: "Economic Calendar & Blackout Guard"
  department: "Economy and calendar"
  gate: "A"
  id: "AG-022"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MAC-01 Economic Calendar & Blackout Guard

## The job

Lists the big scheduled releases and gives you clear no-trade windows around them.

## When to run it

- **Run it** daily at 07:00, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Event calendars, ranking importance, countdown alerts.

## What you need

- **From you:** markets you trade, your time zone, the date.
- **Tools for the full version:** FRED or ALFRED, OpenBB, TradingEconomics, ForexFactory, Python HMM. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Get the week's economic and expiry calendars.
2. Mark the biggest releases, with the exact time in UTC and in your time zone.
3. Send the no-trade windows to the risk and order agents.
4. Warn the trader 30 minutes before each one.

## Problems it fixes

- **Problem:** A scheduled release such as the Fed, CPI or jobs data hits you by surprise.
  **Fix:** Keep an event calendar that cuts size or closes short-term trades before the big ones.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: time, event, country, impact, forecast, last.
- No-trade windows in your local time.
- Open positions that run into an event.

## Hand over to

- [MAC-02 Volatility & Regime Classifier](../desk-mac-02-volatility-regime-classifier/SKILL.md): Labels each market as trending, ranging, stressed or quiet, and says how much size fits. (in [WF01 Pre-Market Morning Desk Brief](../flow-wf01-pre-market-morning-desk-brief/SKILL.md))
- [DERIV-06 Futures Roll & Term-Structure Analyst](../desk-deriv-06-futures-roll-term-structure-analyst/SKILL.md): Tells you when to move to the next futures contract and what it costs. (in [WF20 Pre-Close Overnight Gap & Tail-Risk Check](../flow-wf20-pre-close-overnight-gap-tail-risk-check/SKILL.md))
- [MAC-04 Central Bank & Policy Parser](../desk-mac-04-central-bank-policy-parser/SKILL.md): Compares a new central bank statement with the last one, word by word, and scores the shift. (in [WF21 Macro Event Blackout & Post-Release Re-Entry](../flow-wf21-macro-event-blackout-post-release-re-entry/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Check every event time against the official source, in the trader's own time zone.

## Words used here

- **HMM:** a model that sorts days into hidden market types.
