---
name: desk-tax-02-wash-sale-jurisdictional-rule-monitor
description: "Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules. Use when a trader says something like: 'Will this trade cause a tax problem?' 'Is this a wash sale?'"
license: MIT
metadata:
  title: "Wash-Sale & Jurisdictional Rule Monitor"
  department: "Tax records"
  gate: "A"
  id: "AG-142"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# TAX-02 Wash-Sale & Jurisdictional Rule Monitor

## The job

Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules.

## When to run it

- **Run it** daily, and before a trade, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

US and Indian trading tax rules, early warnings.

## What you need

- **From you:** your country, recent trades, the trade you plan.
- **Tools for the full version:** Koinly, CoinTracker, TradeLog, Quicko or ClearTax (India), Postgres Immutable Ledger. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Warn before you buy back a US stock you sold at a loss within 30 days.
2. Keep US futures and index options separate (Section 1256, taxed 60/40).
3. Track India F&O turnover against the audit limit.
4. Keep Indian crypto trades separate, with the 30% tax and the 1% TDS.

## Problems it fixes

- **Problem:** A busy bot breaks the US wash-sale rule or passes the Indian tax-audit limit by accident.
  **Fix:** Check tax rules before the trade and track your turnover.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Warning or clear, with the rule named.
- Dates to wait for.
- Totals against known limits.
- Question to ask your accountant.

## Hand over to

- [TAX-03 Estimated Tax Reserve & Quarterly Set-Aside](../desk-tax-03-estimated-tax-reserve-quarterly-set-aside/SKILL.md): Estimates the tax building up, so you never spend it. (in [WF25 Continuous Tax Ledger, Wash-Sale & Quarterly CA/CPA Pack](../flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack/SKILL.md))
- [PORT-01 Benchmark & Alpha Attribution Engine](../desk-port-01-benchmark-alpha-attribution-engine/SKILL.md): Compares your trading, after costs and tax, with simply holding the index. (in [WF36 Tax-Loss Harvesting & Year-End Optimization](../flow-wf36-tax-loss-harvesting-year-end-optimization/SKILL.md))
- [PAPER-01 Live-Feed Paper Runner](../desk-paper-01-live-feed-paper-runner/SKILL.md): Runs the strategy on live prices with pretend money for 30 to 60 days. (in [WF40 New Market Onboarding & Venue Spec Certification](../flow-wf40-new-market-onboarding-venue-spec-certification/SKILL.md))

It is the last step in [WF29 India NSE/BSE SEBI-Compliant Retail Algo Loop](../flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Tax rules differ by country and change every year. Name the rule and the year, and tell the trader to confirm with a licensed tax adviser.

## Words used here

- **Wash sale:** a US rule: you lose the tax benefit if you buy back within 30 days.
- **F&O:** futures and options, the name used in India.
- **TDS:** tax taken at the time of the trade in India.
