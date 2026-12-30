---
name: congressional-13f-holdings-tracker
description: "Parses quarterly SEC 13F-HR filings from top concentrated fundamental funds and public Congressional PTR disclosures to find high-conviction new initiations, multi-fund consensus adds, and committee-aligned trades. Use when a trader asks: What did top funds buy?"
license: MIT
effort: high
metadata:
  title: "What did top funds buy?"
  category: "Stocks & macro"
  markets: "Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Congressional & 13F Institutional Holdings Tracker

**What did top funds buy?** New big positions, and if you can still get their price.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: fund names, or nothing. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Diff the latest 13F-HR filings for these 5 concentrated hedge funds—what new high-conviction positions did they initiate?"
- "Check if multiple top funds are simultaneously building positions in the same beaten-down stock."
- "Audit recent Congressional stock disclosures for committee-relevant sector buys."
- "Calculate the 45-day 13F reporting lag price move so I don't chase already-crowded positions."

## What you need

- Target fund CIK(s) (SEC EDGAR 13F-HR) or Congressional PTR filing data, plus current stock prices (yfinance).
- **Free data:** SEC EDGAR 13F-HR XML Public API (data.sec.gov), House/Senate Periodic Transaction Reports (Free Public Disclosures), Yahoo Finance (yfinance)

## Steps

1. Parse current and prior-quarter SEC 13F-HR XML tables for each tracked fund, filtering out passive indexers and high-turnover quant pods (focus on concentrated funds with <= 35 core holdings and multi-year hold periods).
2. Isolate High-Conviction Moves: (1) New Initiations sizing >= 3.0% of disclosed 13F equity book, (2) Position Increases >= +50% in share count, and (3) Consensus Clusters where >= 3 tracked funds initiated/added the same ticker in the same quarter.
3. Compute the 45-Day Lag Price Audit: compare current spot price against the quarter's VWAP/average price (estimated fund entry). Prioritize setups trading AT OR BELOW the fund's estimated quarter-end cost basis (free entry better than the hedge fund).
4. For Congressional PTRs: cross-reference reported purchase size, filing delay, and member committee assignments (Armed Services, Energy, Finance, Intelligence, Appropriations).
5. Exclude pure arbitrage/hedged positions (check for paired 13F Put/Call lines indicating convertible arb or options hedging).

## What to give back

- | Ticker | Fund(s) / Filer | Action (New / +%) | % of Book | Est. Qtr Avg Cost | Spot Price | vs Fund Cost (%) |
- Top High-Conviction 'Below Fund Cost Basis' Ideas & Crowding Risk Warnings.

## Rules

- CRITICAL: 13F filings omit short positions, non-US equities, bonds, and cash—never assume a fund's 13F long isn't paired against an undisclosed short or swap.
- Always account for the up-to-45-day filing delay; chasing a stock already up +40% since quarter-end often means buying into the fund's exit.
- Ignore tiny < 0.5% starter positions or massive multi-manager quant 13Fs (Citadel/Millennium/Two Sigma) whose positions turn over daily.

## Example

```text
Run congressional-13f-holdings-tracker pulling the latest two quarterly SEC EDGAR 13F-HR filings for Berkshire Hathaway (CIK 0001067983), Pershing Square (CIK 0001336528), and Appaloosa (CIK 0001656456). Flag new >=3% initiations trading near or below quarter avg price.
```
