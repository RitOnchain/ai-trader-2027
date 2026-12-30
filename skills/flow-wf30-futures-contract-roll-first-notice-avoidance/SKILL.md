---
name: flow-wf30-futures-contract-roll-first-notice-avoidance
description: "Warns you a week before first notice day, compares contracts, and drafts the roll. Use when a trader says something like: 'Roll my futures in time.'"
license: MIT
metadata:
  title: "Futures Contract Roll & First-Notice Avoidance"
  group: "Workflows"
  gate: "R"
  id: "WF-030"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF30 Futures Contract Roll & First-Notice Avoidance

## What it does

Warns you a week before first notice day, compares contracts, and drafts the roll.

**In detail:** Warns 7 days before First Notice Day on CME and MCX contracts, compares trading in this month and next month, and prepares the roll for your approval.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[DERIV-06 Futures Roll & Term-Structure Analyst](../desk-deriv-06-futures-roll-term-structure-analyst/SKILL.md).** Tells you when to move to the next futures contract and what it costs. *Stop here for a clear yes.*
2. **[DATA-03 Corporate Action & Roll Normalizer](../desk-data-03-corporate-action-roll-normalizer/SKILL.md).** Fixes price history for splits, dividends and futures rolls, and stamps company numbers with the date they became public.
3. **[EXEC-03 Multi-Leg & Hedge Coordinator](../desk-exec-03-multi-leg-hedge-coordinator/SKILL.md).** Coordinates trades with two or more parts, so you are not left holding half. *Stop here for a clear yes.*
4. **[RISK-04 Margin, Leverage & Liquidation Guard](../desk-risk-04-margin-leverage-liquidation-guard/SKILL.md).** Watches margin and leverage, so one bad position cannot take the whole account.

## If something goes wrong

If the contract ends in delivery and has not been rolled 48 hours before First Notice Day, close it.

## What to give back

- Dates, cost of the roll, and a draft ticket waiting for your yes.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **First Notice Day:** the day a futures holder can be asked to take delivery.
