---
name: desk-exec-01-smart-order-passive-limit-router
description: "Chooses the order type that costs least and drafts it with the stop attached. Use when a trader says something like: 'How do I enter without overpaying?' 'Which order type should I use?'"
license: MIT
metadata:
  title: "Smart Order & Passive Limit Router"
  department: "Placing orders"
  gate: "R"
  id: "AG-092"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# EXEC-01 Smart Order & Passive Limit Router

## The job

Chooses the order type that costs least and drafts it with the stop attached.

## When to run it

- **Run it** when you have approved a trade, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Limit orders, slicing big orders, attached stops.

## What you need

- **From you:** ticker, side, size, current bid and ask.
- **Tools for the full version:** IBKR API/MCP, Alpaca API/MCP, CCXT, Hyperliquid SDK, Kite/Dhan API, NautilusTrader. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Look at the live spread before choosing the order type.
2. Use limit orders that wait in the book where that is cheaper.
3. Split big orders into smaller ones at uneven times.
4. Send the stop together with the entry.

## Problems it fixes

- **Problem:** Market orders in a thin market cost you 20 to 100 bps on every round trip.
  **Fix:** Use limit orders that wait in the book, or split large orders over time.
- **Problem:** A quick spike hits your stop on a thin crypto or weekly option market.
  **Fix:** Trigger stops on the mark price, use a wider stop with a smaller size, or use options with a known loss.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Draft ticket: type, price, size, stop.
- Expected cost.
- Smaller pieces and timing, if the order is big.
- A question asking for your yes.

## Hand over to

- [EXEC-02 Idempotent Order State Manager](../desk-exec-02-idempotent-order-state-manager/SKILL.md): Keeps your order list and the broker's list identical, with no doubles and no forgotten stops. (in [WF05 Autonomous Bounded-Partition Execution](../flow-wf05-autonomous-bounded-partition-execution/SKILL.md))
- [TAX-02 Wash-Sale & Jurisdictional Rule Monitor](../desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md): Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules. (in [WF29 India NSE/BSE SEBI-Compliant Retail Algo Loop](../flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
- **bps:** basis points; 100 bps is 1%.
