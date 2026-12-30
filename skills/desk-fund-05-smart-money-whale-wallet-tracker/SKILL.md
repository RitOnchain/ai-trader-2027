---
name: desk-fund-05-smart-money-whale-wallet-tracker
description: "Follows large wallets and money moving in and out of exchanges. Use when a trader says something like: 'What are the whales doing?' 'Is money moving to exchanges?'"
license: MIT
metadata:
  title: "Smart-Money & Whale Wallet Tracker"
  department: "Company and coin research"
  gate: "A"
  id: "AG-061"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# FUND-05 Smart-Money & Whale Wallet Tracker

## The job

Follows large wallets and money moving in and out of exchanges.

## When to run it

- **Run it** every hour, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Grouping wallets, exchange flows, removing false alarms.

## What you need

- **From you:** the coin, and a wallet data source.
- **Tools for the full version:** edgartools, OpenBB, Screener.in, DefiLlama, Dune, Tokenomist, dexter. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Track money in and out of exchanges for BTC, ETH, SOL and other large coins.
2. Alert when a fund or a foundation sends a large amount to an exchange.
3. Watch new stablecoins being created or removed.
4. Ignore transfers between an exchange's own wallets.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: time, wallet type, amount, direction.
- Net flow into or out of exchanges.
- Moves ignored as internal.
- What it may mean, and how sure we are.

## Hand over to

- [NEWS-05 Crypto Unlocks, Governance & Listings Watcher](../desk-news-05-crypto-unlocks-governance-listings-watcher/SKILL.md): Watches for coin unlocks, listings, hacks and exchange maintenance. (in [WF15 DeFi / On-Chain MEV-Protected Swap & Whale Check](../flow-wf15-defi-on-chain-mev-protected-swap-whale-check/SKILL.md), [WF32 Crypto On-Chain & Token-Unlock Risk Screen](../flow-wf32-crypto-on-chain-token-unlock-risk-screen/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Reports arrive late. Say how old each number is.
