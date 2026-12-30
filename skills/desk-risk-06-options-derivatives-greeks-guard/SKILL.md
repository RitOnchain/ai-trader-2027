---
name: desk-risk-06-options-derivatives-greeks-guard
description: "Adds up the risk of all your options in one place. Use when a trader says something like: 'What is my total options risk?' 'Could I be assigned?'"
license: MIT
metadata:
  title: "Options & Derivatives Greeks Guard"
  department: "Risk limits"
  gate: "A"
  id: "AG-111"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# RISK-06 Options & Derivatives Greeks Guard

## The job

Adds up the risk of all your options in one place.

## When to run it

- **Run it** all the time while you hold options, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Adding up Greeks, expiry risk, hard caps.

## What you need

- **From you:** option positions, and prices now.
- **Tools for the full version:** Independent Risk Daemon (Python/Rust), Broker Risk Locks, Telegram Kill Switch, Redis. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Add up the Greeks across all option and perp positions.
2. Cap short gamma and any position with an open-ended loss.
3. Warn 24 hours before an option in the money expires, since you may be assigned.
4. Block short options with unlimited loss unless you switch them on yourself.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: delta, gamma, vega, theta, limit, status.
- Contracts that could be assigned in 24 hours.
- Positions with unlimited loss, blocked.

## Hand over to

- [SIZE-01 Fixed-Fractional & Volatility-Target Sizer](../desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md): Works out exact size from your account, your stop, and the share you are willing to lose. (in [WF12 Options Defined-Risk Spread & GEX Workflow](../flow-wf12-options-defined-risk-spread-gex-workflow/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Greeks:** numbers that show how an option's price reacts to price (delta, gamma), volatility (vega) and time (theta).
- **Kill switch:** a tool that closes everything and stops trading.
- **Perp:** a crypto futures contract with no end date.
