---
name: desk-tax-07-entity-residency-tax-prep-coordinator
description: "Prepares clear questions and tidy numbers for a licensed tax adviser. Use when a trader says something like: 'What should I ask my accountant?' 'Prepare my tax meeting.'"
license: MIT
metadata:
  title: "Entity & Residency Tax Prep Coordinator"
  department: "Tax records"
  gate: "H"
  id: "AG-147"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# TAX-07 Entity & Residency Tax Prep Coordinator

## The job

Prepares clear questions and tidy numbers for a licensed tax adviser.

## When to run it

- **Run it** quarterly, and once a year, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Clear questions, tidy numbers, follow-up.

## What you need

- **From you:** your country, accounts abroad, totals by asset.
- **Tools for the full version:** Koinly, CoinTracker, TradeLog, Quicko or ClearTax (India), Postgres Immutable Ledger. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Add up realized results by asset and holding time.
2. Flag foreign account reports you may need (FBAR, Schedule FA, tax treaties).
3. Write a question list for a licensed adviser.
4. Track what to do after each meeting.

## What to give back

Start with the answer in one or two plain sentences. Then:

- One-page summary of gains and holding times.
- Reports you may have to file, to confirm.
- Question list.
- To-do list after the meeting.

## Hand over to

- [TAX-03 Estimated Tax Reserve & Quarterly Set-Aside](../desk-tax-03-estimated-tax-reserve-quarterly-set-aside/SKILL.md): Estimates the tax building up, so you never spend it.
- [TAX-06 Audit-Trail & Regulatory Compliance Packager](../desk-tax-06-audit-trail-regulatory-compliance-packager/SKILL.md): Keeps statements, order logs and approvals together for years.

It is the last step in [WF25 Continuous Tax Ledger, Wash-Sale & Quarterly CA/CPA Pack](../flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Tax rules differ by country and change every year. Name the rule and the year, and tell the trader to confirm with a licensed tax adviser.
