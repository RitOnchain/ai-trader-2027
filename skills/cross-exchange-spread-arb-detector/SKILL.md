---
name: cross-exchange-spread-arb-detector
description: "Detects executable cross-exchange spot-spot, spot-perp, and perp-perp price dislocations net of taker fees, withdrawal fees, transfer latency, and orderbook slippage. Use when a trader asks: Is this price gap real?"
license: MIT
effort: medium
metadata:
  title: "Is this price gap real?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Cross-Exchange Spot/Perp Spread & Arb Detector

**Is this price gap real?** Checks if a gap between exchanges survives fees and depth.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: coins and trade size. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan BTC, ETH, SOL, and top 20 alts for cross-exchange price spreads > 20 bps."
- "Check if this 0.8% spread between Binance and Kraken is actually executable after orderbook depth and fees."
- "Monitor perp-to-perp basis dislocations between Hyperliquid and Binance Futures."
- "Verify whether wallet deposits/withdrawals are open before attempting spot arb."

## What you need

- Symbol list, exchange list (Binance, Bybit, OKX, Kraken, Hyperliquid), target trade size USD, and user fee tiers.
- **Free data:** Binance Public API, Bybit V5 API, OKX Public API, Kraken Public API, Hyperliquid API

## Steps

1. Fetch synchronized top-of-book (best bid/ask) and top-10 L2 depth snapshots across all selected venues in parallel.
2. Compute Volume-Weighted Execution Price (VWAP_Buy on cheapest venue, VWAP_Sell on richest venue) for the exact target USD trade size—never use last-traded price.
3. Compute Gross Spread (bps) = ((VWAP_Sell - VWAP_Buy) / VWAP_Buy) * 10000.
4. Subtract all explicit frictions: Venue A Taker Fee + Venue B Taker Fee + On-Chain Withdrawal/Gas Fee (for spot transfers) + Margin/Borrow Cost (for perp-perp arb).
5. Check Trap Diagnostics: verify deposit/withdrawal wallet status on both exchanges (spot gaps above 1% often exist because withdrawals are suspended or the chain is congested).
6. For Perp-Perp Convergence Arb (no transfer needed): verify funding rate differential won't eat the spread while waiting for basis convergence.

## What to give back

- | Asset | Buy Venue (VWAP) | Sell Venue (VWAP) | Gross Spread (bps) | Total Friction (bps) | Net Profit (bps / $) | Wallet Status |
- Executable Verdict & Convergence Risk Notes.

## Rules

- Never execute spot-transfer arb without first confirming BOTH withdrawal on Venue A and deposit on Venue B are enabled on the exact same network.
- Use L2 orderbook depth VWAP, never ticker 'last price'—thin books wipe out apparent spreads instantly.
- Account for leg-risk (price moving during transfer confirmation time) unless holding pre-positioned inventory on both venues.

## Example

```text
Run cross-exchange-spread-arb-detector across Binance, Bybit, OKX, and Hyperliquid for BTC, ETH, SOL, ARB, and SUI at $25,000 trade size. Compute L2 VWAP spreads net of taker fees and flag any perp-perp convergence trades.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
