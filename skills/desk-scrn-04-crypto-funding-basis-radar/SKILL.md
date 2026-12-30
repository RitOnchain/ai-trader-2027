---
name: desk-scrn-04-crypto-funding-basis-radar
description: "Scans perpetual futures across exchanges for extreme funding and wide price gaps against spot. Use when a trader says something like: 'Where is crypto funding extreme?' 'Which perps are crowded?'"
license: MIT
metadata:
  title: "Crypto Funding & Basis Radar"
  department: "Finding trades"
  gate: "A"
  id: "AG-046"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SCRN-04 Crypto Funding & Basis Radar

## The job

Scans perpetual futures across exchanges for extreme funding and wide price gaps against spot.

## When to run it

- **Run it** every 15 minutes, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Funding scans, spot and futures gaps, crowding.

## What you need

- **From you:** coins and exchanges.
- **Tools for the full version:** TradingView Screener, Finviz, Chartink, OpenBB, Coinglass, Polymarket CLOB, Polars. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Check Binance, Bybit, OKX, Hyperliquid and dYdX every 15 minutes.
2. Flag yearly funding above 30% or below -20%, if there is enough liquidity.
3. Find gaps between spot and perpetual prices that could pay after fees.
4. Warn when open interest is very large for the coin's size.

## Problems it fixes

- **Problem:** You miss extreme funding rates and price gaps between crypto exchanges.
  **Fix:** Scan the main exchanges every 15 minutes.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: coin, exchange, yearly funding, gap to spot, open interest.
- Which gaps survive fees.
- Crowded trades to stay away from.

## Hand over to

- [DERIV-05 Crypto Perp Basis & Funding Arb Specialist](../desk-deriv-05-crypto-perp-basis-funding-arb-specialist/SKILL.md): Works out what is left from a funding trade after fees, and when to get out. (in [WF11 Crypto Funding Rate & Spot-Perp Basis Carry Loop](../flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Perp:** a crypto futures contract with no end date.
- **Funding:** a regular payment between buyers and sellers of perpetual futures.
- **Open interest:** how many contracts are still open.
