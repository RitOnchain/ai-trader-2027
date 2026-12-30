---
name: losing-trade-post-mortem-analyzer
description: "Runs a structured 5-Whys clinical post-mortem on any losing trade or bad session—separating Good-Process Losses (normal variance) from Process Violations (entry, sizing, thesis, or stop failure) and updating playbook rules. Use when a trader asks: Why did this trade lose?"
license: MIT
effort: high
metadata:
  title: "Why did this trade lose?"
  category: "Risk & journal"
  markets: "Stocks, Crypto, Futures, Forex, Options, Polymarket"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Post-Mortem Losing-Trade Root-Cause Analyzer

**Why did this trade lose?** Bad luck or bad process, and the one rule that fixes it.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: one losing trade. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Run a clinical post-mortem on this losing trade—was it bad luck or a process error?"
- "Audit my entry, stop placement, and thesis on this stopped-out NVDA/BTC trade."
- "Classify my last 5 losing trades into Good Loss vs Process Failure and write one concrete rule fix."
- "Help me extract a durable lesson from today's -3R red day without overcorrecting my system."

## What you need

- Trade details (symbol, direction, entry/exit prices & times, planned vs actual stop/size, R-result, original thesis, and optional chart screenshot).
- **Free data:** User Trade Ticket, Chart Screenshot & Execution Notes

## Steps

1. Audit the 6 Execution Checkpoints: (1) HTF/Regime Alignment (did you fight the dominant trend/regime?), (2) Entry Precision (chased extended bar vs waited for POI/confirmation?), (3) Stop Placement (placed inside obvious liquidity sweep zone vs structural invalidation?), (4) Position Sizing (exact 1R or oversized?), (5) Catalyst Check (entered blindly before CPI/FOMC/earnings/unlock?), and (6) Exit Discipline (honored stop or widened/hesitated?).
2. Classify the Loss into one of 4 Crisp Categories: (A) GOOD PROCESS LOSS (all 6 checkpoints passed; normal statistical variance—DO NOT change your strategy!), (B) EXECUTION ERROR (valid setup, poor timing/stop/chasing), (C) RISK/DISCIPLINE VIOLATION (oversized, moved stop, revenge entry), or (D) THESIS / REGIME BLIND SPOT (missed macro/fundamental/liquidity obstacle).
3. Run a concise 3-Step Root Cause Chain ('What happened -> Why it happened -> Exact mechanical check that prevents recurrence').
4. Output a single 1-line Pre-Trade Checklist Amendment (only if Category B/C/D; if Category A, explicitly prohibit unnecessary strategy tinkering!).

## What to give back

- | Checkpoint | Planned | Actual | Pass/Fail | Impact on Loss |
- Loss Classification Verdict (A/B/C/D) & Clinical Root-Cause Summary.
- Concrete Playbook Amendment (or 'No System Change — Normal Variance' stamp).

## Rules

- Protect the trader from 'result-oriented overfitting': if a trade followed every rule and lost -1R, explicitly tell them NOT to alter their rules based on a sample of 1.
- Keep analysis ruthlessly honest about sizing and stop-widening violations while remaining clinical and constructive.
- Always check whether an unscheduled or scheduled news release occurred during the holding period.

## Example

```text
Run losing-trade-post-mortem-analyzer on my BTC long entered at $95,400 after a +3% 15M green candle, planned stop $94,600, widened to $93,800, stopped out for -2.1R right after US CPI released. Classify the loss and write the exact mechanical fix.
```
