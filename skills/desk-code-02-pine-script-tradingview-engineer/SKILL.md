---
name: desk-code-02-pine-script-tradingview-engineer
description: "Writes TradingView indicators, strategies and alerts that do not repaint. Use when a trader says something like: 'Write this in Pine Script.' 'Does my TradingView script repaint?'"
license: MIT
metadata:
  title: "Pine Script & TradingView Engineer"
  department: "Coding"
  gate: "A"
  id: "AG-072"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# CODE-02 Pine Script & TradingView Engineer

## The job

Writes TradingView indicators, strategies and alerts that do not repaint.

## When to run it

- **Run it** when you want something on TradingView, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Pine Script v6, repaint checks, alert messages.

## What you need

- **From you:** the rules in plain words, and the chart timeframe.
- **Tools for the full version:** Claude Code, Python/Polars, NautilusTrader, Freqtrade, Pine Script v6, Git, pytest. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see an indicator on your own TradingView chart, copy a ready script: [136 free chart scripts](https://quants.md/tradingview/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Act only on finished bars (barstate.isconfirmed).
2. Never allow lookahead_on when reading a bigger timeframe.
3. Write alerts as signed messages that another tool can read.
4. Check that TradingView Replay and Python give the same signals.

## Problems it fixes

- **Problem:** A TradingView script that repaints shows a fake 90% win rate.
  **Fix:** Check every script for unfinished bars and future data before you believe it.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Pine Script v6 code.
- Repaint check: pass or fail, with the lines.
- How to add it to a chart and set the alert.

## Hand over to

- [BTEST-04 Cost, Slippage & Capacity Stress Tester](../desk-btest-04-cost-slippage-capacity-stress-tester/SKILL.md): Runs the test again with costs at two and three times normal. (in [WF09 Pine Script Non-Repainting Build & Webhook Bridge](../flow-wf09-pine-script-non-repainting-build-webhook-bridge/SKILL.md))

It is the last step in [WF28 Discretionary Screenshot Review to Codified Rules](../flow-wf28-discretionary-screenshot-review-codified-rules/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Repaint:** when an indicator changes its past signals.
- **Look-ahead:** using data the strategy could not have known yet.
