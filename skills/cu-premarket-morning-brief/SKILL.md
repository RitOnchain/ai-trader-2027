---
name: cu-premarket-morning-brief
description: "Orchestrates Opus 5.6 Computer Use across pre-opened morning market tabs (index futures, yields/DXY, economic calendar, top gappers, BTC/ETH) to compile a 1-page institutional pre-market desk brief in under 3 minutes. Use when a trader asks: Write my morning brief"
license: MIT
effort: high
metadata:
  title: "Write my morning brief"
  category: "Hands-free"
  markets: "Stocks, Futures, Crypto, Macro"
  computer-use: "yes"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Automated Pre-Market Morning Brief Compiler

**Write my morning brief** Futures, calendar and movers on one page before the open.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your market tabs open. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.
6. Stay read-only on screen: look, scroll and switch tabs. Never click buy, sell, close, cancel or submit, and stop at any login or pop-up.

## When to use

- "Run my 8:30 AM pre-market morning brief across all my open market tabs."
- "Compile today's overnight futures, yields, DXY, economic calendar, and top gappers into a 1-page desk sheet."
- "Build my morning game plan from what's currently open on my trading desktop."
- "Summarize overnight global market action and today's key risk times from my browser."

## What you need

- Pre-opened browser workspace containing futures/macro overview, economic calendar (ForexFactory/Investing/FRED), pre-market gappers, and crypto overview.
- **Free data:** Browser Tabs: Economic Calendar, Futures Quotes, Sector Heatmap, Watchlist Charts (Computer Use)

## Steps

1. Sweep Tab 1 (Macro & Futures): capture ES, NQ, YM, RTY, VIX, US10Y, US2Y, DXY, Gold, Crude Oil, BTC, and ETH overnight % changes and key levels.
2. Sweep Tab 2 (Economic & Earnings Calendar): extract ALL high-impact (red-folder) macro releases today with exact times converted to user's local timezone + US ET, plus major mega-cap earnings BMO/AMC.
3. Sweep Tab 3 (Pre-Market Gappers & Movers): extract top 5 gappers up and top 5 gappers down with gap %, PM volume, and 1-line catalyst.
4. Synthesize Overnight Sentiment Regime (Risk-On, Risk-Off, Chop/Wait-for-Data) and identify exact 'No-Trade Landmine Windows' (+/- 10 min around tier-1 releases).
5. Save the formatted Markdown/HTML brief to ./briefs/YYYY-MM-DD_morning_brief.md and display the concise 1-page executive brief.

## What to give back

- 1. Overnight Cross-Asset Tape Table (ES, NQ, VIX, US10Y, DXY, Gold, Oil, BTC, ETH).
- 2. Today's High-Impact Calendar & Red-Zone Timestamps (ET + Local Zone).
- 3. Top Pre-Market Stocks/Coins in Play & Primary Session Game Plan (3 bullets).

## Rules

- Always display timestamps with explicit timezone labels (both US ET and user's local timezone) so macro release times are never misread.
- Verify current date on the economic calendar tab so yesterday's releases aren't mistaken for today's.
- Strictly read-only—never submit forms, log into accounts, or click external ad links.

## Example

```text
Run cu-premarket-morning-brief across my open morning browser tabs (Futures/Macro, Economic Calendar, and Pre-Market Gappers). Extract all levels, convert today's red-folder release times to ET and my local time, and compile my 1-page desk sheet.
```
