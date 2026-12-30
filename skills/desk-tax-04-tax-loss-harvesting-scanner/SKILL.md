---
name: desk-tax-04-tax-loss-harvesting-scanner
description: "Finds losing holdings you could sell for a tax benefit while staying inside the rules. Use when a trader says something like: 'Can I use my losses to lower my tax?' 'Find losses to harvest.'"
license: MIT
metadata:
  title: "Tax-Loss Harvesting Scanner"
  department: "Tax records"
  gate: "H"
  id: "AG-144"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# TAX-04 Tax-Loss Harvesting Scanner

## The job

Finds losing holdings you could sell for a tax benefit while staying inside the rules.

## When to run it

- **Run it** monthly, from October to December, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Finding losses, waiting rules, replacements.

## What you need

- **From you:** holdings with cost and date, and your country.
- **Tools for the full version:** Koinly, CoinTracker, TradeLog, Quicko or ClearTax (India), Postgres Immutable Ledger. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. From October to December (Q4), scan long-term holdings that are at a loss.
2. Suggest a similar fund that is not nearly identical.
3. Check the 30-day wash-sale window across all accounts.
4. Show the list to the trader and the accountant to decide.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: holding, loss, possible saving, wash-sale risk.
- Similar but not identical replacements.
- List for you and your accountant to approve.

## Hand over to

- [TAX-02 Wash-Sale & Jurisdictional Rule Monitor](../desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md): Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules. (in [WF36 Tax-Loss Harvesting & Year-End Optimization](../flow-wf36-tax-loss-harvesting-year-end-optimization/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Tax rules differ by country and change every year. Name the rule and the year, and tell the trader to confirm with a licensed tax adviser.

## Words used here

- **Wash sale:** a US rule: you lose the tax benefit if you buy back within 30 days.
