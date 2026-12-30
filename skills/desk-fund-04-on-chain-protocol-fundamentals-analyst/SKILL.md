---
name: desk-fund-04-on-chain-protocol-fundamentals-analyst
description: "Judges a crypto project by fees, users and supply, not by hype. Use when a trader says something like: 'Does this crypto project make real money?' 'Is this token overvalued?'"
license: MIT
metadata:
  title: "On-Chain & Protocol Fundamentals Analyst"
  department: "Company and coin research"
  gate: "A"
  id: "AG-060"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# FUND-04 On-Chain & Protocol Fundamentals Analyst

## The job

Judges a crypto project by fees, users and supply, not by hype.

## When to run it

- **Run it** daily, or for any token you ask about.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Protocol income, sticky money, supply growth.

## What you need

- **From you:** the token or protocol name.
- **Tools for the full version:** edgartools, OpenBB, Screener.in, DefiLlama, Dune, Tokenomist, dexter. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Get fees, revenue, locked value and stablecoin flows from DefiLlama.
2. Compare the full value of the coin with its revenue, and work out how much supply unlocks in 90 days.
3. Compare trading volume and fees with rivals.
4. Flag projects where money stays only for rewards, or where insiders unlock soon.

## Problems it fixes

- **Problem:** You buy a coin without checking its fees, users, unlocks and big wallets.
  **Fix:** Look at on-chain numbers together with funding and open interest.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: fees, revenue, users, locked value, rivals.
- Supply coming in the next 90 days.
- Money that is only there for rewards.
- Red flags.

## Hand over to

- [FUND-05 Smart-Money & Whale Wallet Tracker](../desk-fund-05-smart-money-whale-wallet-tracker/SKILL.md): Follows large wallets and money moving in and out of exchanges. (in [WF15 DeFi / On-Chain MEV-Protected Swap & Whale Check](../flow-wf15-defi-on-chain-mev-protected-swap-whale-check/SKILL.md), [WF32 Crypto On-Chain & Token-Unlock Risk Screen](../flow-wf32-crypto-on-chain-token-unlock-risk-screen/SKILL.md))
- [RISK-04 Margin, Leverage & Liquidation Guard](../desk-risk-04-margin-leverage-liquidation-guard/SKILL.md): Watches margin and leverage, so one bad position cannot take the whole account. (in [WF11 Crypto Funding Rate & Spot-Perp Basis Carry Loop](../flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Reports arrive late. Say how old each number is.

## Words used here

- **Funding:** a regular payment between buyers and sellers of perpetual futures.
- **Open interest:** how many contracts are still open.
