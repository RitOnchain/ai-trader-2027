---
name: prediction-whale-wallet-tracker
description: "Tracks public Polymarket trader profiles and Polygon wallets to isolate domain-specialist sharp bettors, measure historical calibration/ROI, and detect fresh high-conviction accumulation. Use when a trader asks: Who are the sharp bettors?"
license: MIT
effort: high
metadata:
  title: "Who are the sharp bettors?"
  category: "Polymarket"
  markets: "Polymarket"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Prediction Market Whale & Sharp-Wallet Tracker

**Who are the sharp bettors?** Finds wallets that keep beating the market, not one-time lucky ones.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a wallet or a market. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Audit this Polymarket wallet's historical win rate, realized PnL, and active open bets."
- "Find which top-performing Polymarket wallets are accumulating YES or NO on this market."
- "Separate genuine domain-specialist sharps from market-maker liquidity bots on Polymarket."
- "Check if a newly funded fresh Polygon wallet just swept $100K+ into a single niche market."

## What you need

- Polymarket proxy wallet address(es) or target market condition_id via data-api.polymarket.com.
- **Free data:** Polymarket Data API (data-api.polymarket.com/activity, /positions), Polygonscan Public API

## Steps

1. Query Polymarket Data API (/positions, /activity, /trades) for the target wallet(s) or top holders of a specific market.
2. Filter Out Non-Directional Bots: exclude wallets holding balanced YES+NO inventory across hundreds of markets (CLOB liquidity-reward market makers) and arb bots.
3. Compute Sharpness Metrics: Realized PnL ($), ROI on Capital Deployed, Resolved Market Count (>= 15 resolved markets for statistical relevance), Domain Concentration (e.g., 80% win rate in Geopolitics/Macro/Sports), and Entry-Price-vs-Closing-Line Value (CLV: did the market consistently move in their direction after they bought?).
4. Detect Fresh-Wallet Insider/Specialist Anomalies: flag newly funded Polygon wallets (< 7 days old) deploying > $25K aggressively into a single illiquid or near-term event market.
5. Audit Current Active Book: list open positions, average entry price, current mark price, unrealized PnL, and whether the sharp is still adding or scaling out.

## What to give back

- | Wallet | Resolved Bets | Realized PnL | Avg CLV Edge | Specialty Domain | Bot/MM? | Sharp Grade |
- Active Open Positions Table (Market, Side, Shares, Avg Entry, Current Px, Unrealized PnL, Recent Activity).
- Copy-Trade Viability Verdict (Slippage & Already-Priced-In Check).

## Rules

- Never blindly follow a wallet that entered at 25c when the market is already trading at 75c—check whether the sharp is now selling into copy-traders.
- Remember that big whale bets can be hedges against off-platform exposure (crypto/equities/business risk) rather than pure directional alpha.
- Require positive Closing Line Value (CLV) over >= 15 resolved bets before labeling a wallet 'sharp' (one lucky election bet is not proven skill).

## Example

```text
Run prediction-whale-wallet-tracker on Polymarket proxy wallet [0xADDRESS] using data-api.polymarket.com/positions and /activity. Filter out MM behavior, compute realized PnL, specialty domain, CLV edge, and list active positions.
```
