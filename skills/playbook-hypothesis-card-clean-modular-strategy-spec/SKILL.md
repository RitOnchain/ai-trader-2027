---
name: playbook-hypothesis-card-clean-modular-strategy-spec
description: "Turns an idea card into a strategy rule sheet that is clear enough to code and easy to prove wrong. Use when a trader says something like: 'Turn this idea into a strategy spec.' 'What do I decide before coding?'"
license: MIT
metadata:
  title: "Hypothesis Card to Clean Modular Strategy Spec"
  group: "Playbooks"
  id: "PL-003"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Hypothesis Card to Clean Modular Strategy Spec

Turns an idea card into a strategy rule sheet that is clear enough to code and easy to prove wrong.

## When to run it

Before anyone writes a line of trading code. Every idea goes through this sheet first.

## Fill in all seven parts

1. **Name and market.** Idea number, exact exchange, tickers, trading hours, timeframe. Keep times in UTC.
2. **Why it could work.** Who is on the other side of this trade? Why are they forced or willing to lose to you? If there is no answer, stop here.
3. **Tried before?** Check the record of failed ideas. If this is a copy of a rejected one, say so and stop.
4. **The signal.** One exact formula with four free settings or fewer. It may use only bars that have already closed.
5. **The exits, decided before the entry.** Hard stop (as a multiple of ATR, the normal range), time stop, the event that cancels the idea, and how profits are protected.
6. **The cost to beat.** Commission, half the spread and slippage, both ways. Write the smallest gain per trade that makes this worth doing.
7. **What kills it.** The exact numbers that will reject the idea: results on unseen data, the score after counting all tries, and the result with slippage doubled.

## What to give back

- A one-page rule sheet with the seven parts
- A list of anything still vague, as questions
- One final line: **"Approve this sheet before I write any code?"**

Stop there. Hand it to the coding agent (CODE-01) only after a clear yes.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
