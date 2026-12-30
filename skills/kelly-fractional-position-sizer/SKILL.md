---
name: kelly-fractional-position-sizer
description: "Calculates exact share/contract/coin position sizes using volatility-adjusted fixed-fractional risk, Quarter/Half-Kelly optimal growth fractions, and hard leverage/margin caps. Use when a trader asks: How much should I buy?"
license: MIT
effort: medium
metadata:
  title: "How much should I buy?"
  category: "Risk & journal"
  markets: "Stocks, Crypto, Futures, Forex, Options, Polymarket"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Kelly & Fractional Position Sizing Calculator

**How much should I buy?** Your exact size from account, entry and stop.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: account size, entry and stop. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Size this BTC long on a $50,000 account risking 1.0% with entry $94,200 and stop $91,800."
- "Calculate Full Kelly, Half Kelly, and Quarter Kelly from my 52% win rate and 1.8R payoff ratio."
- "How many ES or MES futures contracts can I trade with a 14-point stop risking $500?"
- "Size 3 correlated setups together so my combined portfolio risk stays under 2.5%."

## What you need

- Account equity ($), max risk per trade (%), entry price, stop-loss price, contract multiplier / leverage limit, and optional historical win rate (p) & payoff ratio (b).
- **Free data:** User Account Equity & Setup Parameters, Historical Strategy Win-Rate/R-Multiple

## Steps

1. Compute Exact Stop Distance (including estimated slippage + round-trip fees): Effective_Risk_Per_Unit = |Entry - Stop| + Slippage_Buffer + Fees_Per_Unit.
2. Compute Fixed-Fractional Size: Units = (Account_Equity * Risk_Pct) / Effective_Risk_Per_Unit, rounded strictly DOWN to exchange lot step / integer futures contracts.
3. If historical edge (p, b) is provided, compute Full Kelly f* = p - ((1 - p) / b), then prescribe Practical Fractional Kelly (0.25x Kelly for discretionary/crypto; max 0.50x Kelly for thoroughly OOS-validated quant systems)—never Full Kelly.
4. Check Margin, Leverage, and Concentration Caps: cap single-position notional at user's max leverage (e.g., <= 3x crypto, <= 25% equity NLV) and verify Liquidation Price sits strictly far beyond Stop-Loss (min 3x stop distance away).
5. If sizing N positions together with average correlation r, give each one Total_Risk_Budget / sqrt(N + N*(N-1)*r). Check: three positions at r = 0.8 with a 2.5% total budget get 0.90% each. Dividing by sqrt(N) alone is not enough: three correlated trades would still carry about 1.6x the planned risk.

## What to give back

- | Sizing Method | Risk % | Risk ($) | Exact Units / Contracts | Notional ($) | Effective Leverage | Liq vs Stop Buffer |
- Step-by-Step Sizing Formula Verification & Multi-Position Correlation Adjustment.

## Rules

- NEVER recommend Full Kelly (1.0x f*)—parameter estimation error makes Full Kelly over-betting very likely to go through deep drawdowns.
- Always round futures contracts and options lots strictly DOWN (floor, never ceil).
- Include fee and slippage buffer in stop distance; tight scalp stops lose 15-30% extra to taker fees if omitted.

## Example

```text
Run kelly-fractional-position-sizer for a $75,000 account with a strategy averaging 48% win rate and 2.1R payoff. Compute Full/Half/Quarter Kelly, then size a SOLUSDT long entering at $185.50 with hard stop at $178.20 (0.1% round-trip fee + 0.15% slippage).
```
