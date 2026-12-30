---
name: token-unlock-dilution-analyzer
description: "Quantifies upcoming cliff and linear token unlocks as % of circulating supply and % of daily trading volume to identify pre-unlock short setups and post-unlock relief-rally traps. Use when a trader asks: Who is about to dump?"
license: MIT
effort: medium
metadata:
  title: "Who is about to dump?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Token Unlock & Vesting Dilution Calendar Analyzer

**Who is about to dump?** Token unlocks ranked by how much selling they can cause.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a coin, or nothing. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan major token unlocks over the next 30 days exceeding 3% of circulating supply."
- "Analyze the dilution impact of this upcoming VC/team cliff unlock vs 30-day ADV."
- "Is the market already heavily shorting this unlock (negative funding squeeze risk)?"
- "Build a pre-unlock short vs post-unlock bounce playbook for my watchlist."

## What you need

- Target token(s) or 30-day unlock calendar from the DefiLlama unlocks calendar + circulating supply, 30d ADV, and perp funding rate.
- **Free data:** DefiLlama unlocks calendar (free web page: defillama.com/unlocks/calendar), CoinGecko Free API, Binance Futures Public API

## Steps

1. Extract upcoming cliff unlocks (date, token count, USD value, recipient bucket: Team, VC/Investors, Ecosystem, Community).
2. Compute Unlock Impact Ratios: (a) % of Circulating Supply = Unlock_Tokens / Circ_Supply, and (b) Days-of-Volume Absorption = Unlock_USD / 30d_Avg_Daily_Spot_Volume.
3. Weight Selling Propensity by Recipient: Private VC/Seed investors (> 5x in profit) = High sell weight (0.8-1.0); Team/Advisors = Medium (0.4-0.6); Ecosystem/Treasury grants = Low immediate dump (0.1-0.3).
4. Check Crowded-Short Trap Risk: inspect perp funding rate and Open Interest 7-14 days prior to unlock. If funding is already deeply negative (< -30% APR) and OI surged, retail is overcrowded short—warn of a violent pre-unlock short squeeze.
5. Map the historical unlock price rhythm: T-30 to T-7 days (anticipation weakness), T-3 to T+1 (liquidity event / potential short-squeeze), T+7 to T+21 (post-overhang relief rally once selling clears).

## What to give back

- | Token | Unlock Date | Recipient | Unlock USD | % Circ Supply | Days of ADV | Current Funding | Trade Bias |
- Top High-Impact Unlocks Playbook: Pre-Unlock Short Window vs Crowded-Short Squeeze Warning.

## Rules

- Never short an unlock on the exact unlock day when perp funding is already deeply negative—smart money front-runs unlocks 2-4 weeks early and squeezes late shorts on unlock day.
- Distinguish OTC-hedged VC unlocks (where VCs already shorted perps weeks earlier, so the actual unlock merely closes their hedge with neutral/bullish spot impact).
- Verify exact circulating supply denominator; exclude burned or permanently staked supply.

## Example

```text
Run token-unlock-dilution-analyzer on the top 10 cliff unlocks in the next 30 days from the DefiLlama unlocks calendar. Compute % of circulating supply, Days-of-ADV absorption, recipient sell propensity, and check Binance perp funding for crowded-short squeeze risk.
```
