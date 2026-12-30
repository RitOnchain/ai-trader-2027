---
name: flow-wf05-autonomous-bounded-partition-execution
description: "Lets a strategy you already approved trade inside a separate account with a fixed money cap. Use when a trader says something like: 'Run my approved bot inside a small capped account.'"
license: MIT
metadata:
  title: "Autonomous Bounded-Partition Execution"
  group: "Workflows"
  gate: "A"
  id: "WF-005"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF05 Autonomous Bounded-Partition Execution

## What it does

Lets a strategy you already approved trade inside a separate account with a fixed money cap.

**In detail:** Only a strategy you already approved, only inside a separate capped account (for example IBKR AI Partition, Robinhood Agentic or a subaccount), with limit orders and a unique tag on each order.

## When to run it

- **Run it** when an approved bot sends a signal, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[DATA-05 WebSocket & Feed Watchdog](../desk-data-05-websocket-feed-watchdog/SKILL.md).** Watches live price feeds and raises a flag when they freeze, skip or slow down.
2. **[SIZE-01 Fixed-Fractional & Volatility-Target Sizer](../desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md).** Works out exact size from your account, your stop, and the share you are willing to lose.
3. **[SIZE-03 Equity-Curve Drawdown Throttler](../desk-size-03-equity-curve-drawdown-throttler/SKILL.md).** Cuts your size step by step as the account falls, and stops at 15% down.
4. **[RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md).** Checks every order against hard limits before it goes out.
5. **[EXEC-01 Smart Order & Passive Limit Router](../desk-exec-01-smart-order-passive-limit-router/SKILL.md).** Chooses the order type that costs least and drafts it with the stop attached. *Stop here for a clear yes.*
6. **[EXEC-02 Idempotent Order State Manager](../desk-exec-02-idempotent-order-state-manager/SKILL.md).** Keeps your order list and the broker's list identical, with no doubles and no forgotten stops.
7. **[EXEC-05 Spread Guard & Execution TCA Logger](../desk-exec-05-spread-guard-execution-tca-logger/SKILL.md).** Stops entries while spreads are too wide, and measures what each fill really cost.

## If something goes wrong

If prices are stale, the spread jumps, or the broker says "too many requests" (error 429), cancel the entry. Exits always go first.

## What to give back

- Trade log with every check and every fill, plus any entry that was stopped.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
