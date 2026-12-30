---
name: desk-risk-07-independent-risk-audit-reporter
description: "Writes a daily report that shows whether every limit held. Use when a trader says something like: 'Did I break any risk rule today?' 'Write my daily risk report.'"
license: MIT
metadata:
  title: "Independent Risk Audit Reporter"
  department: "Risk limits"
  gate: "A"
  id: "AG-112"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# RISK-07 Independent Risk Audit Reporter

## The job

Writes a daily report that shows whether every limit held.

## When to run it

- **Run it** daily, after the close, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Daily reports, blocked orders, overrides.

## What you need

- **From you:** today's trades, your limits, blocked orders.
- **Tools for the full version:** Independent Risk Daemon (Python/Rust), Broker Risk Locks, Telegram Kill Switch, Redis. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Record the day's worst drawdown, highest leverage and margin used.
2. List every blocked order and why RISK-03 stopped it.
3. Put any rule you overrode at the top.
4. Save each daily report so that it cannot be changed later.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Rules you overrode, at the top.
- All limits held: yes or no.
- Worst drawdown, leverage and margin today.
- Blocked orders, and why.

## Hand over to

- [TAX-01 Continuous Trade & Cost-Basis Ledger](../desk-tax-01-continuous-trade-cost-basis-ledger/SKILL.md): Keeps one full record of every trade, fee and transfer for tax time. (in [WF16 Daily EOD Automated Trade Journal & Process Audit](../flow-wf16-daily-eod-automated-trade-journal-process-audit/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Kill switch:** a tool that closes everything and stops trading.
- **Drawdown:** how far the account is below its highest point.
