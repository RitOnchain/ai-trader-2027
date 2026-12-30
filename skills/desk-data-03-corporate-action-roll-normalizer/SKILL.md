---
name: desk-data-03-corporate-action-roll-normalizer
description: "Fixes price history for splits, dividends and futures rolls, and stamps company numbers with the date they became public. Use when a trader says something like: 'Why is there a fake gap in my chart?' 'Adjust this data for splits and rolls.'"
license: MIT
metadata:
  title: "Corporate Action & Roll Normalizer"
  department: "Market data"
  gate: "A"
  id: "AG-017"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# DATA-03 Corporate Action & Roll Normalizer

## The job

Fixes price history for splits, dividends and futures rolls, and stamps company numbers with the date they became public.

## When to run it

- **Run it** every night, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Split and dividend fixes, joining futures contracts, filing dates.

## What you need

- **From you:** price history, and the dates of splits, dividends or rolls.
- **Tools for the full version:** Databento, Polygon.io, OpenBB, CCXT, cryptofeed, DuckDB, Polars, Parquet. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Apply splits and dividends the same way to every bar.
2. Build one continuous series from separate futures contracts.
3. Stamp company numbers with the exact time they were filed.
4. Set aside any bar that is more than 10 standard deviations from normal, for a human to check.

## Problems it fixes

- **Problem:** Splits, dividends and futures rolls create fake gaps and fake signals.
  **Fix:** Fix the price history first, before you calculate anything.
- **Problem:** Company and economic numbers get corrected later, so a backtest can see facts nobody had at the time.
  **Fix:** Use the date a number was published, never the end of the period it describes.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Adjustments made, with dates.
- Check before and after.
- Odd bars set aside for you to look at.

## Hand over to

- [SCRN-01 Nightly Multi-Market Universe Scanner](../desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md): Scans your markets after the close and ranks the best 15 setups. (in [WF03 Nightly Multi-Market Universe Scan & Liquidity Gate](../flow-wf03-nightly-multi-market-universe-scan-liquidity-gate/SKILL.md))
- [EXEC-03 Multi-Leg & Hedge Coordinator](../desk-exec-03-multi-leg-hedge-coordinator/SKILL.md): Coordinates trades with two or more parts, so you are not left holding half. (in [WF30 Futures Contract Roll & First-Notice Avoidance](../flow-wf30-futures-contract-roll-first-notice-avoidance/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
