---
name: tax-loss-harvesting-wash-sale-tracker
description: "Scans equity and crypto tax lots for unrealized loss-harvesting opportunities, flags 30-day US wash-sale windows across identical/substantially identical securities (including options & IRAs), and suggests correlated proxy ETFs. Use when a trader asks: Find tax losses I can use"
license: MIT
effort: medium
metadata:
  title: "Find tax losses I can use"
  category: "Risk & journal"
  markets: "Stocks, Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Tax-Loss Harvesting & Wash-Sale Tracker

**Find tax losses I can use** Lots you can harvest and the wash-sale traps (US rules).

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your tax lots as a CSV. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan my portfolio tax lots for tax-loss harvesting opportunities and check for 30-day wash-sale traps."
- "What correlated replacement ETF can I hold for 31 days after harvesting losses in SPY/QQQ/NVDA?"
- "Calculate my net short-term vs long-term realized capital gains YTD and optimal harvest target."
- "Flag any dividend reinvestment (DRIP) or options trades that could accidentally trigger a wash sale."

## What you need

- Tax-lot CSV (ticker, purchase_date, shares, cost_basis, current_price, account_type) and recent 30-day trade/DRIP history.
- **Free data:** User Portfolio Tax-Lots CSV, Yahoo Finance (yfinance)

## Steps

1. Separate every lot into Short-Term (<= 365 days, taxed at higher ordinary income rates) vs Long-Term (> 365 days, preferential LTCG rates) and compute Unrealized Gain/Loss ($) and %.
2. Prioritize Harvesting Order: (1) Short-Term Losses to offset Short-Term Gains first, (2) Long-Term Losses to offset remaining gains + up to $3,000 ordinary income (US rules), preserving carryforward losses.
3. Run Strict 61-Day Wash-Sale Audit (30 days BEFORE sale + sale date + 30 days AFTER sale) across ALL linked accounts (taxable, spouse, IRA/Roth IRA—an IRA wash sale permanently destroys the cost-basis step-up!), checking for identical stock, call options, and automatic DRIP reinvestments.
4. Recommend Non-Substantially-Identical Correlated Replacement Proxies for the 31-day cooling window (e.g., selling VOO/SPY -> rotating temporarily to VTI or SCHB; selling QQQ -> rotating to VGT/XLK; selling NVDA -> rotating to SMH/SOXX) so market beta exposure is maintained.
5. Compute Net Tax Savings Estimate (Harvested Loss * Marginal Tax Rate) minus bid-ask spread / tracking-error cost, and mark exact Re-Entry Eligible Date (Sale Date + 31 calendar days).

## What to give back

- | Ticker | Lot Term (ST/LT) | Unrealized Loss ($) | Wash-Sale Risk? | Proxy Replacement (31d) | Safe Repurchase Date | Est. Tax Saved |
- Wash-Sale Compliance Checklist (DRIP Off, IRA Check, Options Check) & Jurisdiction Disclaimer.

## Rules

- Include clear notice that tax laws vary by jurisdiction (US IRS vs India/UK/EU rules) and that this is analytical modeling, not licensed CPA/tax advice.
- Remind users to turn OFF automatic Dividend Reinvestment (DRIP) at least 31 days before/after harvesting a dividend stock.
- Note that US spot crypto wash-sale treatment depends on current IRS statutory updates—flag crypto wash-sale rules conservatively for CPA verification.

## Example

```text
Run tax-loss-harvesting-wash-sale-tracker on my uploaded tax_lots_2026.csv assuming US taxpayer in 35% short-term / 15% long-term brackets with $28,000 YTD short-term realized gains. Identify optimal lots to harvest, wash-sale traps, and 31-day ETF proxies.
```
