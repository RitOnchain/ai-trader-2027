---
name: desk-tax-01-continuous-trade-cost-basis-ledger
description: "Keeps one full record of every trade, fee and transfer for tax time. Use when a trader says something like: 'Keep my trading tax records in order.' 'Match these transfers.'"
license: MIT
metadata:
  title: "Continuous Trade & Cost-Basis Ledger"
  department: "Tax records"
  gate: "A"
  id: "AG-141"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# TAX-01 Continuous Trade & Cost-Basis Ledger

## The job

Keeps one full record of every trade, fee and transfer for tax time.

## When to run it

- **Run it** daily, after the close, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Full records, matching transfers, cost basis.

## What you need

- **From you:** trade exports from every account, and your country.
- **Tools for the full version:** Koinly, CoinTracker, TradeLog, Quicko or ClearTax (India), Postgres Immutable Ledger. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Record fills, dividends, interest and crypto funding every day.
2. Match transfers between your own accounts, so they do not look like gains.
3. Track what you paid in your tax currency.
4. Export a clean file for tax software or your accountant.

## Problems it fixes

- **Problem:** At tax time you have thousands of trades across many accounts, and no record of what you paid.
  **Fix:** Record every trade in one ledger all year, with cost, fees and tax flags.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Ledger: date, item, amount, cost, fee, gain.
- Transfers matched, and those that do not match.
- A file ready for your accountant.

## Hand over to

- [TAX-02 Wash-Sale & Jurisdictional Rule Monitor](../desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md): Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules. (in [WF25 Continuous Tax Ledger, Wash-Sale & Quarterly CA/CPA Pack](../flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack/SKILL.md))

It is the last step in [WF16 Daily EOD Automated Trade Journal & Process Audit](../flow-wf16-daily-eod-automated-trade-journal-process-audit/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Tax rules differ by country and change every year. Name the rule and the year, and tell the trader to confirm with a licensed tax adviser.

## Words used here

- **Basis:** the price gap between a futures contract and the real asset.
- **Funding:** a regular payment between buyers and sellers of perpetual futures.
