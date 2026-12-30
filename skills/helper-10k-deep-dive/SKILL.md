---
name: helper-10k-deep-dive
description: "Reads one or more full annual reports and explains the business, what changed, and the accounting red flags. Use when a trader says something like: 'Read this 10-K for me.' 'What are the risks in this annual report?'"
license: MIT
metadata:
  title: "10-K Deep Dive"
  group: "Everyday helpers"
  id: "SK-104"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# 10-K Deep Dive

Reads one or more full annual reports and explains the business, what changed, and the accounting red flags.

## When to use it

- "Read this 10-K for me."
- "What are the risks in this annual report?"

## What you need

- 10-K text (current and prior year).
- Optional 10-Qs.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Business model and revenue drivers.
2. Year-over-year changes in risk factors (new, removed, expanded).
3. MD&A: drivers of revenue, margin, cash flow.
4. Balance sheet health: liquidity, debt maturities, covenants.
5. Accounting red flags: revenue recognition changes, receivables vs sales, inventory build, one-offs.
6. Bull/bear thesis and monitoring KPIs.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Long-form markdown report + red-flag table.

## Rules

- Distinguish facts (cited) from inference.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **MD&A:** the part of a report where managers explain the results.
