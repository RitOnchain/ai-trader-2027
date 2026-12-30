---
name: earnings-transcript-guidance-analyzer
description: "Dissects full earnings releases and Q&A transcripts to quantify revenue/EPS/margin beats vs guidance midpoint deltas, detect executive evasion/hedging shifts in Q&A, and predict Post-Earnings Announcement Drift (PEAD). Use when a trader asks: What did the CEO dodge?"
license: MIT
effort: xhigh
metadata:
  title: "What did the CEO dodge?"
  category: "Stocks & macro"
  markets: "Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Earnings Call Transcript Tone & Guidance Delta Analyzer

**What did the CEO dodge?** Guidance changes and weak answers from the earnings call.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the call transcript. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Analyze this earnings call transcript and 8-K release—what actually changed in guidance and Q&A tone?"
- "Score whether this beat-and-raise qualifies for a multi-week Post-Earnings Announcement Drift (PEAD) long."
- "Flag every evasive CEO/CFO answer in the analyst Q&A section compared to prepared remarks."
- "Extract exact gross margin, capex, backlog/RPO, and next-quarter guidance deltas."

## What you need

- Current quarter earnings release (8-K Item 2.02) + full conference call transcript (and optionally prior quarter transcript for linguistic diff).
- **Free data:** SEC EDGAR 8-K Item 2.02 Press Releases, Public Earnings Call Transcripts, Yahoo Finance (yfinance)

## Steps

1. Extract Quantitative Surprise Matrix: Revenue, GAAP/Non-GAAP EPS, Gross Margin, Operating Margin, Free Cash Flow, and Key Operating KPIs (ARR/RPO/Backlog/DAU/Same-Store Sales) vs consensus and prior guidance.
2. Compute Forward Guidance Delta: compare Next-Quarter and Full-Year guidance midpoints against prior guidance and Street expectations—classify as Beat & Raise, Beat & Maintain, Beat & Lower (trap), or Miss & Cut.
3. Audit Prepared Remarks vs Unscripted Q&A Tone: flag specific analyst questions where management dodged numbers, shifted from quantitative commitments to vague adjectives ('macro headwinds', 'timing shifts', 'elongated sales cycles'), or deferred answers to 'later in the year'.
4. Diff Keyword & Theme Frequency vs Prior Quarter (e.g., sudden drop in 'demand acceleration' or spike in 'pricing pressure', 'inventory digestion', 'discounting').
5. Score PEAD Drift Potential (0-100): highest scores require Revenue + EPS beat, Full-Year guidance raise, expanding gross margin, clean Q&A confidence, and Day-1 post-earnings volume >= 2.5x ADV holding above Day-1 VWAP.

## What to give back

- | Metric | Actual | Prior Guidance / Est. | Next-Q Guidance | Full-Year Revision | Signal |
- Q&A Evasion & Tone-Shift Forensic Table (Analyst Topic, Exact Management Quote, Red/Green Flag).
- PEAD Drift Score (0-100) & Multi-Week Execution Plan (Day-1 VWAP / Gap-Low Invalidation).

## Rules

- Never trade purely off headline EPS beat if forward revenue guidance was quietly lowered or gross margins compressed.
- Always quote exact verbatim phrasing when flagging executive evasion—never paraphrase tone shifts without textual proof.
- Distinguish one-time tax/FX/accounting EPS beats from organic core operating leverage.

## Example

```text
Run earnings-transcript-guidance-analyzer on the pasted Q3 earnings 8-K and conference call transcript. Build the quantitative surprise & guidance-delta table, flag evasive Q&A answers with quotes, and score PEAD drift potential.
```
