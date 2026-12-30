---
name: drawdown-circuit-breaker-guardrails
description: "Designs automated, tiered drawdown throttling and hard circuit-breaker rules (Daily/Weekly/Monthly loss limits, consecutive-loss cool-offs, and anti-martingale recovery ladders) to prevent account blowups. Use when a trader asks: Stop me before I blow up"
license: MIT
effort: medium
metadata:
  title: "Stop me before I blow up"
  category: "Risk & journal"
  markets: "Stocks, Crypto, Futures, Forex, Options"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Daily / Weekly Drawdown Circuit-Breaker Guardrails

**Stop me before I blow up** Daily and weekly loss limits that cut your size in time.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: account size and risk. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Design a strict daily/weekly/monthly drawdown circuit-breaker policy for my $50K trading account."
- "Build an anti-martingale size-throttling ladder to recover cleanly from a -8% drawdown."
- "Generate a JSON/Python risk-guardrail config file my trading bot can enforce before every order."
- "I just lost 3 trades in a row—run my circuit-breaker checklist before I place another order."

## What you need

- Account balance ($), base risk per trade (%), max acceptable peak-to-trough drawdown (%), and trading style (scalp/day/swing).
- **Free data:** User Account Equity & Risk Rules, Broker API / Local Risk Config

## Steps

1. Establish 3 Hard Loss Circuit Breakers calibrated to base risk R: Daily Stop = -2.5R to -3.0R (mandatory platform lockout until next session), Weekly Stop = -5.0R to -6.0R (drop to paper/review until Monday), Monthly Stop = -10.0R (full system audit).
2. Design a 4-Tier Dynamic Anti-Martingale Throttle: (Tier 0: 0% to -4% DD = 1.0x Base Size), (Tier 1: -4% to -8% DD = 0.5x Size, A+ setups only), (Tier 2: -8% to -12% DD = 0.25x Size, max 1 trade/day), (Tier 3: > -12% DD = 0x Live Size, mandatory 5-day full forensic review).
3. Define Profit-Lock / Trailing Daily Giveback Rule: once intraday realized PnL reaches >= +3R, set a hard trailing daily equity floor (never give back more than 35% of peak intraday gains).
4. Add Consecutive-Loss Cooldown: 3 straight losses = mandatory 60-minute screen walkaway (intraday) or 48-hour pause (swing) to block tilt.
5. Export a machine-readable JSON guardrail policy + Python pre-trade validator function that rejects orders breaching any limit.

## What to give back

- | Drawdown Tier | Equity Band | Allowed Risk / Trade | Max Trades / Day | Mandatory Action |
- Daily/Weekly/Monthly Circuit-Breaker Table & Intraday Profit-Lock Rule.
- Machine-Readable risk_guardrails.json + Python Pre-Trade Gate Snippet.

## Rules

- NEVER increase position size after losses (Martingale) to 'make it back faster'—strictly cut size during drawdowns.
- Require broker-side hard daily loss limits (IBKR/Tradovate/Alpaca/exchange sub-account limits) rather than relying solely on willpower.
- Base all drawdown percentages on High-Water Mark (peak closed + open equity), not original starting deposit.

## Example

```text
Run drawdown-circuit-breaker-guardrails for a $100,000 intraday futures/crypto account with 0.75% base risk per trade and 10% hard max drawdown ceiling. Output the 4-tier anti-martingale ladder, profit-lock rules, and Python/JSON pre-trade validator.
```
