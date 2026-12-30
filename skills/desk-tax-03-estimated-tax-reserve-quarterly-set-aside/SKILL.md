---
name: desk-tax-03-estimated-tax-reserve-quarterly-set-aside
description: "Estimates the tax building up, so you never spend it. Use when a trader says something like: 'How much should I save for tax?' 'When is my next tax payment?'"
license: MIT
metadata:
  title: "Estimated Tax Reserve & Quarterly Set-Aside"
  department: "Tax records"
  gate: "H"
  id: "AG-143"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# TAX-03 Estimated Tax Reserve & Quarterly Set-Aside

## The job

Estimates the tax building up, so you never spend it.

## When to run it

- **Run it** monthly, with a quarterly check, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Tax estimates, savings, payment dates.

## What you need

- **From you:** your country, profit so far, the tax rate you expect.
- **Tools for the full version:** Koinly, CoinTracker, TradeLog, Quicko or ClearTax (India), Postgres Immutable Ledger. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Each month, estimate tax on short-term, long-term and business income.
2. Suggest how much to move into a separate T-bill or fixed deposit.
3. Remind the trader of quarterly tax dates.
4. Compare the estimate with what the accountant files.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Estimate, with the sums shown.
- Amount to set aside now.
- Next payment dates to confirm.
- Transfer for you to make yourself.

## Hand over to

- [TAX-05 Expense & Trading Business Deduction Tracker](../desk-tax-05-expense-trading-business-deduction-tracker/SKILL.md): Sorts receipts for data, software and equipment into one yearly list. (in [WF25 Continuous Tax Ledger, Wash-Sale & Quarterly CA/CPA Pack](../flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack/SKILL.md))

It is the last step in [WF22 Monthly Portfolio Rebalance, Benchmark & Profit Sweep](../flow-wf22-monthly-portfolio-rebalance-benchmark-profit-sweep/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Tax rules differ by country and change every year. Name the rule and the year, and tell the trader to confirm with a licensed tax adviser.
