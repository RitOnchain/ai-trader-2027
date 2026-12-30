---
name: cu-options-chain-flow-extractor
description: "Extracts structured strike-by-strike options chains (Bid/Ask, IV, Delta, Gamma, Volume, OI) and live options flow tables directly from open desktop/browser terminals into clean analysis tables. Use when a trader asks: Pull my options chain"
license: MIT
effort: high
metadata:
  title: "Pull my options chain"
  category: "Hands-free"
  markets: "Options, Stocks"
  computer-use: "yes"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Options Chain & Live Flow Tab Extractor

**Pull my options chain** Turns the chain on your screen into a clean table.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: an options chain open. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.
6. Stay read-only on screen: look, scroll and switch tabs. Never click buy, sell, close, cancel or submit, and stop at any login or pop-up.

## When to use

- "Read the open SPY options chain on my screen and calculate the ATM straddle expected move and top OI walls."
- "Extract the visible options flow table from my open browser tab and filter out spreads/hedges."
- "Compare the 30-delta put vs call IV skew currently displayed on my broker's options chain."
- "Pull the visible strikes from my screen and find the highest ROR 30-delta credit spread."

## What you need

- Open read-only options chain or options flow dashboard visible on screen.
- **Free data:** Browser/Desktop Tabs: Broker Options Chain (Thinkorswim/Webull/Tastytrade/IBKR/Barchart) or Flow Tab (Computer Use)

## Steps

1. Capture the visible options chain viewport and verify Underlying Ticker, Spot Price, Selected Expiration Date & DTE, and exact column headers (Call/Put Bid, Ask, Last, IV, Delta, Vol, OI).
2. Transcribe the ATM strike plus 5-10 strikes above and below into a clean structured internal table, verifying bid <= ask sanity on every transcribed row.
3. Compute Instant Terminal Analytics from the extracted chain: (1) ATM Straddle Price & Implied Expected Move (+/- $ and %), (2) Put/Call Volume & OI Ratio for that expiry, (3) Peak Call OI Wall & Peak Put OI Wall, and (4) 25-Delta Put-vs-Call IV Skew.
4. If reading a Live Flow Tab: extract the top 15 visible prints (Time, Ticker, Strike/Exp, Side, Size, Premium, Spot, Type) and immediately apply the unusual-options-activity-filter skill opening-sweep filters.
5. Present the structured table and top actionable takeaway without clicking any order ticket.

## What to give back

- Extracted Chain Summary (Ticker, Spot, Expiry/DTE, ATM Straddle, Implied Move %, P/C Ratio, Call/Put OI Walls, 25d Skew).
- | Strike | Call Bid/Ask | Call IV | Call Vol/OI | Put Bid/Ask | Put IV | Put Vol/OI |
- Top Actionable Structure / Flow Signal Identified.

## Rules

- STRICTLY READ-ONLY: NEVER click Bid/Ask cells on broker options chains (many platforms auto-load or one-click transmit orders when you click Bid/Ask!). Use scroll wheel or non-interactive scrollbar only.
- Verify every transcribed strike's decimal precision and Bid <= Ask consistency; mark obscured cells [UNREADABLE].
- Confirm whether quotes displayed on screen are real-time or 15-minute delayed.

## Example

```text
Run cu-options-chain-flow-extractor on my open QQQ options chain window (read-only—do not click any Bid/Ask cells). Transcribe the visible strikes around ATM, compute the straddle expected move, OI walls, and 25d skew.
```
