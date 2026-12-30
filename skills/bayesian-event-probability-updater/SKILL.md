---
name: bayesian-event-probability-updater
description: "Maintains a rigorous, auditable Bayesian probability tree for multi-stage events (Fed cuts, legislation, elections, ETF approvals, earnings) updating odds sequentially as each new piece of evidence arrives. Use when a trader asks: Update the odds on news"
license: MIT
effort: xhigh
metadata:
  title: "Update the odds on news"
  category: "Polymarket"
  markets: "Polymarket, Macro, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Event & Macro Bayesian Probability Updater

**Update the odds on news** Turns a headline into a new probability you can check.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the event and the news. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Build a Bayesian probability update model for this Polymarket macro/regulatory event."
- "Given this new CPI print / court ruling / poll, update my prior odds using exact Bayes' theorem."
- "Decompose this complex market into a conditional probability tree so I can spot market overreaction."
- "Calculate the likelihood ratio for this breaking headline and compare posterior odds to Polymarket."

## What you need

- Event hypothesis H, initial Prior Probability P(H) (anchored in base rate or pre-news market), and list of new evidence signals E_1..E_n.
- **Free data:** Polymarket CLOB API, FRED / BLS / Official Primary Releases

## Steps

1. Anchor Prior P(H) explicitly using historical base rates (reference class forecasting) or pre-news liquid market consensus.
2. For each independent evidence item E_i, explicitly estimate P(E_i | H) (likelihood of observing this signal if hypothesis is TRUE) and P(E_i | ~H) (likelihood if FALSE), deriving the Bayes Factor / Likelihood Ratio LR_i = P(E_i | H) / P(E_i | ~H).
3. Update sequentially in log-odds form to avoid arithmetic distortion: Posterior_Odds = Prior_Odds * LR_1 * LR_2 * ... * LR_n, then convert back P_post = Odds / (1 + Odds).
4. Decompose multi-step hurdles via Conditional Chain Multiplication (e.g., P(Law Passes) = P(Committee) * P(House | Committee) * P(Senate | House) * P(Signed | Senate)) to catch markets that ignore compounding hurdle decay.
5. Run Sensitivity Bounds: compute Low/Base/High posterior probabilities under +/-25% likelihood-ratio uncertainty to ensure edge persists across conservative assumptions.
6. Compare Posterior Probability against live Polymarket/Kalshi Ask to flag Buy YES, Buy NO, or Pass.

## What to give back

- | Evidence Step | P(E|H) | P(E|~H) | Likelihood Ratio | Updated Posterior P(H) |
- Sensitivity Range (Conservative / Base / Aggressive Posterior) vs Live Market Price.
- Actionable Trade Verdict & Next Catalyst That Would Flip the Thesis.

## Rules

- Beware double-counting correlated news items (e.g., 5 news outlets repeating the same single leak = 1 evidence item, not 5 independent LRs).
- Enforce Cromwell's Rule: never assign 0% or 100% priors/likelihoods before resolution—keep bounds within [1%, 99%].
- Clearly separate objective base-rate anchors from subjective likelihood estimates.

## Example

```text
Run bayesian-event-probability-updater for the Polymarket market 'Fed cuts 25bps at the next FOMC meeting'. Start from CME FedWatch prior, sequentially apply today's Core CPI surprise, payroll revision, and Fed Governor speech likelihood ratios, and compare to live CLOB odds.
```
