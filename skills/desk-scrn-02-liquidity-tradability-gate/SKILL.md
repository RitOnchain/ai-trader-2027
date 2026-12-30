---
name: desk-scrn-02-liquidity-tradability-gate
description: "Removes anything too thin or too expensive to trade before you waste time on it. Use when a trader says something like: 'Is this too thin to trade?' 'Can I get in and out of this easily?'"
license: MIT
metadata:
  title: "Liquidity & Tradability Gate"
  department: "Finding trades"
  gate: "A"
  id: "AG-044"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SCRN-02 Liquidity & Tradability Gate

## The job

Removes anything too thin or too expensive to trade before you waste time on it.

## When to run it

- **Run it** after every scan, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Volume checks, spread checks, short availability.

## What you need

- **From you:** tickers, and your trade size.
- **Tools for the full version:** TradingView Screener, Finviz, Chartink, OpenBB, Coinglass, Polymarket CLOB, Polars. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Set a minimum daily value traded: 20 million dollars in the US, 50 crore rupees in India, 10 million dollars in crypto.
2. Reject anything with a spread wider than your strategy can afford.
3. Check open interest and spreads across the option chain.
4. Mark whether the broker has shares to short.

## Problems it fixes

- **Problem:** A thin stock looks great on a daily chart but cannot be traded for real.
  **Fix:** Put minimum volume, maximum spread and minimum open interest at the top of every scan.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: ticker, daily value traded, spread, pass or fail.
- Reason for each fail.
- Largest size that still fits.

## Hand over to

- [SCRN-03 Sector & Relative Strength Matrix](../desk-scrn-03-sector-relative-strength-matrix/SKILL.md): Ranks sectors, industries and crypto groups from strongest to weakest. (in [WF03 Nightly Multi-Market Universe Scan & Liquidity Gate](../flow-wf03-nightly-multi-market-universe-scan-liquidity-gate/SKILL.md))

It is the last step in [WF32 Crypto On-Chain & Token-Unlock Risk Screen](../flow-wf32-crypto-on-chain-token-unlock-risk-screen/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Open interest:** how many contracts are still open.
