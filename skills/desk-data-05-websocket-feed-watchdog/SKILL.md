---
name: desk-data-05-websocket-feed-watchdog
description: "Watches live price feeds and raises a flag when they freeze, skip or slow down. Use when a trader says something like: 'Is my live feed frozen?' 'Why is this price not moving?'"
license: MIT
metadata:
  title: "WebSocket & Feed Watchdog"
  department: "Market data"
  gate: "A"
  id: "AG-019"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# DATA-05 WebSocket & Feed Watchdog

## The job

Watches live price feeds and raises a flag when they freeze, skip or slow down.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Spotting dead feeds, missed ticks and slow links.

## What you need

- **From you:** feed name, last tick times or a log, the longest gap you accept.
- **Tools for the full version:** Databento, Polygon.io, OpenBB, CCXT, cryptofeed, DuckDB, Polars, Parquet. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Check that prices are fresh every 1 to 5 seconds.
2. Reconnect by itself, waiting a little longer after each try.
3. Raise a STALE flag that pauses new entries when there is a gap.
4. Keep a log of uptime and delays.

## Problems it fixes

- **Problem:** A live feed freezes without warning and the bot trades on a price that is 10 minutes old.
  **Fix:** Watch the feed all the time and block orders when prices are stale.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Feed status: LIVE, SLOW or STALE.
- Last good tick and its age.
- What to pause until it recovers.
- Uptime today.

## Hand over to

- [SEC-01 API Key Vault & Permission Auditor](../desk-sec-01-api-key-vault-permission-auditor/SKILL.md): Checks that keys are encrypted, locked to your address, and can never withdraw money. (in [WF02 Pre-Session Auth, Broker Health & Readiness Gate](../flow-wf02-pre-session-auth-broker-health-readiness-gate/SKILL.md))
- [SIZE-01 Fixed-Fractional & Volatility-Target Sizer](../desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md): Works out exact size from your account, your stop, and the share you are willing to lose. (in [WF05 Autonomous Bounded-Partition Execution](../flow-wf05-autonomous-bounded-partition-execution/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
