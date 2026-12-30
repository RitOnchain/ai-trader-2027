---
name: cu-multitab-screener-scanner
description: "Uses Opus 5.6 Computer Use to sweep open browser screener tabs (Finviz, TradingView Screener, DexScreener), apply saved filter presets, extract top ranked tickers, and cross-filter duplicates into one master watchlist. Use when a trader asks: Scan all my screeners"
license: MIT
effort: high
metadata:
  title: "Scan all my screeners"
  category: "Hands-free"
  markets: "Stocks, Crypto"
  computer-use: "yes"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Multi-Tab Stock & Crypto Screener Scanner

**Scan all my screeners** Merges Finviz, TradingView and DexScreener into one list.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your screener tabs open. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.
6. Stay read-only on screen: look, scroll and switch tabs. Never click buy, sell, close, cancel or submit, and stop at any login or pop-up.

## When to use

- "Scan my open Finviz, TradingView, and DexScreener browser tabs and merge the top momentum leaders."
- "Apply my Relative Volume > 2x + Near 52-Week High filter on the open Finviz tab and extract the top 15 rows."
- "Sweep my crypto screener tabs for tokens with > 20% 24h volume surge and positive OI growth."
- "Compile a deduplicated morning watchlist from all open screener tabs."

## What you need

- Open browser window with 1-5 read-only screener tabs (Finviz, TradingView Screener, DexScreener, CoinMarketCap/CoinGecko).
- **Free data:** Browser Tabs: Finviz, TradingView Screener, DexScreener, CoinGlass/Coinalyze (Computer Use)

## Steps

1. Focus the browser window and verify every target tab's URL belongs strictly to the read-only market-screener allowlist.
2. For each tab: ensure the requested sort column (e.g., Relative Volume desc, 24h Change %, or Volume/FDV) is active, capture the rendered table, and scroll once if needed to capture top 15-25 rows.
3. Extract structured fields per row (Ticker, Price, % Change, Volume/RVOL, Market Cap/FDV, Sector/Chain) strictly as displayed.
4. Deduplicate and cross-score tickers appearing across multiple screener criteria (Multi-Screen Overlap Bonus).
5. Rank the unified Master Watchlist (Top 10) and save a clean CSV copy to ./watchlists/ with timestamp.

## What to give back

- | Rank | Ticker | Source Tab(s) | Price | % Chg | RVOL / Vol | Sector / Chain | Multi-Screen Overlap |
- Top 5 High-Priority Candidates to Load into TradingView Next + Saved CSV Path.

## Rules

- Restrict browser navigation strictly to public read-only screener domains; never navigate to authenticated broker/exchange accounts during a screener sweep.
- Never enter passwords, bypass paywalls, or interact with ad popups/modals (dismiss only standard cookie/close banners).
- Double-check column alignment when scrolling wide horizontal screener tables so numbers don't shift between tickers.

## Example

```text
Run cu-multitab-screener-scanner across my open Finviz and TradingView Screener tabs. Sort by Relative Volume descending, extract the top 15 rows from each tab, deduplicate overlaps, and output my ranked morning watchlist.
```
