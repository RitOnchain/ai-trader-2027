---
name: desk-port-01-benchmark-alpha-attribution-engine
description: "Compares your trading, after costs and tax, with simply holding the index. Use when a trader says something like: 'Am I beating just buying the index?' 'Is my trading worth my time?'"
license: MIT
metadata:
  title: "Benchmark & Alpha Attribution Engine"
  department: "Portfolio"
  gate: "A"
  id: "AG-113"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PORT-01 Benchmark & Alpha Attribution Engine

## The job

Compares your trading, after costs and tax, with simply holding the index.

## When to run it

- **Run it** monthly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Fair comparison, luck against skill, honest accounting.

## What you need

- **From you:** account history, deposits and withdrawals, a benchmark.
- **Tools for the full version:** QuantStats, PyPortfolioOpt, Riskfolio-Lib, OpenBB, Hardware Wallets or T-Bill Accounts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Compare your return after fees and tax with the index.
2. Split it into what the market gave and what you added.
3. Work out the result per hour you spent.
4. Say so if you trail the index for 6 to 12 months.

## Problems it fixes

- **Problem:** You don't know if all your trading beat simply holding the index.
  **Fix:** Every month, compare your result after fees and tax with the index and with T-bills.

## What to give back

Start with the answer in one or two plain sentences. Then:

- You against the index, after costs.
- How much came from the market and how much from you.
- Result per hour you spent.
- Honest verdict.

## Hand over to

- [PORT-02 Cross-Strategy Portfolio Optimizer](../desk-port-02-cross-strategy-portfolio-optimizer/SKILL.md): Suggests weights that balance risk between strategies. (in [WF22 Monthly Portfolio Rebalance, Benchmark & Profit Sweep](../flow-wf22-monthly-portfolio-rebalance-benchmark-profit-sweep/SKILL.md))
- [EXEC-06 Human-Review & AI-Partition Router](../desk-exec-06-human-review-ai-partition-router/SKILL.md): Prepares the order and waits for you, unless you have set up a small, capped account for automation. (in [WF36 Tax-Loss Harvesting & Year-End Optimization](../flow-wf36-tax-loss-harvesting-year-end-optimization/SKILL.md))
- [PORT-07 Long-Term Compounding & Runway Planner](../desk-port-07-long-term-compounding-runway-planner/SKILL.md): Checks that your living costs are covered first, so you never trade with rent money. (in [WF39 Quarterly Deep-Dive Tearsheet & Stage Graduation](../flow-wf39-quarterly-deep-dive-tearsheet-stage-graduation/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- No broker, exchange or fund is free of risk. Say what protection applies and where it stops.
