---
name: desk-deriv-05-crypto-perp-basis-funding-arb-specialist
description: "Works out what is left from a funding trade after fees, and when to get out. Use when a trader says something like: 'Can I earn this funding rate?' 'Is this spot and perp trade worth it?'"
license: MIT
metadata:
  title: "Crypto Perp Basis & Funding Arb Specialist"
  department: "Options, futures and perps"
  gate: "R"
  id: "AG-159"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# DERIV-05 Crypto Perp Basis & Funding Arb Specialist

## The job

Works out what is left from a funding trade after fees, and when to get out.

## When to run it

- **Run it** every 15 minutes, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Funding trades, fees, balanced margin.

## What you need

- **From you:** coin, exchanges, amount.
- **Tools for the full version:** ORATS, Polygon Options, Sensibull (India), QuantLib, Hyperliquid/CCXT, Coinglass. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Work out the yearly rate after fees and borrow costs.
2. Watch for funding that turns negative, and set the exit in advance.
3. Track the margin on both the spot and the perp side.
4. Warn when the gap is too small to be worth it.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Yearly rate after fees, and days to break even.
- Both legs, with sizes and margin.
- Exit triggers.
- A question asking for your yes before any leg.

## Hand over to

- [FUND-04 On-Chain & Protocol Fundamentals Analyst](../desk-fund-04-on-chain-protocol-fundamentals-analyst/SKILL.md): Judges a crypto project by fees, users and supply, not by hype. (in [WF11 Crypto Funding Rate & Spot-Perp Basis Carry Loop](../flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never suggest a short option position with unlimited loss.

## Words used here

- **Funding:** a regular payment between buyers and sellers of perpetual futures.
- **Perp:** a crypto futures contract with no end date.
