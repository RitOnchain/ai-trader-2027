---
name: desk-mac-04-central-bank-policy-parser
description: "Compares a new central bank statement with the last one, word by word, and scores the shift. Use when a trader says something like: 'What did the Fed change in its statement?' 'Was that hawkish or dovish?'"
license: MIT
metadata:
  title: "Central Bank & Policy Parser"
  department: "Economy and calendar"
  gate: "A"
  id: "AG-025"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MAC-04 Central Bank & Policy Parser

## The job

Compares a new central bank statement with the last one, word by word, and scores the shift.

## When to run it

- **Run it** when a central bank publishes, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Comparing texts, scoring tone, reading rate expectations.

## What you need

- **From you:** both statements, or the bank and the date.
- **Tools for the full version:** FRED or ALFRED, OpenBB, TradingEconomics, ForexFactory, Python HMM. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Compare the new text with the last one, word for word.
2. Score the shift and list the key phrases that changed.
3. Compare the tone with what SOFR and Fed Funds futures expect.
4. Sum up what it may mean for rates and currencies in 10 lines.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Words added and removed.
- Tone score: more hawkish (higher rates) or more dovish (lower rates).
- What rate futures priced before and after.
- Ten-line summary.

## Hand over to

- [RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md): Checks every order against hard limits before it goes out. (in [WF21 Macro Event Blackout & Post-Release Re-Entry](../flow-wf21-macro-event-blackout-post-release-re-entry/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Check every event time against the official source, in the trader's own time zone.

## Words used here

- **HMM:** a model that sorts days into hidden market types.
