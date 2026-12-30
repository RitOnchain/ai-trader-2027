---
name: flow-wf15-defi-on-chain-mev-protected-swap-whale-check
description: "Checks the project, the big wallets and the unlocks, then plans a protected swap that you sign. Use when a trader says something like: 'Check this token and swap it safely.'"
license: MIT
metadata:
  title: "DeFi / On-Chain MEV-Protected Swap & Whale Check"
  group: "Workflows"
  gate: "H"
  id: "WF-015"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF15 DeFi / On-Chain MEV-Protected Swap & Whale Check

## What it does

Checks the project, the big wallets and the unlocks, then plans a protected swap that you sign.

**In detail:** Checks the token's income, coming unlocks and biggest holders, does a test run of the swap, then uses a protected route (Flashbots or Jito) with a tight slippage limit and an exact approval. You sign on your own device.

## When to run it

- **Run it** when you want to buy or sell a token on-chain, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[FUND-04 On-Chain & Protocol Fundamentals Analyst](../desk-fund-04-on-chain-protocol-fundamentals-analyst/SKILL.md).** Judges a crypto project by fees, users and supply, not by hype.
2. **[FUND-05 Smart-Money & Whale Wallet Tracker](../desk-fund-05-smart-money-whale-wallet-tracker/SKILL.md).** Follows large wallets and money moving in and out of exchanges.
3. **[NEWS-05 Crypto Unlocks, Governance & Listings Watcher](../desk-news-05-crypto-unlocks-governance-listings-watcher/SKILL.md).** Watches for coin unlocks, listings, hacks and exchange maintenance.
4. **[SEC-05 Hardware Wallet & DeFi Signing Hygiene](../desk-sec-05-hardware-wallet-defi-signing-hygiene/SKILL.md).** Keeps most of your crypto in cold storage and only a little in the wallet your bot uses. *The trader does this step.*
5. **[EXEC-07 DeFi, DEX & MEV-Protected Router](../desk-exec-07-defi-dex-mev-protected-router/SKILL.md).** Plans an on-chain swap with limits against bad fills and sandwich attacks. *The trader does this step.*

## If something goes wrong

Stop at once if the test run fails, the token cannot be sold again, or slippage is above your limit.

## What to give back

- GO or STOP with reasons, and a checklist to sign on your own device.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
- Never call a token safe. List what you could not check.

## Words used here

- **Slippage:** the gap between the price you expected and the price you got.
