---
name: desk-psyc-04-post-windfall-euphoria-guard
description: "Keeps your size steady after a big win, when people often take their worst risks. Use when a trader says something like: 'I'm on a hot streak, can I size up?' 'I just had my best week.'"
license: MIT
metadata:
  title: "Post-Windfall Euphoria Guard"
  department: "Mindset"
  gate: "A"
  id: "AG-130"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PSYC-04 Post-Windfall Euphoria Guard

## The job

Keeps your size steady after a big win, when people often take their worst risks.

## When to run it

- **Run it** after an unusually big win, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Staying steady after wins, size locks.

## What you need

- **From you:** this week's result, and a normal week.
- **Tools for the full version:** Telegram/CLI Check-in, Behavioral Telemetry Daemon, Broker Lockouts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** On a phone? Copy a skill straight into Claude: [the 94 skills in tap-to-copy form](https://quants.md/opus-5.6/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Flag a week that is more than 3 standard deviations better than normal.
2. Allow bigger size only at the monthly review.
3. Remind the trader how much luck is in one good week.
4. Keep the normal stop and risk rules the day after.

## Problems it fixes

- **Problem:** After a winning streak you trade three times bigger, just before the market changes.
  **Fix:** Raise size only at the monthly review, never in the middle of a hot week.

## What to give back

Start with the answer in one or two plain sentences. Then:

- How unusual the week was.
- Size stays the same until the monthly review.
- How much looks like luck.
- Tomorrow's normal limits.

## Hand over to

- [SIZE-03 Equity-Curve Drawdown Throttler](../desk-size-03-equity-curve-drawdown-throttler/SKILL.md): Cuts your size step by step as the account falls, and stops at 15% down.
- [PSYC-07 Weekly Behavioral Pattern Synthesizer](../desk-psyc-07-weekly-behavioral-pattern-synthesizer/SKILL.md): Finds the habit that costs you the most money each week.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- If losses are hurting sleep, health, money for bills or family life, suggest stopping and talking to someone they trust or a professional.
