---
name: playbook-pre-market-1-page-morning-desk-brief
description: "Builds a one-page brief 45 minutes before your market opens, from live data only. Use when a trader says something like: 'Write my morning brief.' 'What do I need to know before the open?'"
license: MIT
metadata:
  title: "Pre-Market 1-Page Morning Desk Brief"
  group: "Playbooks"
  id: "PL-002"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Pre-Market 1-Page Morning Desk Brief

Builds a one-page brief 45 minutes before your market opens, from live data only.

## When to run it

45 minutes before your market opens. Never recall a price from memory. Get it live from a connected data source, or ask for a screenshot.

## Steps

1. **Overnight moves.** Get index futures (S&P, Nasdaq, Gift Nifty, DAX, Nikkei), the dollar index, the US 10-year yield, gold, oil and Bitcoin.
2. **News times.** List today's big releases (Fed, CPI, jobs, RBI, ECB, earnings) and write the exact no-trade windows in the trader's local time.
3. **Kind of market.** Read VIX, India VIX or 20-day volatility. Pick a size multiplier: 0.5x when wild, 1.0x when normal, 1.25x when calm.
4. **Option levels.** If the trader trades indices or options, add the main call wall, put wall and flip level (prices where option dealers may slow a move or push it along).
5. **Setups.** Load up to 10 names from last night's scan. For each: bigger trend, exact trigger, the stop that proves it wrong, one ATR (normal daily range), and the size for 0.5% risk.
6. **You.** Ask for three quick scores from 1 to 5: sleep, stress, focus. If the score is under 3, suggest half size or paper only.

## What to give back

One page, under 400 words:

- Today in three lines
- No-trade windows
- Market label and size multiplier
- Setup table: ticker, trend, trigger, stop, size
- One risk to watch

No hype and no predictions.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
