---
name: desk-exec-04-pre-session-auth-broker-health-probe
description: "Checks logins, connection and margin before the session starts. Use when a trader says something like: 'Is my broker connected?' 'Check my accounts before the open.'"
license: MIT
metadata:
  title: "Pre-Session Auth & Broker Health Probe"
  department: "Placing orders"
  gate: "A"
  id: "AG-095"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# EXEC-04 Pre-Session Auth & Broker Health Probe

## The job

Checks logins, connection and margin before the session starts.

## When to run it

- **Run it** 30 minutes before the session, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Login checks, connection tests, morning readiness.

## What you need

- **From you:** which brokers you use, and your session time.
- **Tools for the full version:** IBKR API/MCP, Alpaca API/MCP, CCXT, Hyperliquid SDK, Kite/Dhan API, NautilusTrader. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** To see what connects Claude to the broker you already use, find it on this list: [brokers and platforms that work with Claude](https://quants.md/brokers/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Check the daily broker login (for example Zerodha, Dhan or IBKR) 30 minutes before the open.
2. Check that your internet address matches the one registered with the broker.
3. Read the account balance at each venue as a safe test.
4. Send an urgent alert if any venue fails.

## Problems it fixes

- **Problem:** The broker logs you out or goes down, and the bot stops without telling you.
  **Fix:** Check logins every morning before the open, and send an alert at once if one fails.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: broker, logged in, connection, margin, ready.
- What to fix before the open.
- Venues you should not trade today.

## Hand over to

- [DATA-05 WebSocket & Feed Watchdog](../desk-data-05-websocket-feed-watchdog/SKILL.md): Watches live price feeds and raises a flag when they freeze, skip or slow down. (in [WF02 Pre-Session Auth, Broker Health & Readiness Gate](../flow-wf02-pre-session-auth-broker-health-readiness-gate/SKILL.md))
- [DATA-04 Timezone & Exchange Calendar Guard](../desk-data-04-timezone-exchange-calendar-guard/SKILL.md): Keeps times and trading hours right across markets, including holidays and clock changes. (in [WF29 India NSE/BSE SEBI-Compliant Retail Algo Loop](../flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
