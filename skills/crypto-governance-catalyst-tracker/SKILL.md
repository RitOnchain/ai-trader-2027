---
name: crypto-governance-catalyst-tracker
description: "Scans live DAO governance proposals (fee switches, token burns, buybacks, emission cuts, chain migrations) and upcoming mainnet upgrades to capture 'buy-the-proposal, sell-the-execution' catalysts. Use when a trader asks: Which vote moves the price?"
license: MIT
effort: medium
metadata:
  title: "Which vote moves the price?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Crypto Governance Proposal & Catalyst Event Tracker

**Which vote moves the price?** Finds fee switches, burns and buybacks before the vote closes.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a few protocols. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan Snapshot governance proposals for AAVE, UNI, ARB, and ENA for fee-switch or buyback votes."
- "Analyze the tokenomic impact of this live governance proposal before voting closes."
- "Build a 30-day crypto catalyst calendar (mainnet upgrades, fee switches, token merges) with trade plans."
- "Check voting quorum and whale voting alignment on this proposal."

## What you need

- Protocol/DAO list or specific Snapshot/Tally proposal text/URL, plus token market cap and 30d volume.
- **Free data:** Snapshot GraphQL Free API, Tally Public Governance Pages, DefiLlama / Project GitHub Releases

## Steps

1. Query Snapshot GraphQL public API (hub.snapshot.org/graphql) or ingest proposal text to extract: Proposal Title, Category (Fee Switch / Buyback / Emission Cut / Treasury Spend / Merger), Voting Start/End UTC, Quorum status, and Current For/Against vote split.
2. Quantify Direct Supply-Demand Impact: estimate annualized USD buyback/burn pressure or emission reduction as % of current Circulating Market Cap and % of 30d daily spot volume.
3. Classify Catalyst Grade: Tier-1 Structural Re-Rating (direct revenue-to-tokenholder fee switch or > 30% emission cut), Tier-2 Narrative Boost (v4 upgrade, L2 launch, RWA partnership), Tier-3 Noise/Dilutive (treasury grant spend, marketing budget).
4. Assess Priced-In Risk: check trailing 14-day token return vs BTC and perp funding rate; if token already rallied +45% into the temperature check, flag 'Sell-the-Pass' risk.
5. Define exact Event Trade Windows: Pre-Vote Accumulation (temperature check -> formal vote), Vote-Close Volatility, and Execution Implementation.

## What to give back

- | Protocol | Proposal / Catalyst | Vote Close (UTC) | Quorum / Pass Odds | Est. Supply Impact | Catalyst Tier | Priced-In Risk |
- Top 3 Actionable Catalyst Trade Plans (Entry Window, Confirmation, Exit Before/After Implementation).

## Rules

- Distinguish non-binding forum 'Temperature Checks' from binding on-chain execution votes; many viral proposals stall for months before implementation.
- Check top-5 delegate wallet votes—a single whale delegate voting in the final hour frequently flips outcomes.
- Never buy dilutive treasury-grant proposals thinking 'governance activity = bullish'.

## Example

```text
Run crypto-governance-catalyst-tracker querying Snapshot public GraphQL for active proposals across Aave, Uniswap, Arbitrum, and Lido. Quantify tokenomic impact, quorum/pass odds, and rank tradeable catalysts.
```
