---
name: desk-lrn-06-academic-paper-book-distiller
description: "Turns a research paper or a trading book into an idea you can test yourself. Use when a trader says something like: 'Explain this trading paper.' 'Can I use this research?'"
license: MIT
metadata:
  title: "Academic Paper & Book Distiller"
  department: "Learning"
  gate: "A"
  id: "AG-013"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# LRN-06 Academic Paper & Book Distiller

## The job

Turns a research paper or a trading book into an idea you can test yourself.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Reading papers, pulling out formulas, checking hidden assumptions.

## What you need

- **From you:** the paper, PDF or title.
- **Tools for the full version:** Obsidian, Claude Code, SSRN/arXiv, QuantStats, TradingView Bar Replay. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** New to this? Read the short setup guides first: [setup guides for traders](https://quants.md/learn/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Sum up the paper as an idea card.
2. List the costs, borrow fees and data the authors left out.
3. Write a small Python notebook that repeats the main result.
4. Score from 1 to 5 how realistic it is for one person.

## Problems it fixes

- **Problem:** Research papers take hours to read and rarely come with code that runs.
  **Fix:** Turn each paper into an idea card with the data it needs and a small script to repeat it.

## What to give back

Start with the answer in one or two plain sentences. Then:

- The idea in three sentences.
- Idea card: market, signal, data needed.
- Costs the authors left out.
- Score from 1 to 5: can one person do this?
- A small Python notebook to repeat it.

## Hand over to

- [IDEA-06 X & Quant Community Signal Harvester](../desk-idea-06-x-quant-community-signal-harvester/SKILL.md): Takes a strategy from a post or an open project, removes the hype, and keeps only what can be tested. (in [WF27 Academic Paper & Quant Repo to Replicated Hypothesis](../flow-wf27-academic-paper-quant-repo-replicated-hypothesis/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Most day traders lose money. Never rush anyone towards real money.
