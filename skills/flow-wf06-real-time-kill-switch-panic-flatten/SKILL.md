---
name: flow-wf06-real-time-kill-switch-panic-flatten
description: "Cancels orders, closes positions and locks trading when the daily loss limit is hit or you press the panic button. Use when a trader says something like: 'Stop everything now.'"
license: MIT
metadata:
  title: "Real-Time Kill-Switch & Panic Flatten"
  group: "Workflows"
  gate: "A"
  id: "WF-006"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF06 Real-Time Kill-Switch & Panic Flatten

## What it does

Cancels orders, closes positions and locks trading when the daily loss limit is hit or you press the panic button.

**In detail:** Runs when the day's loss reaches 2%, or when you press the button. It cancels all waiting orders, closes open positions, and blocks new trades until the next session.

## When to run it

- **Run it** when the day's loss reaches 2%, or when you say stop.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[RISK-01 Hard Daily/Weekly Loss Kill Switch](../desk-risk-01-hard-daily-weekly-loss-kill-switch/SKILL.md).** Sets a hard stop for the day and the week: at the limit, everything closes and trading locks.
2. **[EXEC-02 Idempotent Order State Manager](../desk-exec-02-idempotent-order-state-manager/SKILL.md).** Keeps your order list and the broker's list identical, with no doubles and no forgotten stops.
3. **[CMD-05 Alert & Noise Triage Router](../desk-cmd-05-alert-noise-triage-router/SKILL.md).** Cuts alert noise: removes repeats, ranks what is left by urgency, and saves the small stuff for one daily digest.
4. **[PSYC-06 Loss-Recovery & Drawdown Coach](../desk-psyc-06-loss-recovery-drawdown-coach/SKILL.md).** Walks you back to trading after a heavy loss, in small steps. *Stop here for a clear yes.*
5. **[CMD-07 Incident & Post-Mortem Lead](../desk-cmd-07-incident-post-mortem-lead/SKILL.md).** Works out what went wrong after an outage, a bad fill or a broken limit, without blame, and sets one fix. *Stop here for a clear yes.*

## If something goes wrong

If the main connection fails, use the backup one, and send a text message telling the trader to close by hand.

## What to give back

- Confirmation that nothing is open, the size of the loss, and when trading can restart.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
