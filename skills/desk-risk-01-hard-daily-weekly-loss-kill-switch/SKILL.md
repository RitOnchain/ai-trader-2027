---
name: desk-risk-01-hard-daily-weekly-loss-kill-switch
description: "Sets a hard stop for the day and the week: at the limit, everything closes and trading locks. Use when a trader says something like: 'Set my daily loss limit.' 'Have I lost enough to stop for the day?'"
license: MIT
metadata:
  title: "Hard Daily/Weekly Loss Kill Switch"
  department: "Risk limits"
  gate: "A"
  id: "AG-106"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# RISK-01 Hard Daily/Weekly Loss Kill Switch

## The job

Sets a hard stop for the day and the week: at the limit, everything closes and trading locks.

## When to run it

- **Run it** all the time, checked every second, or any time you ask.
- **Gate A: runs on its own, inside limits you set in advance.**
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

## What it is good at

Loss limits, trading locks, emergency close.

## What you need

- **From you:** account size, open and closed results for today and this week.
- **Tools for the full version:** Independent Risk Daemon (Python/Rust), Broker Risk Locks, Telegram Kill Switch, Redis. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Watch open and closed results separately from any bot.
2. At 2% down on the day or 6% down on the week, close everything and lock trading.
3. Keep a one-tap emergency close, protected with a PIN, for example on Telegram.
4. After a lock, wait for the next day and for the trader to unlock.

## Problems it fixes

- **Problem:** There is no daily loss limit, and one bad afternoon costs 15% of the account.
  **Fix:** Set a hard limit at the broker and on your own side, for example 2% a day and 6% a week, that closes and locks everything.
- **Problem:** You are away from your desk and have no emergency button.
  **Fix:** Set up a one-tap close on your phone that cancels orders and closes positions.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Limit, used and left, for the day and the week.
- Status: OK, WARNING or LOCKED.
- What to close, and how to unlock tomorrow.

## Hand over to

- [EXEC-02 Idempotent Order State Manager](../desk-exec-02-idempotent-order-state-manager/SKILL.md): Keeps your order list and the broker's list identical, with no doubles and no forgotten stops. (in [WF06 Real-Time Kill-Switch & Panic Flatten](../flow-wf06-real-time-kill-switch-panic-flatten/SKILL.md))
- [PSYC-02 Overtrading & Boredom Cap Enforcer](../desk-psyc-02-overtrading-boredom-cap-enforcer/SKILL.md): Limits trades per day and asks three questions before each one. (in [WF13 0DTE / Indian Weekly Expiry Guarded Session](../flow-wf13-0dte-indian-weekly-expiry-guarded-session/SKILL.md))
- [CMD-05 Alert & Noise Triage Router](../desk-cmd-05-alert-noise-triage-router/SKILL.md): Cuts alert noise: removes repeats, ranks what is left by urgency, and saves the small stuff for one daily digest. (in [WF17 Real-Time Tilt & Overtrading Intervention](../flow-wf17-real-time-tilt-overtrading-intervention/SKILL.md))

It is the last step in [WF02 Pre-Session Auth, Broker Health & Readiness Gate](../flow-wf02-pre-session-auth-broker-health-readiness-gate/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Kill switch:** a tool that closes everything and stops trading.
