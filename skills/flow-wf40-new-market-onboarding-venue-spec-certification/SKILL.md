---
name: flow-wf40-new-market-onboarding-venue-spec-certification
description: "Collects the rules, hours, fees, keys and taxes of a new market, then starts you on paper. Use when a trader says something like: 'I want to trade a new market.'"
license: MIT
metadata:
  title: "New Market Onboarding & Venue Spec Certification"
  group: "Workflows"
  gate: "H"
  id: "WF-040"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF40 New Market Onboarding & Venue Spec Certification

## What it does

Collects the rules, hours, fees, keys and taxes of a new market, then starts you on paper.

**In detail:** Writes the fact sheet (tick, lot, fees, margin), sets the calendar in UTC, sets up keys with the fewest permissions, checks local tax rules, and requires 30 days on paper.

## When to run it

- **Run it** before you trade any new market, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

**Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[LRN-05 Market Microstructure Librarian](../desk-lrn-05-market-microstructure-librarian/SKILL.md).** Keeps one up-to-date fact sheet per market: tick, lot, margin, fees, hours and expiry.
2. **[DATA-04 Timezone & Exchange Calendar Guard](../desk-data-04-timezone-exchange-calendar-guard/SKILL.md).** Keeps times and trading hours right across markets, including holidays and clock changes.
3. **[SEC-01 API Key Vault & Permission Auditor](../desk-sec-01-api-key-vault-permission-auditor/SKILL.md).** Checks that keys are encrypted, locked to your address, and can never withdraw money. *The trader does this step.*
4. **[TAX-02 Wash-Sale & Jurisdictional Rule Monitor](../desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md).** Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules.
5. **[PAPER-01 Live-Feed Paper Runner](../desk-paper-01-live-feed-paper-runner/SKILL.md).** Runs the strategy on live prices with pretend money for 30 to 60 days.

## If something goes wrong

No real money in a new market until the fact sheet and the 30 days on paper are done.

## What to give back

- Market fact sheet and a 30-day paper plan.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Wash sale:** a US rule: you lose the tax benefit if you buy back within 30 days.
- **F&O:** futures and options, the name used in India.
