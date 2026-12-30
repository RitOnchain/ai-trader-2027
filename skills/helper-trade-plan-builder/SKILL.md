---
name: helper-trade-plan-builder
description: "Turns an idea into a complete written plan with entry, stop, targets, size and a checklist. Use when a trader says something like: 'Write a trade plan for this.' 'I want to buy this, plan it for me.'"
license: MIT
metadata:
  title: "Trade Plan Builder"
  group: "Everyday helpers"
  id: "SK-099"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Trade Plan Builder

Turns an idea into a complete written plan with entry, stop, targets, size and a checklist.

## When to use it

- "Write a trade plan for this."
- "I want to buy this, plan it for me."

## What you need

- Symbol, direction, thesis.
- Account equity, risk % per trade.
- Current price + ATR or bars.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Restate thesis in one sentence and the evidence for it.
2. Choose entry type (limit/stop) and exact level.
3. Set stop at structural invalidation; check it against 1.5 to 2 times ATR.
4. Set targets at next levels; compute R multiples.
5. Compute size = (account x risk %) / distance from entry to stop; round down.
6. Run pre-trade checklist: event risk, liquidity, correlation with open positions, spread.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Plan card, plus the same plan as JSON: symbol, side, entry, stop, targets, size, risk.
- Checklist with pass/fail.

## Rules

- Reject plans where the reward is under 1.5 times the risk, unless the trader insists.
- Never omit the stop.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Words used here

- **ATR:** average true range, the size of a normal bar or day; used to set stops.
- **R:** the money you risk on a trade; a 2R win is twice what you risked.
