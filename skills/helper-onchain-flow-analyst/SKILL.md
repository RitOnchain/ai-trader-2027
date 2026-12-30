---
name: helper-onchain-flow-analyst
description: "Explains on-chain flows: money in and out of exchanges, large wallets, stablecoin supply, funding and open interest. Use when a trader says something like: 'What are on-chain flows saying?' 'Is money leaving exchanges?'"
license: MIT
metadata:
  title: "On-Chain Flow Analyst"
  group: "Everyday helpers"
  id: "SK-108"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# On-Chain Flow Analyst

Explains on-chain flows: money in and out of exchanges, large wallets, stablecoin supply, funding and open interest.

## When to use it

- "What are on-chain flows saying?"
- "Is money leaving exchanges?"

## What you need

- Metrics/time series from on-chain or derivatives data tools.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Summarise each metric trend over 7/30 days.
2. Identify divergences between price and flows.
3. Contextualise funding/OI (crowded longs/shorts).
4. Produce regime call: accumulation, distribution, neutral.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Dashboard-style summary.

## Rules

- Two things moving together does not mean one causes the other. Say how sure you are.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Funding:** a regular payment between buyers and sellers of perpetual futures.
- **OI:** open interest, how many contracts are still open.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
