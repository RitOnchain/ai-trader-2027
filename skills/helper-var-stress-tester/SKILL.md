---
name: helper-var-stress-tester
description: "Estimates how much a portfolio could lose on a bad day and in past crises. Use when a trader says something like: 'How much could I lose tomorrow?' 'What would 2008 do to my portfolio?'"
license: MIT
metadata:
  title: "VaR and Stress Tester"
  group: "Everyday helpers"
  id: "SK-123"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# VaR and Stress Tester

Estimates how much a portfolio could lose on a bad day and in past crises.

## When to use it

- "How much could I lose tomorrow?"
- "What would 2008 do to my portfolio?"

## What you need

- Positions.
- Returns history.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Compute 1-day 95/99% VaR three ways.
2. Compute CVaR.
3. Run scenarios: 2008, 2020, 2022 rates, custom shocks.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Risk table + interpretation.

## Rules

- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **VaR:** the loss you should not pass on most days, for example 95 out of 100.
- **CVaR:** the average loss on the worst days.
