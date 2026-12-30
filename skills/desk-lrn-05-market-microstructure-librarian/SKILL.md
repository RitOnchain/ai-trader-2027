---
name: desk-lrn-05-market-microstructure-librarian
description: "Keeps one up-to-date fact sheet per market: tick, lot, margin, fees, hours and expiry. Use when a trader says something like: 'What are the tick size, lot size and fees here?' 'Explain this contract.'"
license: MIT
metadata:
  title: "Market Microstructure Librarian"
  department: "Learning"
  gate: "A"
  id: "AG-012"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# LRN-05 Market Microstructure Librarian

## The job

Keeps one up-to-date fact sheet per market: tick, lot, margin, fees, hours and expiry.

## When to run it

- **Run it** monthly, and when a rule changes, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Contract facts, fee tables, settlement rules.

## What you need

- **From you:** the exchange or contract, your broker and fee tier.
- **Tools for the full version:** Obsidian, Claude Code, SSRN/arXiv, QuantStats, TradingView Bar Replay. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** New to this? Read the short setup guides first: [setup guides for traders](https://quants.md/learn/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Write down tick size, lot size and margin for each venue.
2. Track fee tiers and maker or taker rebates.
3. Update expiry dates and rule changes.
4. Share the fact sheet with the sizing, backtest and order agents.

## Problems it fixes

- **Problem:** Every market has its own tick, lot, margin, settlement and funding rules, and it is easy to mix them up.
  **Fix:** Keep one fact sheet per market that the strategy and sizing agents read by themselves.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Fact sheet: tick, lot, margin, fees, hours, expiry, settlement.
- Official source and date checked for each line.
- What changed since last time.

## Hand over to

- [DATA-04 Timezone & Exchange Calendar Guard](../desk-data-04-timezone-exchange-calendar-guard/SKILL.md): Keeps times and trading hours right across markets, including holidays and clock changes. (in [WF40 New Market Onboarding & Venue Spec Certification](../flow-wf40-new-market-onboarding-venue-spec-certification/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Most day traders lose money. Never rush anyone towards real money.

## Words used here

- **Funding:** a regular payment between buyers and sellers of perpetual futures.
