---
name: dividend-safety-fcf-screener
description: "Screens dividend-paying equities for true FCF payout sustainability, Net Debt/EBITDA coverage, ROIC durability, and dividend-trap detection so income traders avoid yield-trap dividend cuts. Use when a trader asks: Is this dividend safe?"
license: MIT
effort: medium
metadata:
  title: "Is this dividend safe?"
  category: "Stocks & macro"
  markets: "Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Dividend Safety & Free-Cash-Flow Quality Screener

**Is this dividend safe?** Scores it from 0 to 100 and flags yield traps.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: dividend stocks. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Audit whether this 7.5% dividend yield is safe or an imminent dividend-cut trap."
- "Screen these 15 dividend stocks by FCF Payout Ratio, Net Debt/EBITDA, Interest Coverage, and 5Y Dividend CAGR."
- "Compare Total Shareholder Yield (Dividend + Net Buybacks - SBC) across mega-cap quality names."
- "Score dividend safety 0-100 using the latest 10-K/10-Q cash flow statement."

## What you need

- Ticker(s) (1-20 equities), trailing 3-year cash flow / balance sheet data (yfinance / SEC EDGAR).
- **Free data:** SEC EDGAR Financial Statements (data.sec.gov), Yahoo Finance (yfinance)

## Steps

1. Compute Cash-Flow Coverage (never rely on GAAP earnings payout alone): FCF_Payout_Ratio = Dividends_Paid / Free_Cash_Flow (Safe <= 60%, Watch 61-80%, Danger > 85% or negative FCF; use AFFO for REITs and Distributable Cash Flow for MLPs).
2. Audit Balance Sheet Stress: Net_Debt / EBITDA (Safe <= 2.5x, Danger > 4.0x), Interest Coverage = EBIT / Interest_Expense (Safe >= 5.0x, Danger < 2.5x), and Near-Term Debt Refinancing Wall (next 24 months).
3. Compute True Total Shareholder Yield = Dividend_Yield + ((Gross_Buybacks - Stock_Based_Comp_Issuance) / Market_Cap) to filter out companies issuing shares to fund dividends.
4. Evaluate Business Durability: 5-year ROIC vs WACC spread, Revenue & Operating Margin stability, and Consecutive Years of Dividend Growth.
5. Score Dividend Safety 0-100: Fortress (85-100), Safe (70-84), Borderline (50-69), Cut Risk / Yield Trap (< 50).

## What to give back

- | Ticker | Yield % | FCF Payout % | Net Debt/EBITDA | Int. Coverage | ROIC % | Total Sh. Yield | Safety Score |
- Yield-Trap Red Flags & Ranked Top Compounder Picks.

## Rules

- Use AFFO/FFO instead of raw GAAP FCF for REITs, and regulatory capital/CET1 ratios for Banks—standard FCF formulas misclassify financials and REITs.
- Any non-REIT equity yielding > 7%-8% while trading near 52-week lows must be presumed a Yield Trap until FCF coverage proves otherwise.
- Flag companies funding dividends via new debt issuance or asset sales.

## Example

```text
Run dividend-safety-fcf-screener on VZ, T, XOM, CVX, JNJ, PG, ABBV, and MO using yfinance 3Y financials. Compute FCF payout ratio, Net Debt/EBITDA, interest coverage, Total Shareholder Yield, and 0-100 safety scores.
```
