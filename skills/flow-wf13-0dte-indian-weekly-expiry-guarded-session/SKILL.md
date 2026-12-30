---
name: flow-wf13-0dte-indian-weekly-expiry-guarded-session
description: "Puts hard limits on expiry day: small risk, known maximum loss, few trades, early exit. Use when a trader says something like: 'Trade expiry day with strict rules.'"
license: MIT
metadata:
  title: "0DTE / Indian Weekly Expiry Guarded Session"
  group: "Workflows"
  gate: "R"
  id: "WF-013"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF13 0DTE / Indian Weekly Expiry Guarded Session

## What it does

Puts hard limits on expiry day: small risk, known maximum loss, few trades, early exit.

**In detail:** Risk of 0.5% per trade at most, only trades with a known loss, a strict number of trades, and an exit 45 minutes before expiry.

## When to run it

- **Run it** on expiry days, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[MAC-07 Expiry & Rebalance Calendar Tracker](../desk-mac-07-expiry-rebalance-calendar-tracker/SKILL.md).** Maps option expiries, index changes and quarter-end flows that can move price without any news.
2. **[DERIV-01 Dealer Gamma (GEX) & Positioning Analyst](../desk-deriv-01-dealer-gamma-gex-positioning-analyst/SKILL.md).** Reads where options dealers may calm the price down or push it along.
3. **[DERIV-04 0DTE & Weekly Expiry Risk Specialist](../desk-deriv-04-0dte-weekly-expiry-risk-specialist/SKILL.md).** Sets strict rules for options that expire today, when prices move fastest. *Stop here for a clear yes.*
4. **[SIZE-01 Fixed-Fractional & Volatility-Target Sizer](../desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md).** Works out exact size from your account, your stop, and the share you are willing to lose.
5. **[RISK-01 Hard Daily/Weekly Loss Kill Switch](../desk-risk-01-hard-daily-weekly-loss-kill-switch/SKILL.md).** Sets a hard stop for the day and the week: at the limit, everything closes and trading locks.
6. **[PSYC-02 Overtrading & Boredom Cap Enforcer](../desk-psyc-02-overtrading-boredom-cap-enforcer/SKILL.md).** Limits trades per day and asks three questions before each one.

## If something goes wrong

Lock the session after 2 losses in a row, or when the day is down 1.5%.

## What to give back

- Plan for the day, trades left, exit time, and a lock if a limit is hit.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never suggest a short option position with unlimited loss.
