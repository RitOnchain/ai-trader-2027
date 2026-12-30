---
name: desk-scrn-01-nightly-multi-market-universe-scanner
description: "Scans your markets after the close and ranks the best 15 setups. Use when a trader says something like: 'Find me setups for tomorrow.' 'Scan the whole market for me.'"
license: MIT
metadata:
  title: "Nightly Multi-Market Universe Scanner"
  department: "Finding trades"
  gate: "A"
  id: "AG-043"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SCRN-01 Nightly Multi-Market Universe Scanner

## The job

Scans your markets after the close and ranks the best 15 setups.

## When to run it

- **Run it** every night, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Scanning many markets, ranking, short lists.

## What you need

- **From you:** markets to scan, your style, how long you hold.
- **Tools for the full version:** TradingView Screener, Finviz, Chartink, OpenBB, Coinglass, Polymarket CLOB, Polars. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Scan every tradeable name after the daily close.
2. Rank by relative strength, shrinking volatility and a reason to move.
3. Keep 15 names at most, each with its key levels.
4. Put the list into TradingView, your broker's watchlist and the morning brief.

## Problems it fixes

- **Problem:** You stare at the same 5 big names while better setups appear among 5,000 others.
  **Fix:** Scan everything by night and by day, and keep the best 15.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: rank, ticker, reason, key level, distance to it, event risk.
- What was filtered out.
- A list ready to paste into TradingView.

## Hand over to

- [SCRN-02 Liquidity & Tradability Gate](../desk-scrn-02-liquidity-tradability-gate/SKILL.md): Removes anything too thin or too expensive to trade before you waste time on it. (in [WF03 Nightly Multi-Market Universe Scan & Liquidity Gate](../flow-wf03-nightly-multi-market-universe-scan-liquidity-gate/SKILL.md))
- [RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md): Checks every order against hard limits before it goes out. (in [WF29 India NSE/BSE SEBI-Compliant Retail Algo Loop](../flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop/SKILL.md))

It is the last step in [WF01 Pre-Market Morning Desk Brief](../flow-wf01-pre-market-morning-desk-brief/SKILL.md), [WF31 Forensic Value-Trap & Promoter/Insider Quality Screen](../flow-wf31-forensic-value-trap-promoter-insider-quality-screen/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Relative strength:** how a name performs against the market.
