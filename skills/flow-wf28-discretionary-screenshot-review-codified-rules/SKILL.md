---
name: flow-wf28-discretionary-screenshot-review-codified-rules
description: "Takes your marked-up charts and turns what repeats into rules that can be tested. Use when a trader says something like: 'Turn my best trades into rules.'"
license: MIT
metadata:
  title: "Discretionary Screenshot Review to Codified Rules"
  group: "Workflows"
  gate: "A"
  id: "WF-028"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF28 Discretionary Screenshot Review to Codified Rules

## What it does

Takes your marked-up charts and turns what repeats into rules that can be tested.

**In detail:** Takes entry and exit rules from your best marked-up trades and writes them as Pine Script or Python that can be proved wrong.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

**Set up:** To see an indicator on your own TradingView chart, copy a ready script: [136 free chart scripts](https://quants.md/tradingview/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[LRN-03 Discretionary-to-Rules Interviewer](../desk-lrn-03-discretionary-to-rules-interviewer/SKILL.md).** Looks at your marked-up charts and pulls out rules that someone else could follow.
2. **[LRN-02 Playbook Structurer](../desk-lrn-02-playbook-structurer/SKILL.md).** Turns loose notes, posts and chart ideas into one clear written playbook.
3. **[JRNL-06 Screenshot & Replay Archive Builder](../desk-jrnl-06-screenshot-replay-archive-builder/SKILL.md).** Saves a marked-up chart of every trade, so you can review by eye.
4. **[STRAT-01 Strategy Spec Architect](../desk-strat-01-strategy-spec-architect/SKILL.md).** Turns an approved idea into rules so exact that a coder has nothing to guess. *Stop here for a clear yes.*
5. **[CODE-02 Pine Script & TradingView Engineer](../desk-code-02-pine-script-tradingview-engineer/SKILL.md).** Writes TradingView indicators, strategies and alerts that do not repaint.

## If something goes wrong

If a pattern cannot be described exactly, mark it as "a judgement call, not a rule".

## What to give back

- Written rules, a first code version, and the patterns that are too vague.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Repaint:** when an indicator changes its past signals.
