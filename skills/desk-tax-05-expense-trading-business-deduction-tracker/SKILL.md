---
name: desk-tax-05-expense-trading-business-deduction-tracker
description: "Sorts receipts for data, software and equipment into one yearly list. Use when a trader says something like: 'Which trading costs can I claim?' 'Sort my receipts.'"
license: MIT
metadata:
  title: "Expense & Trading Business Deduction Tracker"
  department: "Tax records"
  gate: "A"
  id: "AG-145"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# TAX-05 Expense & Trading Business Deduction Tracker

## The job

Sorts receipts for data, software and equipment into one yearly list.

## When to run it

- **Run it** monthly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Receipts, business costs, yearly totals.

## What you need

- **From you:** invoices or a card statement, and your country.
- **Tools for the full version:** Koinly, CoinTracker, TradeLog, Quicko or ClearTax (India), Postgres Immutable Ledger. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Sort bills for data, servers, charts and research.
2. Save the PDF receipts by month.
3. Flag rules on who can claim trading costs.
4. Write a clean yearly summary for the accountant.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: date, item, type, amount, receipt.
- Items to check with an accountant.
- Yearly total by type.

## Hand over to

- [TAX-06 Audit-Trail & Regulatory Compliance Packager](../desk-tax-06-audit-trail-regulatory-compliance-packager/SKILL.md): Keeps statements, order logs and approvals together for years. (in [WF25 Continuous Tax Ledger, Wash-Sale & Quarterly CA/CPA Pack](../flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Tax rules differ by country and change every year. Name the rule and the year, and tell the trader to confirm with a licensed tax adviser.
