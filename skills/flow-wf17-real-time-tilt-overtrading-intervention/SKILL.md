---
name: flow-wf17-real-time-tilt-overtrading-intervention
description: "Watches for fast re-entries, bigger size and too many trades, and locks the day when it sees them. Use when a trader says something like: 'Stop me when I tilt.'"
license: MIT
metadata:
  title: "Real-Time Tilt & Overtrading Intervention"
  group: "Workflows"
  gate: "A"
  id: "WF-017"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF17 Real-Time Tilt & Overtrading Intervention

## What it does

Watches for fast re-entries, bigger size and too many trades, and locks the day when it sees them.

**In detail:** Watches for quick re-entry after a loss, size above 1.5 times normal, or too many trades. It then locks trading for 2 hours or for the rest of the day, and records the reason.

## When to run it

- **Run it** all the time while you trade, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[PSYC-01 Real-Time Tilt & Revenge Detector](../desk-psyc-01-real-time-tilt-revenge-detector/SKILL.md).** Spots quick re-entries and jumps in size after a loss, and calls a break.
2. **[PSYC-02 Overtrading & Boredom Cap Enforcer](../desk-psyc-02-overtrading-boredom-cap-enforcer/SKILL.md).** Limits trades per day and asks three questions before each one.
3. **[PSYC-05 FOMO & Social-Media Detox Filter](../desk-psyc-05-fomo-social-media-detox-filter/SKILL.md).** Catches fear-of-missing-out trades and keeps noisy feeds away while you trade.
4. **[RISK-01 Hard Daily/Weekly Loss Kill Switch](../desk-risk-01-hard-daily-weekly-loss-kill-switch/SKILL.md).** Sets a hard stop for the day and the week: at the limit, everything closes and trading locks.
5. **[CMD-05 Alert & Noise Triage Router](../desk-cmd-05-alert-noise-triage-router/SKILL.md).** Cuts alert noise: removes repeats, ranks what is left by urgency, and saves the small stuff for one daily digest.

## If something goes wrong

The lock opens the next day, and only when the trader resets it. It cannot be switched off during the session.

## What to give back

- Your status, what set it off, and when you can trade again.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- If losses are hurting sleep, health, money for bills or family life, suggest stopping and talking to someone they trust or a professional.
