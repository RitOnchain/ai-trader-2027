---
name: desk-lrn-04-coding-for-traders-tutor
description: "Explains trading code line by line, so you know what it does before it touches an account. Use when a trader says something like: 'Explain this trading code to me.' 'Is this AI-written bot safe to run?'"
license: MIT
metadata:
  title: "Coding-for-Traders Tutor"
  department: "Learning"
  gate: "A"
  id: "AG-011"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# LRN-04 Coding-for-Traders Tutor

## The job

Explains trading code line by line, so you know what it does before it touches an account.

## When to run it

- **Run it** when you have code you do not understand, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Walking through code, explaining errors, safe first runs.

## What you need

- **From you:** the code, and the error message if there is one.
- **Tools for the full version:** Obsidian, Claude Code, SSRN/arXiv, QuantStats, TradingView Bar Replay. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** New to this? Read the short setup guides first: [setup guides for traders](https://quants.md/learn/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Explain every line of the AI-written code.
2. Write the order rules as plain sentences that can be checked.
3. Teach the trader to read error messages.
4. Check that the trader knows how the kill switch works.

## Problems it fixes

- **Problem:** You don't code, so you feel locked out and pay for signal groups you cannot check.
  **Fix:** Use Claude with skill files like the ones in this library to write, test and check the code.

## What to give back

Start with the answer in one or two plain sentences. Then:

- What the code does, in plain words.
- Line-by-line table.
- Checks written as plain sentences.
- How to stop it in an emergency.

## Hand over to

- [CODE-04 Lookahead & Leakage Static Auditor](../desk-code-04-lookahead-leakage-static-auditor/SKILL.md): Searches the code for places where it looks into the future.
- [CODE-06 Edge-Case & Resilience Test Writer](../desk-code-06-edge-case-resilience-test-writer/SKILL.md): Writes tests for the ugly cases: missing prices, halts, half-filled orders and lost connections.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Most day traders lose money. Never rush anyone towards real money.

## Words used here

- **Kill switch:** a tool that closes everything and stops trading.
