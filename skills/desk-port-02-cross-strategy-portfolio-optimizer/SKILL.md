---
name: desk-port-02-cross-strategy-portfolio-optimizer
description: "Suggests weights that balance risk between strategies. Use when a trader says something like: 'How should I split my portfolio?' 'Balance my strategies.'"
license: MIT
metadata:
  title: "Cross-Strategy Portfolio Optimizer"
  department: "Portfolio"
  gate: "H"
  id: "AG-114"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PORT-02 Cross-Strategy Portfolio Optimizer

## The job

Suggests weights that balance risk between strategies.

## When to run it

- **Run it** monthly, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Balancing strategies, limiting swings, sharing risk.

## What you need

- **From you:** returns of each strategy, and the yearly swing you can accept.
- **Tools for the full version:** QuantStats, PyPortfolioOpt, Riskfolio-Lib, OpenBB, Hardware Wallets or T-Bill Accounts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Work out how closely the live strategies move together.
2. Work out weights that share risk evenly (risk parity or HRP).
3. Test the yearly swing against your target, for example 10 to 15%.
4. Once a month, suggest shifts for the trader to decide.

## What to give back

Start with the answer in one or two plain sentences. Then:

- How closely the strategies move together.
- Suggested weights against today's.
- Expected yearly swing.
- Moves for you to approve.

## Hand over to

- [PORT-03 Custody, Counterparty & Reserve Sweep](../desk-port-03-custody-counterparty-reserve-sweep/SKILL.md): Limits how much sits at any one broker or exchange, and plans regular withdrawals of profit. (in [WF22 Monthly Portfolio Rebalance, Benchmark & Profit Sweep](../flow-wf22-monthly-portfolio-rebalance-benchmark-profit-sweep/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- No broker, exchange or fund is free of risk. Say what protection applies and where it stops.

## Words used here

- **HRP:** a way to split money so that similar bets share one slice of risk.
