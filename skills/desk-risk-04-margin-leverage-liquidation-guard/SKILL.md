---
name: desk-risk-04-margin-leverage-liquidation-guard
description: "Watches margin and leverage, so one bad position cannot take the whole account. Use when a trader says something like: 'How close am I to liquidation?' 'Is my leverage too high?'"
license: MIT
metadata:
  title: "Margin, Leverage & Liquidation Guard"
  department: "Risk limits"
  gate: "A"
  id: "AG-109"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# RISK-04 Margin, Leverage & Liquidation Guard

## The job

Watches margin and leverage, so one bad position cannot take the whole account.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

## What it is good at

Liquidation distance, separate margin, exchange caps.

## What you need

- **From you:** positions, leverage, margin mode, exchange.
- **Tools for the full version:** Independent Risk Daemon (Python/Rust), Broker Risk Locks, Telegram Kill Switch, Redis. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Keep margin separate for each leveraged position.
2. Warn if price comes within 3 times ATR of liquidation.
3. Keep at most 25% of trading money on any one crypto exchange.
4. Cut leverage if more than 50% of the maintenance margin is used.

## Problems it fixes

- **Problem:** One bad leveraged trade wipes out the whole exchange wallet.
  **Fix:** Keep margin separate for each trade, with at most 15 to 25% of your trading money on one exchange.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: position, liquidation price, distance, status.
- Share of capital on each exchange.
- What to reduce first.

## Hand over to

- [EXEC-03 Multi-Leg & Hedge Coordinator](../desk-exec-03-multi-leg-hedge-coordinator/SKILL.md): Coordinates trades with two or more parts, so you are not left holding half. (in [WF11 Crypto Funding Rate & Spot-Perp Basis Carry Loop](../flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop/SKILL.md))
- [MAC-01 Economic Calendar & Blackout Guard](../desk-mac-01-economic-calendar-blackout-guard/SKILL.md): Lists the big scheduled releases and gives you clear no-trade windows around them. (in [WF20 Pre-Close Overnight Gap & Tail-Risk Check](../flow-wf20-pre-close-overnight-gap-tail-risk-check/SKILL.md))

It is the last step in [WF30 Futures Contract Roll & First-Notice Avoidance](../flow-wf30-futures-contract-roll-first-notice-avoidance/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Kill switch:** a tool that closes everything and stops trading.
- **ATR:** average true range, the size of a normal bar or day; used to set stops.
