---
name: desk-paper-03-micro-live-canary-controller
description: "Moves a strategy that passed paper to 5 to 10% of its planned size, to learn the true costs. Use when a trader says something like: 'I want to try tiny real money.' 'Is my first live test going well?'"
license: MIT
metadata:
  title: "Micro-Live Canary Controller"
  department: "Paper trading"
  gate: "H"
  id: "AG-087"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PAPER-03 Micro-Live Canary Controller

## The job

Moves a strategy that passed paper to 5 to 10% of its planned size, to learn the true costs.

## When to run it

- **Run it** after paper trading passes, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

First tiny trades, real fill data, cost checks.

## What you need

- **From you:** paper results, and the amount you choose.
- **Tools for the full version:** Alpaca Paper, IBKR Paper, Freqtrade dry-run, NautilusTrader Sandbox, Docker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Set up a small separate account with a money cap, at 5 to 10% of the planned size.
2. Compare real fills with paper fills.
3. Check real fees, rebates, funding and half-filled orders.
4. Look for zero unexplained errors over 20 fills or more.

## Problems it fixes

- **Problem:** Paper fills are too kind: they fill the moment price touches your limit.
  **Fix:** Count a fill only when price trades through your limit. Then go to tiny real size (500 to 2,000 dollars) to see true fills.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Checklist before you switch it on yourself.
- Table: real fill against paper fill.
- Fees and errors over the first 20 fills.
- Verdict: stay, grow or go back.

## Hand over to

- [PAPER-04 Promotion Gate Auditor](../desk-paper-04-promotion-gate-auditor/SKILL.md): Collects the proof a strategy needs before it can go live, for you to sign. (in [WF08 Paper Soak to Chaos Drill to Micro-Live Promotion Gate](../flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Paper fills are kinder than real ones. Say so when you report results.

## Words used here

- **Funding:** a regular payment between buyers and sellers of perpetual futures.
