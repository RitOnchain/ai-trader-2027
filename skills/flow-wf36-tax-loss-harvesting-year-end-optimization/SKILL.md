---
name: flow-wf36-tax-loss-harvesting-year-end-optimization
description: "Looks for losing positions you could sell for tax, and checks the waiting rules. Use when a trader says something like: 'Find losses I can use for tax.'"
license: MIT
metadata:
  title: "Tax-Loss Harvesting & Year-End Optimization"
  group: "Workflows"
  gate: "H"
  id: "WF-036"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF36 Tax-Loss Harvesting & Year-End Optimization

## What it does

Looks for losing positions you could sell for tax, and checks the waiting rules.

**In detail:** Finds taxable losses, checks the 30-day wash-sale window across all accounts, and suggests similar funds for you and your accountant to approve.

## When to run it

- **Run it** monthly, from October to December, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

**Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[TAX-04 Tax-Loss Harvesting Scanner](../desk-tax-04-tax-loss-harvesting-scanner/SKILL.md).** Finds losing holdings you could sell for a tax benefit while staying inside the rules. *The trader does this step.*
2. **[TAX-02 Wash-Sale & Jurisdictional Rule Monitor](../desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md).** Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules.
3. **[PORT-01 Benchmark & Alpha Attribution Engine](../desk-port-01-benchmark-alpha-attribution-engine/SKILL.md).** Compares your trading, after costs and tax, with simply holding the index.
4. **[EXEC-06 Human-Review & AI-Partition Router](../desk-exec-06-human-review-ai-partition-router/SKILL.md).** Prepares the order and waits for you, unless you have set up a small, capped account for automation. *Stop here for a clear yes.*

## If something goes wrong

Skip it if the spread and fees cost more than the tax you would save.

## What to give back

- A list for you and your accountant, with replacements.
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
