---
name: desk-port-04-tail-risk-crash-hedge-advisor
description: "Prices a few ways to protect the portfolio when protection is cheap. Use when a trader says something like: 'Should I insure against a crash?' 'What does a hedge cost?'"
license: MIT
metadata:
  title: "Tail-Risk & Crash Hedge Advisor"
  department: "Portfolio"
  gate: "H"
  id: "AG-116"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PORT-04 Tail-Risk & Crash Hedge Advisor

## The job

Prices a few ways to protect the portfolio when protection is cheap.

## When to run it

- **Run it** monthly, and when volatility is low, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Crash hedges, yearly cost, comparing choices.

## What you need

- **From you:** your portfolio, and a yearly budget for protection.
- **Tools for the full version:** QuantStats, PyPortfolioOpt, Riskfolio-Lib, OpenBB, Hardware Wallets or T-Bill Accounts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Watch option prices for times when protection is cheap.
2. Compare the portfolio in a crash with and without a hedge that costs 1 to 2% a year.
3. Compare protective puts, collars and trend following.
4. Draft the choices for the trader to decide.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Protection now: cheap, normal or dear.
- Table: hedge, yearly cost, how much it helps in a crash.
- The choice of simply holding more cash.
- Draft for you to decide.

## Hand over to

- [DERIV-02 IV Rank, Skew & Earnings-Move Pricer](../desk-deriv-02-iv-rank-skew-earnings-move-pricer/SKILL.md): Compares the move options expect with what the stock has really done. (in [WF37 Tail-Risk Hedge Pricing & Convexity Check](../flow-wf37-tail-risk-hedge-pricing-convexity-check/SKILL.md))

It is the last step in [WF33 Multi-Asset Regime Shift & Exposure Re-Scaling](../flow-wf33-multi-asset-regime-shift-exposure-re-scaling/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- No broker, exchange or fund is free of risk. Say what protection applies and where it stops.
