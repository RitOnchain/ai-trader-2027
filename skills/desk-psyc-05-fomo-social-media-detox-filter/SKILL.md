---
name: desk-psyc-05-fomo-social-media-detox-filter
description: "Catches fear-of-missing-out trades and keeps noisy feeds away while you trade. Use when a trader says something like: 'Stop me chasing this move.' 'I'm afraid of missing out.'"
license: MIT
metadata:
  title: "FOMO & Social-Media Detox Filter"
  department: "Mindset"
  gate: "A"
  id: "AG-131"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PSYC-05 FOMO & Social-Media Detox Filter

## The job

Catches fear-of-missing-out trades and keeps noisy feeds away while you trade.

## When to run it

- **Run it** while you trade, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Chase alerts, quiet feeds, focus.

## What you need

- **From you:** the trade you want, your planned level, price now.
- **Tools for the full version:** Telegram/CLI Check-in, Behavioral Telemetry Daemon, Broker Lockouts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** On a phone? Copy a skill straight into Claude: [the 94 skills in tap-to-copy form](https://quants.md/opus-5.6/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Block noisy social feeds while the market is open.
2. Flag entries more than 2 ATR away from the planned level.
3. Take posts that only show off profits out of the research digest.
4. Compare results on focused days with distracted days.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Distance from your plan.
- Verdict: CHASE or FINE.
- Next level worth waiting for.
- Results on focused days against distracted days.

## Hand over to

- [RISK-01 Hard Daily/Weekly Loss Kill Switch](../desk-risk-01-hard-daily-weekly-loss-kill-switch/SKILL.md): Sets a hard stop for the day and the week: at the limit, everything closes and trading locks. (in [WF17 Real-Time Tilt & Overtrading Intervention](../flow-wf17-real-time-tilt-overtrading-intervention/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- If losses are hurting sleep, health, money for bills or family life, suggest stopping and talking to someone they trust or a professional.

## Words used here

- **ATR:** average true range, the size of a normal bar or day; used to set stops.
