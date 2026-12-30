---
name: desk-exec-07-defi-dex-mev-protected-router
description: "Plans an on-chain swap with limits against bad fills and sandwich attacks. Use when a trader says something like: 'Swap this token safely.' 'Protect my swap from bots.'"
license: MIT
metadata:
  title: "DeFi, DEX & MEV-Protected Router"
  department: "Placing orders"
  gate: "H"
  id: "AG-098"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# EXEC-07 DeFi, DEX & MEV-Protected Router

## The job

Plans an on-chain swap with limits against bad fills and sandwich attacks.

## When to run it

- **Run it** on every on-chain trade, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Protected swaps, test runs, tight approvals.

## What you need

- **From you:** token, chain, amount, contract address.
- **Tools for the full version:** IBKR API/MCP, Alpaca API/MCP, CCXT, Hyperliquid SDK, Kite/Dhan API, NautilusTrader. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Simulate the swap before sending it (eth_call or Tenderly).
2. Send it through a protected route: Flashbots Protect, MEV Blocker or Jito.
3. Set a hard slippage limit and a deadline.
4. Approve only the exact amount, never unlimited.

## Problems it fixes

- **Problem:** Bots jump in front of your on-chain swap and take part of your money.
  **Fix:** Use a protected route and a tight slippage limit.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Test run result.
- Route, slippage limit and deadline.
- The exact allowance to approve.
- Checklist for you to sign in your own wallet.

## Hand over to

- [JRNL-01 Automated API Fill Ingestor & Tagger](../desk-jrnl-01-automated-api-fill-ingestor-tagger/SKILL.md): Brings in every fill and turns it into clean journal entries.
- [TAX-01 Continuous Trade & Cost-Basis Ledger](../desk-tax-01-continuous-trade-cost-basis-ledger/SKILL.md): Keeps one full record of every trade, fee and transfer for tax time.

It is the last step in [WF15 DeFi / On-Chain MEV-Protected Swap & Whale Check](../flow-wf15-defi-on-chain-mev-protected-swap-whale-check/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
- **MEV:** bots that profit by jumping in front of on-chain trades.
- **Slippage:** the gap between the price you expected and the price you got.
