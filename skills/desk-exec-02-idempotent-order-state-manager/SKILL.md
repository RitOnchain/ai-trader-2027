---
name: desk-exec-02-idempotent-order-state-manager
description: "Keeps your order list and the broker's list identical, with no doubles and no forgotten stops. Use when a trader says something like: 'Did my order go through twice?' 'Do I have orders I forgot?'"
license: MIT
metadata:
  title: "Idempotent Order State Manager"
  department: "Placing orders"
  gate: "A"
  id: "AG-093"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# EXEC-02 Idempotent Order State Manager

## The job

Keeps your order list and the broker's list identical, with no doubles and no forgotten stops.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

## What it is good at

Matching records, safe retries, exits first.

## What you need

- **From you:** open orders from the broker, and your own order log.
- **Tools for the full version:** IBKR API/MCP, Alpaca API/MCP, CCXT, Hyperliquid SDK, Kite/Dhan API, NautilusTrader. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Give every order its own unique tag.
2. Compare your list with the broker's open orders every 10 seconds.
3. Keep part of the request limit free for exits only.
4. Cancel leftover stops as soon as a position closes.

## Problems it fixes

- **Problem:** The connection drops and you don't know if the order went through, so it is sent twice.
  **Fix:** Give each order a unique tag, and check with the broker before you try again.
- **Problem:** You hit the broker's request limit just when you need to exit.
  **Fix:** Keep part of the limit free for exits only.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: order, your record, broker record, match.
- Doubles and stray stops.
- What to cancel, for your yes.

## Hand over to

- [EXEC-05 Spread Guard & Execution TCA Logger](../desk-exec-05-spread-guard-execution-tca-logger/SKILL.md): Stops entries while spreads are too wide, and measures what each fill really cost. (in [WF05 Autonomous Bounded-Partition Execution](../flow-wf05-autonomous-bounded-partition-execution/SKILL.md))
- [CMD-05 Alert & Noise Triage Router](../desk-cmd-05-alert-noise-triage-router/SKILL.md): Cuts alert noise: removes repeats, ranks what is left by urgency, and saves the small stuff for one daily digest. (in [WF06 Real-Time Kill-Switch & Panic Flatten](../flow-wf06-real-time-kill-switch-panic-flatten/SKILL.md))

It is the last step in [WF11 Crypto Funding Rate & Spot-Perp Basis Carry Loop](../flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
