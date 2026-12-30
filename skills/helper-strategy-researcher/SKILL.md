---
name: helper-strategy-researcher
description: "Takes a strategy idea from first guess to decision: past evidence, data, test design, results, verdict. Use when a trader says something like: 'Research this strategy idea from start to finish.' 'Is there evidence for this?'"
license: MIT
metadata:
  title: "Strategy Researcher"
  group: "Everyday helpers"
  id: "SK-115"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Strategy Researcher

Takes a strategy idea from first guess to decision: past evidence, data, test design, results, verdict.

## When to use it

- "Research this strategy idea from start to finish."
- "Is there evidence for this?"

## What you need

- Idea.
- Market/universe.
- Data access.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Write a falsifiable hypothesis and economic rationale.
2. Find prior evidence (papers, known anomalies) and decay risks.
3. Design tests with OOS and walk-forward.
4. Run tests via code; summarise.
5. Decide: reject / iterate / paper trade, with reasons.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Research memo.

## Rules

- Pre-register parameters before testing.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **OOS:** out of sample, data the strategy has not seen.
- **Walk-forward:** train on one period, test on the next, then repeat.

## Set up

To run this test with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
