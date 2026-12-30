---
name: sec-8k-form4-insider-scanner
description: "Scans SEC Form 4 filings for high-signal C-suite open-market cluster buys (Transaction Code 'P') while filtering out 10b5-1 noise, and triages material 8-K filings (Item 1.01, 2.02, 4.02, 5.02). Use when a trader asks: Are insiders buying?"
license: MIT
effort: high
metadata:
  title: "Are insiders buying?"
  category: "Stocks & macro"
  markets: "Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# SEC 8-K & Form 4 Insider Buying Cluster Scanner

**Are insiders buying?** Real cash buys by the CEO and CFO, with the noise removed.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a US stock. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan recent SEC Form 4 filings for genuine open-market CEO/CFO cluster buys."
- "Audit Form 4 insider activity on this ticker—are they buying with real cash or just exercising options?"
- "Triage today's material 8-K filings (auditor resignations, CFO departures, non-reliance restatements)."
- "Score the historical signal strength of this insider cluster buy."

## What you need

- Ticker(s) or recent Form 4 / 8-K XML feeds from SEC EDGAR (data.sec.gov).
- **Free data:** SEC EDGAR Form 4 & 8-K Public API (data.sec.gov), OpenInsider Public Data, Yahoo Finance (yfinance)

## Steps

1. For Form 4 Insider Scans: filter strictly for Transaction Code 'P' (Open-Market Purchase) and EXCLUDE 'A' (grants/awards), 'M' (option exercises), 'G' (gifts), and pre-scheduled 10b5-1 automatic sales.
2. Detect High-Conviction Cluster Buys: >= 3 distinct insiders (or CEO + CFO jointly) buying with personal cash within a 14-day window, totaling >= $250K (small/mid cap) or >= $1M (large cap), and increasing each buyer's direct holdings by >= 10%.
3. Check Buy Context: is the cluster buy occurring after a > 25% stock drawdown near multi-year support (high alpha) or after a parabolic run?
4. For 8-K Material Event Triage: classify urgent negative items—Item 4.01 (Auditor Change), Item 4.02 (Non-Reliance on Prior Financials = severe short/exit alert), Item 5.02 (Sudden CFO/CEO Departure without successor)—vs positive Item 1.01 (Material Contract/M&A) and Item 7.01/8.01 (Guidance Raise/Buyback).
5. Score signal conviction 0-100 and output immediate trade watch rules.

## What to give back

- | Ticker | Insider Role | Filing Date | Tx Code | Shares | Avg Price | Total $ | % Holding Increase | 10b5-1? |
- Cluster Buy Conviction Score (0-100) OR 8-K Materiality Triage Summary.
- Actionable Swing Entry & Invalidation Plan (anchor stop below insider avg buy price - 1.5 ATR).

## Rules

- NEVER treat routine 10b5-1 executive stock sales as bearish signals—executives sell automatically for taxes and diversification; only sudden non-10b5-1 cluster dumps by multiple C-suite officers carry bearish weight.
- NEVER confuse option exercises (Code M) or RSU grants (Code A) with real open-market cash purchases (Code P).
- Verify whether an 'insider' is a 10% activist fund vs an operating officer (CEO/CFO purchases carry highest fundamental signal).

## Example

```text
Run sec-8k-form4-insider-scanner on the last 90 days of SEC EDGAR Form 4 and 8-K filings for INTC, PFE, and BA. Filter strictly for Code 'P' open-market buys, flag any C-suite clusters or Item 4.02/5.02 red-flag 8-Ks, and score conviction.
```
