---
name: flow-wf32-crypto-on-chain-token-unlock-risk-screen
description: "Checks fees, big wallets and coming unlocks before a swing trade or a bot. Use when a trader says something like: 'Is this coin risky to hold now?'"
license: MIT
metadata:
  title: "Crypto On-Chain & Token-Unlock Risk Screen"
  group: "Workflows"
  gate: "A"
  id: "WF-032"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF32 Crypto On-Chain & Token-Unlock Risk Screen

## What it does

Checks fees, big wallets and coming unlocks before a swing trade or a bot.

**In detail:** Checks fees and locked value, unlocks above 2% of supply, and large deposits to exchanges before a longer trade or a bot is allowed.

## When to run it

- **Run it** daily, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[FUND-04 On-Chain & Protocol Fundamentals Analyst](../desk-fund-04-on-chain-protocol-fundamentals-analyst/SKILL.md).** Judges a crypto project by fees, users and supply, not by hype.
2. **[FUND-05 Smart-Money & Whale Wallet Tracker](../desk-fund-05-smart-money-whale-wallet-tracker/SKILL.md).** Follows large wallets and money moving in and out of exchanges.
3. **[NEWS-05 Crypto Unlocks, Governance & Listings Watcher](../desk-news-05-crypto-unlocks-governance-listings-watcher/SKILL.md).** Watches for coin unlocks, listings, hacks and exchange maintenance.
4. **[SCRN-02 Liquidity & Tradability Gate](../desk-scrn-02-liquidity-tradability-gate/SKILL.md).** Removes anything too thin or too expensive to trade before you waste time on it.

## If something goes wrong

Pause bots that buy dips for 48 hours around a big unlock.

## What to give back

- Risk table for each coin, and bots to pause with dates.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
