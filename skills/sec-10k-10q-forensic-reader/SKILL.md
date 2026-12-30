---
name: sec-10k-10q-forensic-reader
description: "Leverages Opus 5.6's 1M token context window to forensically audit full 10-K and 10-Q filings—flagging accounting shenanigans, revenue-recognition shifts, cash-flow divergence, debt maturity cliffs, and silent risk-factor edits. Use when a trader asks: Find red flags in a 10-K"
license: MIT
effort: xhigh
metadata:
  title: "Find red flags in a 10-K"
  category: "Stocks & macro"
  markets: "Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# SEC 10-K / 10-Q Red-Flag & Footnote Forensic Reader

**Find red flags in a 10-K** Reads the full filing and shows you every warning sign with its page.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a US stock. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Run a forensic red-flag audit on NVDA's latest 10-K and 10-Q from SEC EDGAR."
- "Compare this quarter's 10-Q Risk Factors and MD&A against last year's 10-K for hidden warnings."
- "Check if operating cash flow is diverging from GAAP net income and audit receivables/inventory bloat."
- "Extract debt maturity schedule, off-balance-sheet leases, and stock-based compensation dilution from this 10-K."

## What you need

- US Equity Ticker or CIK, latest 10-K / 10-Q filing text from SEC EDGAR (via data.sec.gov or sec-edgar-mcp).
- **Free data:** SEC EDGAR Public API (data.sec.gov), sec-edgar-mcp / edgartools (Free)

## Steps

1. Ingest full financial statements, MD&A, Footnotes (Revenue Recognition, Debt, Contingencies, Related-Party Transactions, SBC), and Risk Factors directly into Opus 5.6's 1M context window.
2. Run Quantitative Earnings Quality Checks: (1) Cash Conversion Ratio = Operating_Cash_Flow / Net_Income (flag < 0.80), (2) Accruals Ratio = (Net_Income - OCF) / Total_Assets (flag > 0.10), plus the separate 8-variable Beneish M-Score only when every input is available (flag above -1.78), (3) Days Sales Outstanding (DSO) & Days Inventory Outstanding (DIO) spike vs revenue growth (channel stuffing red flag), and (4) True Free Cash Flow after deducting Stock-Based Compensation (FCF - SBC).
3. Audit Balance Sheet & Solvency Footnotes: debt maturity wall over next 24 months, floating-rate vs fixed-rate exposure, covenant headroom, and going-concern language.
4. Diff Risk Factors & Accounting Policies vs Prior Filing: isolate newly added risk paragraphs, auditor changes, material weaknesses in internal controls (Item 9A), and changes to useful-life depreciation or revenue recognition.
5. Flag Customer Concentration (> 10% single customer), Related-Party Deals, and Pending Litigation/SEC Subpoenas.
6. Score Filing Integrity 0-100 (Clean Compounder >= 80, Watch Items 60-79, Serious Red Flags < 60) with exact page/section citations.

## What to give back

- | Forensic Check | Current Period | Prior Period | Delta / Ratio | Status (CLEAN/WARN/RED FLAG) |
- Silent Footnote & Risk-Factor Diffs (Exact Verbatim Excerpts & Section References).
- Debt Maturity Wall, SBC Dilution Impact, and Filing Integrity Score (0-100).

## Rules

- Every single numerical claim and red flag MUST cite the exact SEC filing date, form type (10-K/10-Q), and item/footnote number.
- Never extrapolate missing footnotes; if a section was not fetched, explicitly state what is missing.
- Distinguish normal working-capital seasonality (e.g., Q4 retail inventory build) from true structural receivable/inventory bloat.

## Example

```text
Run sec-10k-10q-forensic-reader on SMCI or TSLA pulling the latest 10-K and most recent 10-Q from SEC EDGAR. Compute OCF/Net Income, DSO/DIO trends, FCF ex-SBC, debt maturity cliff, and diff Risk Factors with exact section citations.
```
