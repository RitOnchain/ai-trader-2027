---
name: desk-psyc-01-real-time-tilt-revenge-detector
description: "Spots quick re-entries and jumps in size after a loss, and calls a break. Use when a trader says something like: 'Am I revenge trading?' 'Stop me after a loss.'"
license: MIT
metadata:
  title: "Real-Time Tilt & Revenge Detector"
  department: "Mindset"
  gate: "A"
  id: "AG-127"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PSYC-01 Real-Time Tilt & Revenge Detector

## The job

Spots quick re-entries and jumps in size after a loss, and calls a break.

## When to run it

- **Run it** all the time, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

## What it is good at

Spotting tilt, enforcing breaks.

## What you need

- **From you:** today's trades with times and sizes.
- **Tools for the full version:** Telegram/CLI Check-in, Behavioral Telemetry Daemon, Broker Lockouts. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** On a phone? Copy a skill straight into Claude: [the 94 skills in tap-to-copy form](https://quants.md/opus-5.6/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Measure the time between a loss and the next entry.
2. Look for size above 1.5 times normal right after a loss.
3. Call a break of 2 hours, or for the rest of the day.
4. Save what set it off for the Sunday review.

## Problems it fixes

- **Problem:** You trade angry after a loss and give back a month of gains in 30 minutes.
  **Fix:** Watch for quick re-entries, size above 1.5 times normal, or 3 losses in a row, and lock trading for a while.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Status: CALM, WARNING or STOP.
- What set it off, with times.
- Length of the break.
- Note for Sunday's review.

## Hand over to

- [PSYC-02 Overtrading & Boredom Cap Enforcer](../desk-psyc-02-overtrading-boredom-cap-enforcer/SKILL.md): Limits trades per day and asks three questions before each one. (in [WF17 Real-Time Tilt & Overtrading Intervention](../flow-wf17-real-time-tilt-overtrading-intervention/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- If losses are hurting sleep, health, money for bills or family life, suggest stopping and talking to someone they trust or a professional.
