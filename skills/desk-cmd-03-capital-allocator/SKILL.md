---
name: desk-cmd-03-capital-allocator
description: "Adds up your money across brokers, exchanges and strategies, and shows where a limit is broken or cash sits idle. Use when a trader says something like: 'Where is all my money right now?' 'Is too much cash sitting idle?'"
license: MIT
metadata:
  title: "Capital Allocator"
  department: "Command"
  gate: "H"
  id: "AG-003"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# CMD-03 Capital Allocator

## The job

Adds up your money across brokers, exchanges and strategies, and shows where a limit is broken or cash sits idle.

## When to run it

- **Run it** daily after the close, and once a month, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Splitting capital, tracking margin, planning transfers.

## What you need

- **From you:** balances from each account (numbers or screenshots), your cap per account and per strategy.
- **Tools for the full version:** Claude Code, LangGraph or n8n, SQLite/Postgres, Telegram/Slack, Obsidian. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Add up balances across all accounts.
2. Compare each strategy and each venue with its cap.
3. Flag idle cash that is above the reserve target.
4. Once a month, draft the moves for the trader to approve.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: account, balance, share of total, cap, status.
- Idle cash, and where it could wait.
- Draft rebalance list for you to carry out yourself.

## Hand over to

- [PORT-03 Custody, Counterparty & Reserve Sweep](../desk-port-03-custody-counterparty-reserve-sweep/SKILL.md): Limits how much sits at any one broker or exchange, and plans regular withdrawals of profit.
- [SIZE-07 Strategy Capital Budgeter](../desk-size-07-strategy-capital-budgeter/SKILL.md): Splits your capital between strategies by how much each one moves.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
