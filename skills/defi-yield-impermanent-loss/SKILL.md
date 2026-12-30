---
name: defi-yield-impermanent-loss
description: "Models true net DeFi LP returns by pitting swap-fee APR and incentive emissions against constant-product (Uniswap v2) and concentrated-liquidity (Uniswap v3/CLMM) Impermanent Loss across price-move scenarios. Use when a trader asks: Is my LP beating holding?"
license: MIT
effort: high
metadata:
  title: "Is my LP beating holding?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# DeFi Yield & Impermanent Loss (IL) Calculator

**Is my LP beating holding?** Your fees against impermanent loss at every price move.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the pool and your range. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Calculate my true net PnL vs HODL for a +/-10% concentrated ETH/USDC LP range on Uniswap v3."
- "Screen DefiLlama yields for real-yield pools > 15% APR with low IL risk."
- "How many days of fee APR do I need to stay in range to offset a 20% price move?"
- "Compare holding 50/50 SOL/USDC vs LPing at 45% APR under +/-30% price scenarios."

## What you need

- Pool token pair, AMM type (v2 full-range vs v3 concentrated [P_min, P_max]), current fee APR, reward APR, and expected holding period.
- **Free data:** DefiLlama Yields Free API (yields.llama.fi/pools), CoinGecko Free API

## Steps

1. Separate Real Yield (organic swap fees / lending borrow interest) from Mercenary Token Emissions (apply a 50% haircut to volatile farm-token APRs).
2. Compute Standard Constant-Product IL for price ratio k = P_end / P_start: IL_v2(k) = (2 * sqrt(k) / (1 + k)) - 1.
3. For Concentrated Liquidity (Uniswap v3 / Meteora / Aerodrome CLMM) with range [P_a, P_b], value the position with V(P) = L * (2*sqrt(P) - sqrt(P_a) - P/sqrt(P_b)) inside the range, L * P * (1/sqrt(P_a) - 1/sqrt(P_b)) below it and L * (sqrt(P_b) - sqrt(P_a)) above it, then compare with holding the starting tokens across price moves (-50%, -30%, -15%, 0%, +15%, +30%, +50%), noting exact out-of-range prices where position converts 100% into the depreciating asset.
4. Compute Net LP Return vs 50/50 HODL = Earned_Fees_In_Range + IL_Loss - Gas/Rebalance_Costs.
5. Estimate In-Range Time Probability using the pair's 30-day realized annualized volatility (σ) over the holding horizon.
6. Flag Smart-Contract & Depeg Risks (protocol age, audit status, TVL depth, stablecoin peg history).

## What to give back

- | Price Move Scenario | v2 IL % | v3 Concentrated IL % | Est. Fee Earned | Net vs HODL (%) | In-Range? |
- Break-Even Daily Fee APR & Optimal Range Width Recommendation (based on 30d realized vol).
- Smart-Contract & Emission Haircut Risk Summary.

## Rules

- Never compare tight concentrated LP headline APRs (e.g., 200% APR on a +/-2% range) without modeling out-of-range stop-earning time and LVR (Loss-Versus-Rebalancing).
- Beware 'high-APR' pools whose TVL is < $1M or whose yield is 95% inflationary farm tokens trending to zero.
- Always include rebalancing gas and swap slippage costs when modeling frequent range resets.

## Example

```text
Run defi-yield-impermanent-loss for an ETH/USDC Uniswap v3 pool with range +/-12% around spot, 38% fee APR, 30-day hold, and 55% annualized ETH vol. Build the scenario table vs 50/50 HODL and compute break-even days.
```
