---
name: mev-sandwich-slippage-auditor
description: "Audits on-chain DEX swaps before execution to quantify price impact, sandwich-attack vulnerability, optimal slippage tolerance, TWAP chunk sizing, and MEV-protected RPC routing. Use when a trader asks: Swap without getting robbed"
license: MIT
effort: medium
metadata:
  title: "Swap without getting robbed"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# MEV / Sandwich & Slippage Route Auditor

**Swap without getting robbed** Sets your slippage, splits the order and picks a protected route.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the token and swap size. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "I want to swap $50K into this mid-cap token on Ethereum/Solana—how do I avoid getting sandwiched?"
- "Calculate exact price impact and optimal split chunk sizes for a $100K swap into a $1.2M LP."
- "Audit my slippage settings and recommend MEV-protected routing (Flashbots, CoW Swap, Jito)."
- "Why did my last DEX swap lose 3.2% more than the quoted price?"

## What you need

- Chain (Ethereum, Base, Arbitrum, Solana), trade size USD, pool TVL/liquidity depth, token tax (if any), and current slippage setting.
- **Free data:** DefiLlama Swap Aggregator Docs, Flashbots Protect / MEV-Blocker Docs, Jupiter Public Quote API (Solana), DexScreener Pool Liquidity

## Steps

1. Compute the constant-product price impact exactly: Impact = Trade_Size / (One_Side_Pool_Reserve + Trade_Size), before the pool fee. Check: a $75,000 buy into a pool with $450,000 per side loses 14.3%. Compare it against multi-hop aggregator quotes (Jupiter on Solana, 1inch/ParaSwap/CoW Swap on EVM).
2. Assess Sandwich Attack Exposure: any public-mempool swap with slippage tolerance > 0.5% and trade size > $5,000 on Ethereum mainnet or high-MEV Solana pools is actively hunted by searchers.
3. Set slippage tolerance against the quoted output, which already includes price impact: 0.2%-0.5% below the quote (plus the exact token tax if there is one). Never add price impact on top, because that gap is what a sandwich bot takes, and never leave default 5% or 'Auto' slippage on volatile swaps.
4. Compute Optimal Split / TWAP Plan when Price Impact > 1.0%: divide order into N chunks so each chunk impacts <= 0.4% and space intervals across 3-10 minutes to allow arbitrageurs to replenish pool balance.
5. Prescribe Chain-Specific MEV Protection: Ethereum (CoW Swap intent-based batch auctions or Flashbots Protect / MEV-Blocker RPC), Solana (Jupiter Ultra/Jito MEV-protected bundles + tight slippage), L2s (sequencer-protected aggregators).

## What to give back

- | Execution Parameter | Single Market Swap | Recommended Protected / Split Plan | Savings (bps / $) |
- Step-by-Step MEV-Safe Execution Checklist (RPC/Venue, Max Slippage %, Chunk Size, Interval).

## Rules

- Never broadcast large swaps (> $10K) with > 1% slippage to the public Ethereum mempool.
- Remind users to verify aggregator contract approvals and revoke unlimited approvals on unknown routers.
- For urgent exit during a rug/crash, explicitly trade off slippage tolerance against failed-tx gas burn.

## Example

```text
Run mev-sandwich-slippage-auditor for a $75,000 buy on Ethereum mainnet into a Uniswap v2 pool with $900,000 total liquidity ($450K per side). Compute price impact, sandwich risk, optimal TWAP chunks, and MEV-protected routing.
```
