---
name: desk-exec-06-human-review-ai-partition-router
description: "Prepares the order and waits for you, unless you have set up a small, capped account for automation. Use when a trader says something like: 'Draft this order for my approval.' 'Get this trade ready to send.'"
license: MIT
metadata:
  title: "Human-Review & AI-Partition Router"
  department: "Placing orders"
  gate: "R"
  id: "AG-097"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# EXEC-06 Human-Review & AI-Partition Router

## The job

Prepares the order and waits for you, unless you have set up a small, capped account for automation.

## When to run it

- **Run it** on every order, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Order previews, money caps, one-click approval.

## What you need

- **From you:** trade plan, account type, your list of allowed symbols.
- **Tools for the full version:** IBKR API/MCP, Alpaca API/MCP, CCXT, Hyperliquid SDK, Kite/Dhan API, NautilusTrader. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. In R mode, prepare the draft order and wait for the trader.
2. In A mode, stay inside the money cap of a separate AI account (IBKR AI Partition or Robinhood Agentic).
3. Never run by itself outside the approved list of symbols and strategies.
4. Record the mode and who approved it for every fill.

## Problems it fixes

- **Problem:** An AI agent places real orders with no human check and no money limit.
  **Fix:** Start with gate R: the agent drafts, you approve. Later, use a small capped account only.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Draft ticket: symbol, side, size, price, stop, most you can lose.
- Which mode it is in.
- An APPROVE or REJECT question.
- Log line: who approved it, and when.

## Hand over to

- [EXEC-02 Idempotent Order State Manager](../desk-exec-02-idempotent-order-state-manager/SKILL.md): Keeps your order list and the broker's list identical, with no doubles and no forgotten stops.
- [JRNL-01 Automated API Fill Ingestor & Tagger](../desk-jrnl-01-automated-api-fill-ingestor-tagger/SKILL.md): Brings in every fill and turns it into clean journal entries.

It is the last step in [WF04 Discretionary Setup Proposal to Human-Review Order](../flow-wf04-discretionary-setup-proposal-human-review-order/SKILL.md), [WF09 Pine Script Non-Repainting Build & Webhook Bridge](../flow-wf09-pine-script-non-repainting-build-webhook-bridge/SKILL.md), [WF12 Options Defined-Risk Spread & GEX Workflow](../flow-wf12-options-defined-risk-spread-gex-workflow/SKILL.md), [WF14 Prediction Market Cross-Venue & News-Lag Scanner](../flow-wf14-prediction-market-cross-venue-news-lag-scanner/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
