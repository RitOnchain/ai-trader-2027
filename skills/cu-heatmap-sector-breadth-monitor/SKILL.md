---
name: cu-heatmap-sector-breadth-monitor
description: "Reads visual treemap heatmaps (Finviz S&P 500 / Nasdaq 100 / Crypto 24h heatmaps) via Opus 5.6 vision + Computer Use to diagnose true market breadth, mega-cap concentration vs broad participation, and intraday rotation. Use when a trader asks: Is the whole market moving?"
license: MIT
effort: medium
metadata:
  title: "Is the whole market moving?"
  category: "Hands-free"
  markets: "Stocks, Crypto"
  computer-use: "yes"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Live Heatmap & Sector Breadth Monitor

**Is the whole market moving?** Reads the heatmap: a broad rally or just a few giants.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a heatmap open. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.
6. Stay read-only on screen: look, scroll and switch tabs. Never click buy, sell, close, cancel or submit, and stop at any login or pop-up.

## When to use

- "Read the open Finviz S&P 500 heatmap and tell me if this rally is broad or just 3 mega-caps."
- "Scan my crypto market heatmap tab to see which narratives (AI, DeFi, L1, Memes) are leading right now."
- "Compare the 1-Day vs 1-Week heatmap view on screen to spot fresh sector rotation."
- "Give me a live visual breadth diagnosis from my open heatmap tab."

## What you need

- Open visual heatmap tab (Finviz Map, TradingView Heatmap, or Coin360/CoinGecko Heatmap).
- **Free data:** Browser Tabs: Finviz S&P 500 Map, TradingView Crypto Heatmap, Market Breadth Dashboard (Computer Use)

## Steps

1. Capture the full heatmap viewport at clean zoom so sector boundaries and major tile labels (AAPL, MSFT, NVDA, AMZN, META, GOOGL, TSLA, JPM, XOM, LLY, or BTC, ETH, SOL, etc.) are crisp.
2. Quantify Visual Breadth: estimate green-vs-red sector balance across all 11 equity sectors (or top 8 crypto verticals) and explicitly separate Mega-Cap Weight vs Equal-Weight Breadth.
3. Detect Hidden Divergence Patterns: (a) 'Hollow Rally' (SPY green solely due to 2-3 mega-cap tech tiles while 8/11 sectors are red), (b) 'Stealth Accumulation' (index flat while Industrials, Financials, Semis, and Small Caps are broadly bright green), or (c) 'Broad Capitulation' (uniform deep red across defensive and offensive sectors).
4. Optionally toggle the heatmap timeframe dropdown (1D -> 1W) to identify sectors flipping from weekly laggards to daily leaders (early rotation).
5. Output a crisp Breadth Regime Verdict and Top 3 Strongest / Weakest Sector Tiles.

## What to give back

- | Sector / Vertical | Visual Color State | Standout Leaders | Standout Laggards | Breadth Read |
- Market Breadth Verdict (Broad Thrust / Hollow Mega-Cap Rally / Defensive Rotation / Liquidation) & Trading Implication.

## Rules

- Do not invent exact percentages for tiny unreadable tiles—transcribe exact % only for clearly legible tiles and describe micro-tiles qualitatively.
- Verify whether the heatmap is currently set to 1D, 1W, 1M, or Relative Volume before interpreting colors.
- Read-only interaction: touch only the timeframe/index selector dropdown if requested.

## Example

```text
Run cu-heatmap-sector-breadth-monitor on my open Finviz S&P 500 heatmap tab. Diagnose whether today's move is broad participation or mega-cap concentration, list the top 3 strongest/weakest sectors, and compare 1D vs 1W rotation.
```
