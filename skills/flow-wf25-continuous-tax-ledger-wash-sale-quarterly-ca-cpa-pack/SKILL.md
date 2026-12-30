---
name: flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack
description: "Keeps a running tax record and builds a pack for your accountant each quarter. Use when a trader says something like: 'Keep my taxes ready all year.'"
license: MIT
metadata:
  title: "Continuous Tax Ledger, Wash-Sale & Quarterly CA/CPA Pack"
  group: "Workflows"
  gate: "H"
  id: "WF-025"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF25 Continuous Tax Ledger, Wash-Sale & Quarterly CA/CPA Pack

## What it does

Keeps a running tax record and builds a pack for your accountant each quarter.

**In detail:** Keeps the cost of every trade, flags US wash sales and Indian F&O and crypto rules, saves receipts and statements, and builds a quarterly pack for your accountant.

## When to run it

- **Run it** daily for the record, quarterly for the pack, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

**Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[TAX-01 Continuous Trade & Cost-Basis Ledger](../desk-tax-01-continuous-trade-cost-basis-ledger/SKILL.md).** Keeps one full record of every trade, fee and transfer for tax time.
2. **[TAX-02 Wash-Sale & Jurisdictional Rule Monitor](../desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md).** Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules.
3. **[TAX-03 Estimated Tax Reserve & Quarterly Set-Aside](../desk-tax-03-estimated-tax-reserve-quarterly-set-aside/SKILL.md).** Estimates the tax building up, so you never spend it. *The trader does this step.*
4. **[TAX-05 Expense & Trading Business Deduction Tracker](../desk-tax-05-expense-trading-business-deduction-tracker/SKILL.md).** Sorts receipts for data, software and equipment into one yearly list.
5. **[TAX-06 Audit-Trail & Regulatory Compliance Packager](../desk-tax-06-audit-trail-regulatory-compliance-packager/SKILL.md).** Keeps statements, order logs and approvals together for years.
6. **[TAX-07 Entity & Residency Tax Prep Coordinator](../desk-tax-07-entity-residency-tax-prep-coordinator/SKILL.md).** Prepares clear questions and tidy numbers for a licensed tax adviser. *The trader does this step.*

## If something goes wrong

Flag a transfer that does not match straight away, so its cost is never recorded as zero.

## What to give back

- Ledger, warnings, estimate, receipts and a question list.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Tax rules differ by country and change every year. Name the rule and the year, and tell the trader to confirm with a licensed tax adviser.

## Words used here

- **Wash sale:** a US rule: you lose the tax benefit if you buy back within 30 days.
- **F&O:** futures and options, the name used in India.
