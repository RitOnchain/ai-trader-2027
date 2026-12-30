---
name: resolution-rule-uma-auditor
description: "Forensically dissects prediction-market contract rules, resolution sources, timezone cutoffs, ambiguous language, and UMA Optimistic Oracle dispute/whale-voting risk before capital is risked. Use when a trader asks: Can I lose on a technicality?"
license: MIT
effort: xhigh
metadata:
  title: "Can I lose on a technicality?"
  category: "Polymarket"
  markets: "Polymarket"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Resolution-Rule & UMA Dispute Risk Auditor

**Can I lose on a technicality?** Reads the fine print and scores how clear the rules are.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the market's rules. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Audit the resolution rules on this Polymarket contract for hidden loopholes or UMA dispute traps."
- "Could this 96c 'safe bond' Polymarket trade get wrecked by a wording technicality?"
- "Check the exact resolution source, UTC deadline, and edge cases on this market."
- "Score this contract's resolution-dispute risk from 0 to 100 before I size up."

## What you need

- Full verbatim market title, description, resolution rules, and clarification addenda from Polymarket/Kalshi.
- **Free data:** Polymarket Market Rules API, UMA Optimistic Oracle Public Docs, Kalshi Contract Rulebooks

## Steps

1. Extract and verify the 6 Structural Rule Pillars: (1) Exact Authoritative Source (named URL/agency vs vague 'consensus of credible reporting'), (2) Exact Measurement Definition (metric, rounding, revised vs initial print), (3) Exact Timezone & Cutoff Timestamp (ET vs UTC vs local), (4) Early-Resolution Trigger, (5) Cancellation/Void/50-50 Rules, and (6) Prior Clarifications/Bulletin Updates.
2. Hunt for High-Risk Ambiguity Traps: subjective verbs ('announces', 'agrees', 'launches', 'controls'), undefined geographic/entity scope, preliminary vs final data revisions (e.g., BLS CPI initial release vs revised), and Binance/CoinGecko 1-minute candle wick vs close conventions.
3. Evaluate UMA Optimistic Oracle Risk (for Polymarket): assess whether ambiguous wording invites malicious proposer disputes, a payout delay of 4-6 days once a proposal is disputed (undisputed markets settle after a 2-hour challenge window), or DVM token-holder governance controversy.
4. Stress-Test 3 Adversarial Edge Cases: construct the 3 most plausible real-world scenarios where the intuitive 'winner' could actually lose on a technicality.
5. Assign a Resolution Clarity Score (0-100) and Risk Grade: CRYSTAL CLEAR (>= 85), MODERATE AMBIGUITY (60-84 — cap size), or RULE TRAP / DO NOT BOND (< 60).

## What to give back

- | Rule Pillar | Verbatim Contract Requirement | Ambiguity Risk | Notes |
- Top 3 Adversarial Edge Cases (How a 'Sure Thing' Could Resolve Against You).
- Resolution Clarity Score (0-100) & Safe Sizing Cap Recommendation.

## Rules

- Never buy 92c-98c 'near-certainty bonds' on markets with subjective wording ('credible reporting'); one technicality dispute erases 20 winning bonds.
- Always check Polymarket's 'Additional Context / Clarifications' section—administrators occasionally append clarifying notes that override casual reading.
- Verify whether crypto price markets resolve on Binance 1M candle High/Low vs Close (wick touches vs candle closes differ drastically).

## Example

```text
Run resolution-rule-uma-auditor on the pasted Polymarket contract description and rules. Dissect all 6 rule pillars, generate 3 adversarial technicality scenarios, and output the 0-100 Resolution Clarity Score.
```
