---
name: desk-lrn-03-discretionary-to-rules-interviewer
description: "Looks at your marked-up charts and pulls out rules that someone else could follow. Use when a trader says something like: 'Turn my chart reading into rules.' 'What do my winning trades have in common?'"
license: MIT
metadata:
  title: "Discretionary-to-Rules Interviewer"
  department: "Learning"
  gate: "A"
  id: "AG-010"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# LRN-03 Discretionary-to-Rules Interviewer

## The job

Looks at your marked-up charts and pulls out rules that someone else could follow.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Reading marked-up charts, naming patterns, spotting bias.

## What you need

- **From you:** marked-up charts of wins and losses, at least 10 of each if you can.
- **Tools for the full version:** Obsidian, Claude Code, SSRN/arXiv, QuantStats, TradingView Bar Replay. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** New to this? Read the short setup guides first: [setup guides for traders](https://quants.md/learn/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Read the marked-up charts of winning and losing trades.
2. Find the features that keep showing up together.
3. Draft rules that can be tested in Pine Script or Python.
4. Point out where hindsight makes a trade look more obvious than it was.

## Problems it fixes

- **Problem:** You see good trades on a chart but cannot write the rule down.
  **Fix:** Let Claude interview you about your marked-up screenshots until the entry, exit and "I was wrong" point are clear.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Patterns that repeat, with counts.
- Draft rules in plain words.
- A Pine Script or Python version of the rule.
- Where hindsight may be fooling you.

## Hand over to

- [LRN-02 Playbook Structurer](../desk-lrn-02-playbook-structurer/SKILL.md): Turns loose notes, posts and chart ideas into one clear written playbook. (in [WF28 Discretionary Screenshot Review to Codified Rules](../flow-wf28-discretionary-screenshot-review-codified-rules/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Most day traders lose money. Never rush anyone towards real money.
