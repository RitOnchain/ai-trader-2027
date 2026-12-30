---
name: cross-platform-prediction-arb
description: "Detects YES+NO pairs that cost under $1.00 in total across Polymarket and Kalshi while auditing contract-equivalence traps (different resolution sources, deadlines, or tie rules). Use when a trader asks: Same bet, two prices"
license: MIT
effort: high
metadata:
  title: "Same bet, two prices"
  category: "Polymarket"
  markets: "Polymarket"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Cross-Platform Prediction Arbitrage (Polymarket / Kalshi / Manifold)

**Same bet, two prices** Finds Polymarket and Kalshi gaps, then checks the rules match.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a topic, or nothing. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan identical events on Polymarket and Kalshi where YES(Venue A) + NO(Venue B) < $0.97."
- "Verify whether this Polymarket vs Kalshi spread is a real arb or a resolution-definition trap."
- "Calculate net annualized arb yield after Kalshi fees, Polymarket spreads, and capital lockup."
- "Check multi-outcome mutually exclusive markets on Polymarket where sum of YES asks < $1.00."

## What you need

- Matched event pairs across Polymarket and Kalshi (or multi-outcome NegRisk event group on Polymarket), with L2 orderbook depths.
- **Free data:** Polymarket Gamma & CLOB API, Kalshi Public Trade API (api.elections.kalshi.com/trade-api/v2), Manifold Public API

## Steps

1. Fetch simultaneous L2 orderbooks for matched contracts on Polymarket CLOB and Kalshi public API.
2. Compute Total Cost (it pays $1.00 only if both contracts really settle on the same rules) = Ask_YES(Venue A) + Ask_NO(Venue B) + Kalshi_Taker_Fee + Polymarket_Slippage. Flag any pair with Total Cost <= $0.985 (Gross Arb >= 1.5%).
3. Also scan single-venue NegRisk multi-outcome groups (e.g., 'Who wins X?' with N mutually exclusive outcomes): flag if sum(Ask_YES_i) < $0.99 or sum(Ask_NO_i) < $(N-1) - 0.01.
4. Perform Mandatory Resolution-Equivalence Audit: compare word-for-word (1) exact official resolution authority (AP vs Reuters vs BLS vs official certification), (2) UTC deadline cutoff timestamp, (3) cancellation/postponement clause, and (4) edge-case tie/recount definitions.
5. Compute Executable Capacity (USD) = min(Depth_Venue_A, Depth_Venue_B) at prices preserving >= 1.0% net spread, and Annualized Yield = (Net_Arb_% ) * (365 / Days_to_Resolution).
6. Reject ANY cross-venue arb where wording divergence creates even a 2% chance both legs resolve NO (double-loss catastrophic basis risk).

## What to give back

- | Event | Buy YES Venue & Px | Buy NO Venue & Px | Total Cost | Net Arb % | Capacity ($) | Days | Ann. Yield | Equivalence Audit |
- Word-for-Word Resolution Diff Warning (Exact Differences Between Venue A & Venue B Rules).
- Leg-Execution Sequence (execute thinner/less-liquid book first with limit protection).

## Rules

- NEVER execute a cross-venue prediction arb without reading BOTH resolution rulebooks word-for-word; subtle wording differences (e.g., 'announced by Dec 31' vs 'signed into law by Dec 31') routinely cause double-losses.
- Account for Kalshi's non-linear fee curve (highest near 50c, lower near extremes) and withdrawal/deposit settlement latency.
- Check whether the market can resolve early vs lock capital until the final date.

## Example

```text
Run cross-platform-prediction-arb comparing top macro/CPI/Fed markets on Polymarket CLOB API and Kalshi public API. Compute net YES+NO cost after fees, executable depth, annualized yield, and perform a strict wording-equivalence diff.
```

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
