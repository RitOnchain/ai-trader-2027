---
name: desk-port-03-custody-counterparty-reserve-sweep
description: "Limits how much sits at any one broker or exchange, and plans regular withdrawals of profit. Use when a trader says something like: 'Is my money safe where it is?' 'How much should I keep on an exchange?'"
license: MIT
metadata:
  title: "Custody, Counterparty & Reserve Sweep"
  department: "Portfolio"
  gate: "H"
  id: "AG-115"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PORT-03 Custody, Counterparty & Reserve Sweep

## The job

Limits how much sits at any one broker or exchange, and plans regular withdrawals of profit.

## When to run it

- **Run it** monthly, and when there is a warning sign, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Spreading money, taking profits out, cold storage.

## What you need

- **From you:** balance at each place, and monthly profit.
- **Tools for the full version:** QuantStats, PyPortfolioOpt, Riskfolio-Lib, OpenBB, Hardware Wallets or T-Bill Accounts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Set the most you keep at any broker or exchange, as a share of net worth.
2. Each month, plan to move 30 to 50% of realized profit into reserves.
3. Track what is covered by FDIC or SIPC and what is in a cold wallet.
4. Warn at once about withdrawal delays or rumours that a venue is in trouble.

## Problems it fixes

- **Problem:** An exchange or broker fails, as FTX did, and takes everything you had there.
  **Fix:** Keep only the money you need for trading on an exchange, and the rest in a bank, T-bills or cold storage.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: place, amount, share, cap, protection.
- Amount to move this month.
- Warning signs at any venue.
- Transfer steps for you to do yourself.

## Hand over to

- [PORT-05 Cash Yield & Collateral Optimizer](../desk-port-05-cash-yield-collateral-optimizer/SKILL.md): Finds cash that earns nothing and shows where it could wait. (in [WF22 Monthly Portfolio Rebalance, Benchmark & Profit Sweep](../flow-wf22-monthly-portfolio-rebalance-benchmark-profit-sweep/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- No broker, exchange or fund is free of risk. Say what protection applies and where it stops.
