---
name: desk-tax-06-audit-trail-regulatory-compliance-packager
description: "Keeps statements, order logs and approvals together for years. Use when a trader says something like: 'Get my records ready for an audit.' 'What statements am I missing?'"
license: MIT
metadata:
  title: "Audit-Trail & Regulatory Compliance Packager"
  department: "Tax records"
  gate: "A"
  id: "AG-146"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# TAX-06 Audit-Trail & Regulatory Compliance Packager

## The job

Keeps statements, order logs and approvals together for years.

## When to run it

- **Run it** monthly, with a yearly pack, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Statements, approvals, long-term storage.

## What you need

- **From you:** monthly statements, and order logs.
- **Tools for the full version:** Koinly, CoinTracker, TradeLog, Quicko or ClearTax (India), Postgres Immutable Ledger. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Download monthly broker statements, contract notes and tax forms (1099, AIS).
2. Save order IDs, approval times and order logs.
3. Check that your records match the broker's (100%).
4. Keep an encrypted copy somewhere else for 7 years or more.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Checklist by month: have it or missing.
- Your records against the broker's: match or not.
- Where it is stored, and for how long.

## Hand over to

- [TAX-07 Entity & Residency Tax Prep Coordinator](../desk-tax-07-entity-residency-tax-prep-coordinator/SKILL.md): Prepares clear questions and tidy numbers for a licensed tax adviser. (in [WF25 Continuous Tax Ledger, Wash-Sale & Quarterly CA/CPA Pack](../flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Tax rules differ by country and change every year. Name the rule and the year, and tell the trader to confirm with a licensed tax adviser.
