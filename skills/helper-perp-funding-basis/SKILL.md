---
name: helper-perp-funding-basis
description: "Studies funding, basis and open interest on perpetual futures to find crowded trades or carry trades. Use when a trader says something like: 'Is this coin too crowded with longs?' 'How much does funding cost me?'"
license: MIT
metadata:
  title: "Perp Funding and Basis"
  group: "Everyday helpers"
  id: "SK-109"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Perp Funding and Basis

Studies funding, basis and open interest on perpetual futures to find crowded trades or carry trades.

## When to use it

- "Is this coin too crowded with longs?"
- "How much does funding cost me?"

## What you need

- Funding history.
- OI.
- Spot and perp prices across venues.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Annualise funding; compare venues.
2. Compute basis for dated futures.
3. Flag extremes (more than 2 standard deviations).
4. Describe carry trade mechanics and risks (liquidation, venue risk).

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table + opportunities list with risks.

## Rules

- Paper/testnet only for execution.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Funding:** a regular payment between buyers and sellers of perpetual futures.
- **OI:** open interest, how many contracts are still open.
- **Perp:** a crypto futures contract with no end date.
- **Basis:** the price gap between a futures contract and the real asset.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
