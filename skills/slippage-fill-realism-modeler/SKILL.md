---
name: slippage-fill-realism-modeler
description: "Stress-tests backtest trade logs against realistic bid-ask spreads, square-root market impact, maker-vs-taker fee tiers, funding/borrow drag, and latency slippage to find true live net expectancy. Use when a trader asks: What survives after fees?"
license: MIT
effort: medium
metadata:
  title: "What survives after fees?"
  category: "Backtests & Pine Script"
  markets: "Stocks, Crypto, Futures, Options"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Slippage, Commission & Fill-Realism Modeler

**What survives after fees?** Adds spread, fees and slippage to show your real profit per trade.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your backtest numbers. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Stress-test my backtest PnL under 2bps, 5bps, and 10bps slippage per side."
- "How much capital can this crypto scalping strategy scale to before market impact kills it?"
- "Model realistic maker vs taker fees + funding drag on my perp strategy."
- "Find the break-even slippage threshold where my strategy's edge hits zero."

## What you need

- Trade log (entry/exit prices, holding duration, side, trade count, average notional size) and target asset's Average Daily Volume (ADV) & typical spread.
- **Free data:** Binance Public Depth/Fee Docs, Alpaca/IBKR Public Fee Schedules, User Backtest Trade Log

## Steps

1. Compute gross average trade expectancy (in bps) and total round-trip turnover.
2. Model explicit transaction costs: Exchange Fees (maker vs taker), Bid-Ask Half-Spread crossing cost, and Square-Root Market Impact Impact_bps = Y * σ_daily * sqrt(Order_Size / ADV) (typical Y ≈ 0.5-1.0).
3. Add holding-period financing costs: short stock borrow rate, overnight margin interest, or 8-hour crypto perp funding rate drag.
4. Run a Friction Sensitivity Matrix across 1x (optimistic), 2x (realistic), and 3x (stressed/volatile) slippage assumptions.
5. Solve for two critical numbers: (a) Break-Even Round-Trip Friction (bps) where Net Sharpe = 0, and (b) Strategy Capacity Ceiling (USD AUM where market impact consumes 50% of gross alpha).
6. Recommend execution upgrades (limit-order maker entries, TWAP/VWAP slicing, reducing low-expectancy scalp trades).

## What to give back

- | Friction Scenario | Fees + Spread (bps) | Impact + Carry (bps) | Net Expectancy (bps) | Net Sharpe | Net CAGR |
- Break-Even Friction (bps) & Estimated Strategy AUM Capacity Ceiling.
- Execution Optimization Action List.

## Rules

- Flag any strategy whose gross profit per trade is < 15 bps on crypto or < 10 bps on equities as extremely fragile to live slippage.
- Never assume 100% passive limit-order fill rates in backtests; passive limits suffer adverse selection (you only get filled when price runs through you).
- Account for widening spreads (3x-5x normal) during market opens, closes, and news releases.

## Example

```text
Run slippage-fill-realism-modeler on a crypto intraday strategy with 1,200 trades/year, +28 bps gross avg trade, 12-hour avg hold, trading $50K notional on altcoins with $40M ADV and 4% daily vol. Output the friction matrix and capacity ceiling.
```
