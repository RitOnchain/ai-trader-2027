---
name: l1-l2-tvl-revenue-valuation
description: "Computes crypto fundamental valuation multiples (FDV/Fees, Mcap/Revenue, Mcap/TVL, Real Yield vs Token Emissions) across L1s, L2s, DEXs, and DeFi protocols to find mispriced cash-flow compounders. Use when a trader asks: Which coin is actually cheap?"
license: MIT
effort: high
metadata:
  title: "Which coin is actually cheap?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# L1 / L2 TVL & Protocol Revenue Valuation Model

**Which coin is actually cheap?** Compares price with real fees and revenue, like a stock.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a few coins. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Compare top DeFi perp DEXs by FDV/Annualized Revenue and Fee-to-Emission ratio."
- "Which L1/L2 chains have growing TVL and real fees while trading at depressed multiples?"
- "Audit whether this protocol's revenue actually accrues to token holders (buybacks/fee-switch)."
- "Build a relative valuation comps table for AAVE, UNI, HYPE, PENDLE, and GMX."

## What you need

- Sector/peer group (e.g., Perp DEXs, Lending, L1s, L2s) or 5-15 specific protocol slugs.
- **Free data:** DefiLlama Free API (/protocols, /overview/fees, /chains), CoinGecko Free API

## Steps

1. Fetch TVL, 30d TVL change, 24h/7d/30d Fees, and Protocol Revenue from DefiLlama free API, paired with Circulating Market Cap and FDV from CoinGecko.
2. Annualize trailing 30-day Fees and Revenue (30d * 12.17) and compute P/F (Mcap/Ann_Fees), P/S (Mcap/Ann_Revenue), FDV/Revenue, and Mcap/TVL.
3. Evaluate Token Value Capture: classify each token into Tier 1 (direct fee buyback/burn or staking real-yield revenue share), Tier 2 (fee switch approved/pending), or Tier 3 (pure governance token with zero cash-flow accrual).
4. Compare Annualized Protocol Revenue against Annualized Token Incentive Emissions (Net Earnings = Revenue - Emissions). Flag protocols paying $3 in token inflation to generate $1 in fees.
5. Compute Capital Efficiency (30d Volume or Fees per $1 of TVL) and 30d Revenue Growth Momentum.
6. Rank peers from most undervalued high-accrual compounder to most overvalued inflationary token.

## What to give back

- | Protocol | Mcap | FDV | TVL (30d%) | Ann. Revenue | FDV/Rev | Net Earnings (Rev-Emiss) | Value Accrual Tier |
- Valuation Outliers: Top 2 Undervalued Cash-Flow Compounders vs Top 2 Overvalued Inflationary Peers.

## Rules

- Never extrapolate a 1-day airdrop-farming or meme-frenzy fee spike into annualized revenue; always use 30-day or 90-day smoothed averages.
- Always check FDV alongside Circulating Market Cap—a 'cheap' Mcap/Rev multiple is a trap if 80% of supply is locked and unlocking soon.
- Distinguish Gross Protocol Fees (paid to LPs/validators) from Protocol Revenue (retained by treasury/token holders).

## Example

```text
Run l1-l2-tvl-revenue-valuation comparing Hyperliquid, dYdX, GMX, Jupiter, and Drift using DefiLlama free fees/TVL endpoints and CoinGecko Mcap/FDV. Output the comps table, value-accrual tiers, and undervalued picks.
```
