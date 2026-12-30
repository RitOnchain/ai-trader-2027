---
name: fomc-statement-dotplot-diff
description: "Performs instant word-by-word redline diffs between current and prior FOMC policy statements, parses Summary of Economic Projections (SEP) dot-plot shifts, and scores Hawkish vs Dovish surprises. Use when a trader asks: What did the Fed change?"
license: MIT
effort: xhigh
metadata:
  title: "What did the Fed change?"
  category: "Stocks & macro"
  markets: "Stocks, Futures, Forex, Crypto, Macro"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# FOMC Statement & Dot-Plot Diff Analyzer

**What did the Fed change?** A word-by-word compare with a hawkish or dovish score.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the two statements. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Redline-diff today's FOMC statement against the prior meeting and score the Hawkish/Dovish shift."
- "Analyze the new FOMC Dot Plot median for the next three years vs market pricing."
- "Compare the 2:00 PM FOMC statement reaction against the 2:30 PM press conference tone."
- "Extract every changed adjective on inflation, labor market, and balance sheet QT."

## What you need

- Current FOMC statement text + Prior FOMC statement text (and SEP Dot-Plot / Core PCE / GDP projections on Mar/Jun/Sep/Dec meetings).
- **Free data:** Federal Reserve Public Releases (federalreserve.gov), FRED (FEDFUNDS, DGS2, T10YIE)

## Steps

1. Execute a strict sentence-by-sentence textual redline comparing Current vs Prior FOMC statement across 5 key buckets: (1) Economic Growth, (2) Labor Market, (3) Inflation Progress, (4) Balance of Risks & Forward Guidance, and (5) Vote Dissents & QT Balance Sheet.
2. Score every textual edit on a -2 (Dovish) to +2 (Hawkish) scale and compute the Net Statement Hawkishness Delta.
3. On SEP Meetings: compute exact shifts in Median Fed Funds Dot (Current Year, Next Year, Longer-Run Neutral Rate r*), Core PCE forecast, Unemployment forecast, and dot dispersion (how many voters shifted by >= 25bps).
4. Compare the new Median Dot against pre-meeting 2Y Treasury yield and Fed Funds Futures pricing to isolate the true Hawkish/Dovish Surprise (markets move on surprise vs pricing, not absolute tone).
5. Map the classic 3-Wave FOMC Price Rhythm: Wave 1 (14:00-14:10 ET algo headline knee-jerk), Wave 2 (14:30-15:15 ET Chair press-conference Q&A reversal/confirmation), Wave 3 (Day+1 institutional digestion trend).

## What to give back

- | Policy Bucket | Prior Wording | New Wording | Shift (-2 Dovish to +2 Hawkish) |
- SEP / Dot-Plot Delta Table (Metric, Prior SEP, New SEP, Market Pricing, Surprise).
- 3-Wave Execution Playbook (14:00 / 14:30 / Day+1 Confirmation Rules).

## Rules

- Never trade Wave 1 (14:00-14:05 ET) blindly—the first move often reverses partly or fully during the 14:30 ET press conference.
- Watch for dissenting votes (e.g., 10-2 split vs unanimous): rising dissents are an early leading indicator of an upcoming policy pivot.
- Compare the Longer-Run Neutral Rate (r*) dot—an upward shift in r* hits long-duration tech/growth valuations harder than a single near-term meeting delay.

## Example

```text
Run fomc-statement-dotplot-diff comparing the two pasted FOMC statements and SEP tables. Produce the sentence-level redline table, net Hawkish/Dovish score, dot-plot surprise vs 2Y yields, and 3-wave trading plan.
```
