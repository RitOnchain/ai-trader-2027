---
name: playbook-weekly-sunday-edge-attribution-strategy-retirement
description: "A weekly review that finds what made and lost money, spots fading strategies, and sets three jobs for next week. Use when a trader says something like: 'Do my weekly trading review.' 'Which of my strategies should I drop?'"
license: MIT
metadata:
  title: "Weekly Sunday Edge Attribution & Strategy Retirement Review"
  group: "Playbooks"
  id: "PL-008"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Weekly Sunday Edge Attribution & Strategy Retirement Review

A weekly review that finds what made and lost money, spots fading strategies, and sets three jobs for next week.

## What you need

- The last 7 days and the last 90 days of trades
- The account history of each live strategy
- A benchmark: SPY, Nifty or Bitcoin

## Steps

1. **Slice the results.** Net profit or loss, win rate, profit factor (money won divided by money lost) and average result per trade, split by strategy, setup, market, hour and kind of market.
2. **Find the leak.** Name the one setup, hour or habit that hurt most in the last 30 days. Show what the result would have been without it.
3. **Check for fading.** Compare the last 30 and 60 trades of each live strategy with the range its backtest promised. A drift test such as CUSUM helps here. A strategy that falls outside the range goes back to paper.
4. **Compare with doing nothing.** Put your result after fees next to the index and to T-bills.
5. **Pick three jobs.** One leak to stop, one thing that works to keep doing, one idea to test.

## What to give back

- The week in three honest sentences
- Table by setup and hour, with the number of trades in each
- Strategy table: keep, watch, or back to paper
- You against the index
- Next week's three jobs

If a group has fewer than 20 trades, say that it is too small to judge.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
