---
name: cu-dom-liquidation-heatmap-reader
description: "Reads live visual Depth-of-Market (DOM) ladders, Bookmap/TradingLite liquidity heatmaps, and crypto liquidation heatmaps on screen to pinpoint resting whale liquidity magnets and absorption zones. Use when a trader asks: Read the liquidation map"
license: MIT
effort: high
metadata:
  title: "Read the liquidation map"
  category: "Hands-free"
  markets: "Crypto, Futures"
  computer-use: "yes"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Orderbook / DOM & Liquidation Heatmap Screen Reader

**Read the liquidation map** The 3 biggest zones above and below price, from your screen.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a liquidation map open. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.
6. Stay read-only on screen: look, scroll and switch tabs. Never click buy, sell, close, cancel or submit, and stop at any login or pop-up.

## When to use

- "Read my open CoinGlass / Hyblock BTC liquidation heatmap and list the top 3 magnet clusters above and below spot."
- "Inspect my live Bookmap / TradingLite heatmap on screen for thick resting liquidity walls and spoofing behavior."
- "Read this futures DOM ladder screenshot and flag any large resting bid/ask icebergs."
- "Compare the 24h vs 7d liquidation heatmap tabs on screen for BTC and ETH."

## What you need

- Open visual DOM ladder, Bookmap/TradingLite heatmap, or crypto liquidation heatmap browser tab.
- **Free data:** Browser/Desktop Tabs: Bookmap, TradingLite, CoinGlass/Hyblock Liquidation Map, Futures DOM (Computer Use)

## Steps

1. Capture the active heatmap/DOM viewport and transcribe Asset, Venue, Timeframe/Lookback (e.g., 24h vs 7d vs 30d), Current Spot Price, and Color-Intensity Scale (USD/contract notional represented by bright yellow/red bands).
2. Locate the Top 3 Dense Liquidity / Liquidation Bands ABOVE spot price (upside sweep magnets / resistance) and Top 3 BELOW spot price (downside sweep magnets / support), recording exact price bands and estimated notional intensity.
3. Assess Liquidity Asymmetry: determine whether far heavier liquidation fuel sits above spot (upward magnet bias) or below spot (downward flush magnet).
4. If observing a live DOM / Bookmap across 2 captures spaced 15-30 seconds apart: check whether large resting walls held firm as price approached (genuine absorption) or vanished/pulled (spoof wall).
5. Synthesize an exact Sweep-Magnet Map with entry/exit triggers.

## What to give back

- | Band Direction | Price Zone | Visual Intensity / Est. Notional | Distance from Spot (%) | Likely Behavior (Magnet / Wall) |
- Liquidity Asymmetry Verdict (Upward vs Downward Fuel) & Spoof/Absorption Check.

## Rules

- Never trade blindly off a single static liquidation heatmap—liquidity magnets often get swept by 0.5-1.5% BEFORE reversing; wait for post-sweep structure shift.
- Transcribe only price bands clearly readable against the Y-axis scale; never fabricate exact dollar figures if the color-bar legend is hidden.
- Strictly read-only screen inspection—never interact with DOM one-click order buttons.

## Example

```text
Run cu-dom-liquidation-heatmap-reader on my open BTC liquidation heatmap tab (compare 24h and 7d views). Extract the top 3 dense liquidation bands above and below spot, measure liquidity asymmetry, and map key sweep triggers.
```
