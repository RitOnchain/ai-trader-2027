---
name: ipo-lockup-secondary-catalyst
description: "Extracts exact IPO lockup expiration dates (typically 180 days post-IPO), early-release price triggers, and secondary offering overhang ratios from S-1/424B4 filings to trade pre-lockup weakness and post-lockup relief bounces. Use when a trader asks: When can insiders sell the IPO?"
license: MIT
effort: medium
metadata:
  title: "When can insiders sell the IPO?"
  category: "Stocks & macro"
  markets: "Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# IPO Lockup & Secondary Offering Catalyst Tracker

**When can insiders sell the IPO?** The exact lockup date and how many shares hit the market.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a recent IPO. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Extract the exact lockup expiration date and locked share count from this recent IPO's S-1/424B4 filing."
- "Calculate the locked-shares-to-public-float ratio and Days-of-ADV overhang for this upcoming lockup."
- "Analyze whether this secondary stock offering discount is an institutional buy-the-dip or structural exit."
- "Build a 30-day IPO lockup expiration trade calendar."

## What you need

- Recent IPO ticker(s), S-1/424B4 'Shares Eligible for Future Sale' section from SEC EDGAR, plus float & 30d ADV (yfinance).
- **Free data:** SEC EDGAR S-1 / 424B4 / S-3 Public Filings, Yahoo Finance (yfinance)

## Steps

1. Parse the SEC S-1 / 424B4 ('Lock-Up Agreements' & 'Shares Eligible for Future Sale') to extract: IPO Date, Exact 180-Day Lockup Expiry Date, Early-Release Conditions (e.g., 20% release after 2nd earnings if stock trades > +25% above IPO price for 10 days), and Total Newly Eligible Shares.
2. Compute Supply Shock Ratios: (1) Float Expansion Multiple = Newly_Unlocked_Shares / Current_Public_Float, and (2) Days-of-Volume Overhang = Newly_Unlocked_Shares / 30d_ADV.
3. Check Insider Incentive to Sell: compare current stock price vs IPO price and VC Series B/C cost basis (VC/PE funds sitting on 5x-20x gains sell aggressively into lockup expiry; underwater IPOs trading -50% below IPO price see far less voluntary insider selling).
4. Map the Empirical Lockup Trading Windows: T-21 to T-3 days (pre-lockup anticipation drift/short window), T-2 to T+2 (peak liquidity/event volatility), T+5 to T+20 (post-overhang relief rally once forced selling clears).
5. For Overnight Secondary Offerings (424B5): distinguish Primary Capital Raise (dilutive cash burn—bearish) vs Sponsor/PE Secondary Exit at tight < 5% discount (often clears overhang and rallies back above offering price).

## What to give back

- | Ticker | IPO Date | Lockup Expiry | Unlock Shares | Float Expansion (x) | Days of ADV | Stock vs IPO Px | Bias |
- Early-Release Clause Check & T-21 / Event / T+10 Playbook.

## Rules

- Always read the exact S-1 lockup footnote—many modern IPOs have staggered 90-day / post-earnings early release clauses that hit months before day 180.
- Check short-borrow availability and fee rate before planning a pre-lockup short (hard-to-borrow fees can exceed 40% APR).
- Never short an IPO lockup when the stock is already down > 60% from IPO and heavily shorted (high short-squeeze relief-rally risk on expiry day).

## Example

```text
Run ipo-lockup-secondary-catalyst pulling the S-1/424B4 'Shares Eligible for Future Sale' section from SEC EDGAR and yfinance float/ADV for the specified 2026 IPO ticker. Compute float expansion multiple, early-release clauses, and the T-21/T+10 trade plan.
```
