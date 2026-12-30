---
name: premarket-gapper-catalyst-triage
description: "Triages morning pre-market gappers (at least +/-4%) by catalyst durability, pre-market relative volume, float/short-squeeze dynamics, and daily chart overhead supply to pick the 2-3 highest-quality 'Stocks in Play'. Use when a trader asks: What do I watch at the open?"
license: MIT
effort: medium
metadata:
  title: "What do I watch at the open?"
  category: "Stocks & macro"
  markets: "Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Pre-Market Gapper & Catalyst Triage Scanner

**What do I watch at the open?** Picks the best 3 pre-market movers and skips the junk.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your list, or nothing. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Triage today's top pre-market gappers and pick the best 3 Stocks in Play for the open."
- "Grade these 8 morning gappers on catalyst quality, pre-market volume, and overhead resistance."
- "Which pre-market gapper is a clean Gap-and-Go vs a likely Gap-and-Crap fade?"
- "Build my 9:00 AM ET Stock-in-Play execution sheet with PMH, PML, and VWAP levels."

## What you need

- List of morning gappers (ticker, gap %, pre-market volume, float, catalyst headline) or live scan from yfinance/Finviz.
- **Free data:** Yahoo Finance Pre-Market Quotes (yfinance), SEC EDGAR 8-K Overnight Filings, Finviz Public Screener

## Steps

1. Filter Hard Liquidity & Quality Floors: Pre-Market Volume >= 150K shares (or >= 15% of 20d ADV), Price >= $5 (avoid sub-$1 pump-and-dump halts unless explicitly requested), and identifiable fresh news/8-K catalyst.
2. Grade Catalyst Durability: Tier-1 Fresh Fundamental Repricing (Earnings Beat & Raise, Major M&A, FDA Approval, Tier-1 Analyst Upgrade/Initiation with new PT), Tier-2 Sympathy / Sector Momentum, Tier-3 Weak/Fadeable (Paid PR fluff, vague AI partnership press release, low-float retail spike with active S-3 shelf).
3. Audit Daily Chart Overhead Supply: locate exact Daily resistance levels (50D/200D SMA, prior swing highs, gap-fill zones) within 1.5 ATR of pre-market price—gappers opening into clean blue-sky/empty air trend best.
4. Map Key Pre-Market Levels: Pre-Market High (PMH), Pre-Market Low (PML), Pre-Market VWAP, and Prior Day Close.
5. Classify Top 3 Stocks in Play into Track A (Gap-and-Go Long above PMH/VWAP) or Track B (Overextended Parabolic Fade below PML/VWAP) with hard stop levels.

## What to give back

- | Ticker | Gap % | PM Vol | RVOL Est | Float | Catalyst Tier | Overhead Supply | Grade (A+/A/B/Pass) |
- Top 3 Stocks-in-Play Execution Cards (PMH, PML, Prior Close, Primary Track, Hard Invalidation).

## Rules

- Ignore gappers with zero identifiable catalyst or tiny pre-market volume (< 50K shares)—thin pre-market gaps routinely vanish at 09:30:01 ET.
- Check for active S-3 / ATM offerings on every small-cap (< $500M) gapper up > +30% before buying open breakouts.
- Never trade more than 2-3 Stocks in Play simultaneously at the open; focus beats screen overload.

## Example

```text
Run premarket-gapper-catalyst-triage on the provided list of 6 morning gappers (with gap %, PM volume, and 8-K headlines). Grade catalyst tier, check daily chart overhead via yfinance, and output the Top 3 Stock-in-Play cards.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
