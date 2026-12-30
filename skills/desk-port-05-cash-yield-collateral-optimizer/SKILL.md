---
name: desk-port-05-cash-yield-collateral-optimizer
description: "Finds cash that earns nothing and shows where it could wait. Use when a trader says something like: 'Is my idle cash earning anything?' 'Where can my cash wait?'"
license: MIT
metadata:
  title: "Cash Yield & Collateral Optimizer"
  department: "Portfolio"
  gate: "R"
  id: "AG-117"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PORT-05 Cash Yield & Collateral Optimizer

## The job

Finds cash that earns nothing and shows where it could wait.

## When to run it

- **Run it** every two weeks, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Idle cash, T-bills, collateral rules.

## What you need

- **From you:** cash balances, your country, your broker.
- **Tools for the full version:** QuantStats, PyPortfolioOpt, Riskfolio-Lib, OpenBB, Hardware Wallets or T-Bill Accounts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Find cash that earns 0% at any broker.
2. Check the collateral rules for T-bills, LiquidBees and SGOV.
3. Work out the extra yearly interest.
4. Warn when a T-bill matures or a collateral rule changes.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: cash, earning now, could earn.
- Rules and risks of each place.
- Things maturing soon.
- An APPROVE question before any move.

## Hand over to

- [SIZE-07 Strategy Capital Budgeter](../desk-size-07-strategy-capital-budgeter/SKILL.md): Splits your capital between strategies by how much each one moves. (in [WF22 Monthly Portfolio Rebalance, Benchmark & Profit Sweep](../flow-wf22-monthly-portfolio-rebalance-benchmark-profit-sweep/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- No broker, exchange or fund is free of risk. Say what protection applies and where it stops.
