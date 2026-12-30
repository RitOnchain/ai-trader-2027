---
name: flow-wf22-monthly-portfolio-rebalance-benchmark-profit-sweep
description: "Compares you with the index, suggests new weights, and plans how much profit to move somewhere safer. Use when a trader says something like: 'Rebalance my portfolio this month.'"
license: MIT
metadata:
  title: "Monthly Portfolio Rebalance, Benchmark & Profit Sweep"
  group: "Workflows"
  gate: "H"
  id: "WF-022"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF22 Monthly Portfolio Rebalance, Benchmark & Profit Sweep

## What it does

Compares you with the index, suggests new weights, and plans how much profit to move somewhere safer.

**In detail:** Compares your result after costs with SPY, Nifty or Bitcoin and with T-bills, updates the weights, and plans to move 30 to 50% of realized profit and the tax money to a safer place.

## When to run it

- **Run it** on the 1st of each month, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

**Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[PORT-01 Benchmark & Alpha Attribution Engine](../desk-port-01-benchmark-alpha-attribution-engine/SKILL.md).** Compares your trading, after costs and tax, with simply holding the index.
2. **[PORT-02 Cross-Strategy Portfolio Optimizer](../desk-port-02-cross-strategy-portfolio-optimizer/SKILL.md).** Suggests weights that balance risk between strategies. *The trader does this step.*
3. **[PORT-03 Custody, Counterparty & Reserve Sweep](../desk-port-03-custody-counterparty-reserve-sweep/SKILL.md).** Limits how much sits at any one broker or exchange, and plans regular withdrawals of profit. *The trader does this step.*
4. **[PORT-05 Cash Yield & Collateral Optimizer](../desk-port-05-cash-yield-collateral-optimizer/SKILL.md).** Finds cash that earns nothing and shows where it could wait. *Stop here for a clear yes.*
5. **[SIZE-07 Strategy Capital Budgeter](../desk-size-07-strategy-capital-budgeter/SKILL.md).** Splits your capital between strategies by how much each one moves. *The trader does this step.*
6. **[TAX-03 Estimated Tax Reserve & Quarterly Set-Aside](../desk-tax-03-estimated-tax-reserve-quarterly-set-aside/SKILL.md).** Estimates the tax building up, so you never spend it. *The trader does this step.*

## If something goes wrong

Do not move profit out while the account is below its highest point.

## What to give back

- Monthly page: you against the index, new weights, amount to move yourself.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
