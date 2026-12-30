---
name: desk-paper-04-promotion-gate-auditor
description: "Collects the proof a strategy needs before it can go live, for you to sign. Use when a trader says something like: 'Is my strategy ready to go live?' 'Build my go-live checklist.'"
license: MIT
metadata:
  title: "Promotion Gate Auditor"
  department: "Paper trading"
  gate: "H"
  id: "AG-088"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PAPER-04 Promotion Gate Auditor

## The job

Collects the proof a strategy needs before it can go live, for you to sign.

## When to run it

- **Run it** when you want to go live, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Collecting proof, sign-off, planning the way back.

## What you need

- **From you:** paper report, test reports, risk settings.
- **Tools for the full version:** Alpaca Paper, IBKR Paper, Freqtrade dry-run, NautilusTrader Sandbox, Docker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Check the number of trades, a match rate of at least 98%, and slippage inside the budget.
2. Confirm that the kill switch and key safety rules are on.
3. Show the trader a one-page go-live file.
4. Record the trader's own approval before anything goes live.

## Problems it fixes

- **Problem:** You go live because you "feel ready" after 3 winning trades.
  **Fix:** Sign a checklist: enough trades, signals at least 98% the same, slippage inside the budget, no unexplained errors.

## What to give back

Start with the answer in one or two plain sentences. Then:

- One-page file: trades, match rate, slippage, errors.
- Safety switches checked.
- What is NOT READY.
- Line for your signature and date.

## Hand over to

- [CMD-04 Playbook & SKILL.md Compiler](../desk-cmd-04-playbook-skill-md-compiler/SKILL.md): Turns a strategy or routine that already works into a clean skill file Claude can follow every time. (in [WF08 Paper Soak to Chaos Drill to Micro-Live Promotion Gate](../flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Paper fills are kinder than real ones. Say so when you report results.

## Words used here

- **Slippage:** the gap between the price you expected and the price you got.
- **Kill switch:** a tool that closes everything and stops trading.
