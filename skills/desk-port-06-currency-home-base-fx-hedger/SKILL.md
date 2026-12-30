---
name: desk-port-06-currency-home-base-fx-hedger
description: "Shows how exchange rates change your profit and net worth. Use when a trader says something like: 'How much does currency change my results?' 'What is my net worth in my own money?'"
license: MIT
metadata:
  title: "Currency & Home-Base FX Hedger"
  department: "Portfolio"
  gate: "A"
  id: "AG-118"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PORT-06 Currency & Home-Base FX Hedger

## The job

Shows how exchange rates change your profit and net worth.

## When to run it

- **Run it** monthly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Currency exposure, home-currency results.

## What you need

- **From you:** accounts by currency, and your home currency.
- **Tools for the full version:** QuantStats, PyPortfolioOpt, Riskfolio-Lib, OpenBB, Hardware Wallets or T-Bill Accounts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Show net worth in dollars and in your home currency (for example rupees).
2. Work out how much of the month's result came from currency.
3. Flag too much money in one currency.
4. Track limits on sending money abroad, such as India's LRS.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Net worth in dollars and in home currency.
- Profit from trading against profit from currency.
- Too much in one currency, if so.
- Transfer limits to check.

## Hand over to

- [SIZE-06 Multi-Currency & Margin Converter](../desk-size-06-multi-currency-margin-converter/SKILL.md): Turns every position and margin number into your home currency.
- [PORT-01 Benchmark & Alpha Attribution Engine](../desk-port-01-benchmark-alpha-attribution-engine/SKILL.md): Compares your trading, after costs and tax, with simply holding the index.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- No broker, exchange or fund is free of risk. Say what protection applies and where it stops.
