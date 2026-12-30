---
name: whale-smart-money-flow-tracker
description: "Audits on-chain whale and high-win-rate trader wallets—tracking fresh token accumulations, Hyperliquid perp positions, realized PnL quality, and separating true alpha wallets from market makers or wash traders. Use when a trader asks: Follow the smart wallets"
license: MIT
effort: high
metadata:
  title: "Follow the smart wallets"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Whale & Smart-Money Wallet Flow Tracker

**Follow the smart wallets** Separates real winners from bots and market makers.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a wallet address. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Analyze this EVM or Solana wallet's last 90 days of swaps—is it real smart money or a bot?"
- "Check what top Hyperliquid whale addresses are currently long or short."
- "Track net token accumulation across these 5 whale wallets over the past 7 days."
- "Verify whether this large transfer to Coinbase is a whale dump or internal custody shuffle."

## What you need

- Wallet address(es) (EVM 0x... or Solana base58) or Hyperliquid address, plus target chain.
- **Free data:** Etherscan/Basescan/Arbiscan Free API, Solscan/Helius Free Tier, Hyperliquid Public User State API, DexScreener API

## Steps

1. Pull recent ERC-20/SPL token transfers, DEX swaps, or Hyperliquid clearinghouseState/userFills via free public RPC/explorer endpoints.
2. Filter out non-alpha noise: exclude CEX hot wallets, MEV/sandwich bots (same-block buy+sell), market-making inventory routers, and airdrop-farming sybils.
3. Compute Wallet Alpha Score over the last 30-90 days: Realized Win Rate, Profit Factor, Median Hold Time, Average Entry Market Cap, and % of PnL coming from >1 token (eliminate lucky 1-hit lottery wallets).
4. Analyze Current Open Conviction: rank active holdings or open Hyperliquid perps by % of wallet net worth, average entry price, unrealized PnL, and liquidation price.
5. Detect Coordinated Smart-Money Cluster Buys: flag when >= 3 independent high-score wallets accumulate the same token within a 24-hour window.
6. Check CEX deposit/withdrawal intent: distinguish fresh cold-wallet-to-CEX-deposit-address transfers (sell pressure) from CEX-hot-to-cold sweeps (neutral custody).

## What to give back

- | Wallet | Chain | 90d Win Rate | Profit Factor | Median Hold | Bot/MM Risk | Alpha Grade |
- Active High-Conviction Positions Table (Token, Direction, Size USD, Avg Entry, Unrealized PnL, % of Portfolio).
- Actionable Copy-Signal Verdict & Slippage/Front-Run Risk Notes.

## Rules

- Never blindly copy-trade a wallet without checking whether it is simultaneously hedged short on a CEX or perp venue.
- Warn about copy-trading illiquid DEX tokens where the whale uses followers as exit liquidity.
- Always verify internal self-transfers vs actual DEX swaps before calling a movement a 'buy' or 'dump'.

## Example

```text
Run whale-smart-money-flow-tracker on the provided Hyperliquid address using the public Hyperliquid Info API (clearinghouseState + userFills). Audit 30d win rate, current open perp exposure, liquidation levels, and hedge risk.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
