---
name: perp-funding-basis-arbitrage
description: "Scans perpetual funding rates and quarterly futures basis across Binance, Bybit, OKX, and Hyperliquid to rank delta-neutral cash-and-carry and cross-venue funding arbitrage yields. Use when a trader asks: Is this funding trade worth it?"
license: MIT
effort: high
metadata:
  title: "Is this funding trade worth it?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Perpetual Funding Rate & Basis Arbitrage Scanner

**Is this funding trade worth it?** Ranks funding trades after fees, with the time to break even.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: nothing, or your coins. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Find the highest risk-adjusted delta-neutral funding rate trades on Binance and Hyperliquid right now."
- "Calculate net APR after taker fees for a spot-long / perp-short carry on SOL."
- "Scan cross-exchange funding rate spreads where Hyperliquid pays > 30% APR vs Binance."
- "How many 8-hour funding intervals does it take to break even on entry/exit fees?"

## What you need

- Target exchanges (Binance, Bybit, OKX, Hyperliquid) and minimum 24h perp volume floor (default >= $25M USD).
- User's fee tier (maker/taker bps) and max leverage cap (default <= 2x on perp leg).
- **Free data:** Binance Futures Public API (/fapi/v1/premiumIndex), Bybit V5 Public Tickers, Hyperliquid Info API, OKX Public API

## Steps

1. Fetch current and 7-day/30-day average funding rates plus mark-vs-index basis across Binance, Bybit, OKX, and Hyperliquid public endpoints.
2. Annualize funding cleanly accounting for interval cadence : APR = rate * (24 / interval_hours) * 365. Read each contract's real interval from the exchange first: Hyperliquid is 1h, and many Binance, Bybit and OKX contracts are 4h or 1h rather than 8h.
3. Compute Net Carry APR = Annualized_Funding - (RoundTrip_Fees_Pct * (365 / Expected_Hold_Days)) - Estimated_Borrow_Cost (if shorting spot).
4. Calculate Break-Even Funding Periods = Total_RoundTrip_Entry_Exit_Bps / Current_Interval_Funding_Bps. Reject setups requiring > 10 intervals to break even unless 30d mean funding confirms persistence.
5. Audit Liquidation Buffer on the short-perp leg: compute the exact upside price move % that triggers margin call at 1x, 2x, and 3x leverage.
6. Rank top 10 opportunities by Net APR divided by 30-day Funding Volatility (Carry Sharpe).

## What to give back

- | Asset | Venue(s) | Current APR | 7d Avg APR | Basis (bps) | Break-Even Intervals | Net APR (14d hold) | Risk Rating |
- Top 3 Delta-Neutral Execution Blueprints (Leg 1, Leg 2, Collateral Ratio, Liquidation Distance, Exit Trigger when funding flips negative).

## Rules

- Never recommend > 2x-3x leverage on the perp hedge leg for volatile altcoins; a +40% wick liquidates the short perp before you can rebalance spot collateral.
- Flag funding spikes driven purely by temporary spot-withdrawals-suspended dislocations as trap carries.
- Always check whether funding is paid hourly vs 8-hourly before comparing raw rates across venues.

## Example

```text
Run perp-funding-basis-arbitrage across Binance, Bybit, and Hyperliquid public APIs for pairs with > $30M 24h volume. Rank the top 10 cash-and-carry and cross-venue funding spreads with break-even intervals and 2x liquidation buffers.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
