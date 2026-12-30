---
name: helper-crypto-token-due-diligence
description: "Checks a crypto token before you buy: supply, unlocks, big holders, liquidity, contract risk and story. Use when a trader says something like: 'Should I worry about this token?' 'Research this coin for me.'"
license: MIT
metadata:
  title: "Crypto Token Due Diligence"
  group: "Everyday helpers"
  id: "SK-107"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Crypto Token Due Diligence

Checks a crypto token before you buy: supply, unlocks, big holders, liquidity, contract risk and story.

## When to use it

- "Should I worry about this token?"
- "Research this coin for me."

## What you need

- Token name/contract/chain.
- Tools: explorer, DexScreener, DefiLlama, CoinGecko MCPs.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Supply: circulating, total, FDV, unlock schedule.
2. Holder concentration and team/VC wallets.
3. Liquidity depth on DEX/CEX; volume quality.
4. Contract checks: verified, mint/blacklist functions, proxy/upgradeability, honeypot checks.
5. Protocol fundamentals: TVL, fees, revenue.
6. Narrative and catalysts; red flags.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Scorecard (0-10 per area) + red flags.

## Rules

- Never call a token 'safe'; list unknowns.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **MCP:** the standard way to plug a tool or data source into Claude.
- **FDV:** a coin's value if every token already existed.
- **CEX and DEX:** a company-run crypto exchange, and one that runs on-chain.
- **TVL:** total value locked, the money sitting in a crypto protocol.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
