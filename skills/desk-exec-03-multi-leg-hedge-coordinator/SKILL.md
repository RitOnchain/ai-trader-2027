---
name: desk-exec-03-multi-leg-hedge-coordinator
description: "Coordinates trades with two or more parts, so you are not left holding half. Use when a trader says something like: 'Place both legs of this trade.' 'One leg filled, now what?'"
license: MIT
metadata:
  title: "Multi-Leg & Hedge Coordinator"
  department: "Placing orders"
  gate: "R"
  id: "AG-094"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# EXEC-03 Multi-Leg & Hedge Coordinator

## The job

Coordinates trades with two or more parts, so you are not left holding half.

## When to run it

- **Run it** when a trade has two or more parts, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Matching legs, half-filled orders, spreads.

## What you need

- **From you:** the legs, the sizes, how long you will wait.
- **Tools for the full version:** IBKR API/MCP, Alpaca API/MCP, CCXT, Hyperliquid SDK, Kite/Dhan API, NautilusTrader. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Send all legs as one order where the venue allows it.
2. If one leg fills only in part, hedge the difference.
3. Unwind if a leg takes longer than your time limit.
4. Track how much direction risk is left over.

## Problems it fixes

- **Problem:** One leg of a hedge fills and the other does not.
  **Fix:** Watch both legs, and close or balance them if one is late.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Order of the legs, and why.
- What is filled and what is open.
- Leftover risk.
- Unwind plan if a leg does not fill.

## Hand over to

- [EXEC-02 Idempotent Order State Manager](../desk-exec-02-idempotent-order-state-manager/SKILL.md): Keeps your order list and the broker's list identical, with no doubles and no forgotten stops. (in [WF11 Crypto Funding Rate & Spot-Perp Basis Carry Loop](../flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop/SKILL.md))
- [EXEC-06 Human-Review & AI-Partition Router](../desk-exec-06-human-review-ai-partition-router/SKILL.md): Prepares the order and waits for you, unless you have set up a small, capped account for automation. (in [WF12 Options Defined-Risk Spread & GEX Workflow](../flow-wf12-options-defined-risk-spread-gex-workflow/SKILL.md))
- [RISK-04 Margin, Leverage & Liquidation Guard](../desk-risk-04-margin-leverage-liquidation-guard/SKILL.md): Watches margin and leverage, so one bad position cannot take the whole account. (in [WF30 Futures Contract Roll & First-Notice Avoidance](../flow-wf30-futures-contract-roll-first-notice-avoidance/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
