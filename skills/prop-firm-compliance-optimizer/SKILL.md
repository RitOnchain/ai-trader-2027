---
name: prop-firm-compliance-optimizer
description: "Models exact evaluation and funded-account survival math for futures/FX prop firms—optimizing risk-per-trade for trailing intraday vs EOD drawdown rules, consistency caps, and payout buffer milestones. Use when a trader asks: Plan my prop firm challenge"
license: MIT
effort: high
metadata:
  title: "Plan my prop firm challenge"
  category: "Risk & journal"
  markets: "Futures, Forex, Crypto, Stocks"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Prop-Firm Rule Compliance & Payout Optimizer

**Plan my prop firm challenge** The right risk per trade for your real drawdown limit.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the firm's rules. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Optimize my risk-per-trade to pass a $50K futures prop eval with a $2,000 trailing drawdown and $3,000 profit target."
- "Calculate my exact max contract size under a 30% single-day consistency rule and EOD drawdown."
- "Build a payout-extraction roadmap that locks in the trailing drawdown at breakeven safely."
- "Compare the true expected cost-per-payout between these two prop-firm rulebooks."

## What you need

- Account size, Profit Target ($), Max Drawdown ($) & Type (Intraday Unrealized Trailing vs End-of-Day Trailing vs Static), Daily Loss Limit ($), Consistency Rule (e.g., max 30% of profit in one day), and trader's Win Rate & R:R.
- **Free data:** User Prop-Firm Rulebook Parameters, Monte Carlo Pass-Rate Modeling

## Steps

1. Recalculate True Effective Account Capital: a '$50K prop account' with a $2,000 trailing drawdown is mathematically a $2,000 trading account—compute all risk percentages strictly as % of the $2,000 drawdown cushion, NEVER the nominal $50K!
2. Flag Intraday Unrealized Trailing Drawdown Traps: show how letting a +$1,200 open winner retrace to +$200 permanently burns $1,000 of trailing drawdown buffer—enforce hard scale-outs/auto-BE rules.
3. Enforce Consistency-Rule Daily Profit Caps: e.g., if profit target is $3,000 and max single-day profit share is 30%, set a hard Automated Daily Profit Lock at $850-$880 so one lucky day doesn't inflate the required total target.
4. Compute Optimal Per-Trade Risk ($) via Monte Carlo to maximize Pass Probability / Evaluation Fee ROI without violating daily loss limits (typically 5%-10% of the drawdown cushion = $100-$200 per trade on a $2K DD).
5. Design the 3-Phase Funded Survival Ladder: Phase 1 (Build safety buffer to lock trailing DD at $0), Phase 2 (Harvest recurring payouts while keeping 10R cushion), Phase 3 (Scale into personal live brokerage capital).

## What to give back

- | Prop Rule Parameter | Stated Rule | True Mathematical Constraint | Hard Guardrail Setting |
- Optimal Per-Trade Risk ($), Max Contracts (ES/MES/NQ/MNQ), Daily Loss Lock, and Daily Profit Consistency Cap.
- 3-Phase Funded Buffer & Payout Extraction Roadmap.

## Rules

- NEVER size off the marketing 'nominal account size' ($50K/$150K); ALWAYS size off the real Max Drawdown Cushion ($2K/$4.5K).
- Verify news-trading restrictions (e.g., no entries/exits +/- 2 minutes around CPI/FOMC/NFP) and weekend-hold bans before trading.
- Warn explicitly about payout-denial clauses (micro-scalping < 10s, copy-trading limits, hedging across accounts).

## Example

```text
Run prop-firm-compliance-optimizer for a $50,000 futures prop account with $3,000 profit target, $2,000 EOD trailing drawdown, $1,000 daily loss limit, and 30% consistency rule, given a 50% win rate and 1.8R payoff. Output exact risk $, MNQ/MES caps, and payout roadmap.
```
