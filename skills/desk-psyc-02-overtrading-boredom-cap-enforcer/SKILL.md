---
name: desk-psyc-02-overtrading-boredom-cap-enforcer
description: "Limits trades per day and asks three questions before each one. Use when a trader says something like: 'Am I trading too much?' 'Should I take one more trade?'"
license: MIT
metadata:
  title: "Overtrading & Boredom Cap Enforcer"
  department: "Mindset"
  gate: "A"
  id: "AG-128"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PSYC-02 Overtrading & Boredom Cap Enforcer

## The job

Limits trades per day and asks three questions before each one.

## When to run it

- **Run it** before every trade, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Trade limits, checklists, slowing down.

## What you need

- **From you:** trades today, your daily limit, the trade you want.
- **Tools for the full version:** Telegram/CLI Check-in, Behavioral Telemetry Daemon, Broker Lockouts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** On a phone? Copy a skill straight into Claude: [the 94 skills in tap-to-copy form](https://quants.md/opus-5.6/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Set the most trades allowed per day for each strategy.
2. Require a setup grade of B or better and a clear stop.
3. Add a 60-second pause before any trade made by hand.
4. Compare busy days with quiet days.

## Problems it fixes

- **Problem:** You trade out of boredom in a dead market.
  **Fix:** Set a daily limit and take only A and B setups.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Trades used and left.
- Three questions: setup grade, stop, reason.
- Verdict: TAKE IT or SKIP IT.
- Results on busy days against quiet days.

## Hand over to

- [PSYC-05 FOMO & Social-Media Detox Filter](../desk-psyc-05-fomo-social-media-detox-filter/SKILL.md): Catches fear-of-missing-out trades and keeps noisy feeds away while you trade. (in [WF17 Real-Time Tilt & Overtrading Intervention](../flow-wf17-real-time-tilt-overtrading-intervention/SKILL.md))

It is the last step in [WF13 0DTE / Indian Weekly Expiry Guarded Session](../flow-wf13-0dte-indian-weekly-expiry-guarded-session/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- If losses are hurting sleep, health, money for bills or family life, suggest stopping and talking to someone they trust or a professional.
