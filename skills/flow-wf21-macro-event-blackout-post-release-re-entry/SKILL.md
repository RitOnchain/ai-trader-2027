---
name: flow-wf21-macro-event-blackout-post-release-re-entry
description: "Blocks new trades around big releases, reads the result, and waits for spreads to calm down. Use when a trader says something like: 'Get me through the Fed or CPI.'"
license: MIT
metadata:
  title: "Macro Event Blackout & Post-Release Re-Entry"
  group: "Workflows"
  gate: "A"
  id: "WF-021"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF21 Macro Event Blackout & Post-Release Re-Entry

## What it does

Blocks new trades around big releases, reads the result, and waits for spreads to calm down.

**In detail:** Blocks new short-term trades 15 minutes before the Fed, CPI, jobs or RBI news, reads the release, and waits for normal spreads before trading opens again.

## When to run it

- **Run it** on days with a big release, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[MAC-01 Economic Calendar & Blackout Guard](../desk-mac-01-economic-calendar-blackout-guard/SKILL.md).** Lists the big scheduled releases and gives you clear no-trade windows around them.
2. **[MAC-04 Central Bank & Policy Parser](../desk-mac-04-central-bank-policy-parser/SKILL.md).** Compares a new central bank statement with the last one, word by word, and scores the shift.
3. **[RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md).** Checks every order against hard limits before it goes out.
4. **[EXEC-05 Spread Guard & Execution TCA Logger](../desk-exec-05-spread-guard-execution-tca-logger/SKILL.md).** Stops entries while spreads are too wide, and measures what each fill really cost.
5. **[NEWS-04 Second-Order Catalyst & Sympathy Mapper](../desk-news-04-second-order-catalyst-sympathy-mapper/SKILL.md).** Looks past the headline for related stocks and slower moves after a big surprise.

## If something goes wrong

Keep the block on while spreads are more than 3 times normal.

## What to give back

- Blackout times, what changed, and the moment trading can restart.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
