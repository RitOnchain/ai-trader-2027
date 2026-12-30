---
name: helper-macro-regime-detector
description: "Says which economic phase we are in, using growth, inflation, money supply and risk appetite from free data. Use when a trader says something like: 'What phase is the economy in?' 'Is this a risk-on market?'"
license: MIT
metadata:
  title: "Macro Regime Detector"
  group: "Everyday helpers"
  id: "SK-111"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Macro Regime Detector

Says which economic phase we are in, using growth, inflation, money supply and risk appetite from free data.

## When to use it

- "What phase is the economy in?"
- "Is this a risk-on market?"

## What you need

- FRED series (CPI, PMI proxies, unemployment, yields, credit spreads).
- Asset prices.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Compute trends and z-scores of growth and inflation proxies.
2. Classify into quadrant.
3. Check yield curve, credit spreads, dollar.
4. Map regime to historically favoured assets with caveats.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Regime card + supporting chart code.

## Rules

- Historical mappings are tendencies, not rules.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **Z-score:** how far a value is from its normal level.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
