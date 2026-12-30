---
name: playbook-options-defined-risk-spread-iv-crush-gate
description: "Builds an options spread with a known maximum loss and checks for the drop in option prices after an event. Use when a trader says something like: 'Build me an options spread.' 'Is it too late to buy options before earnings?'"
license: MIT
metadata:
  title: "Options Defined-Risk Spread & IV-Crush Gate"
  group: "Playbooks"
  id: "PL-005"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Options Defined-Risk Spread & IV-Crush Gate

Builds an options spread with a known maximum loss and checks for the drop in option prices after an event.

## The one hard rule

Never suggest a short option position with unlimited loss. Use a live option chain only, never remembered prices.

## What you need

- Ticker
- Your view: up, down, sideways, or a big move
- How long you want to hold
- The most you can lose (0.5 to 1% of the account is the range used here)

## Steps

1. **Is volatility high or low?** Get the IV rank (how today's option prices compare with the past year), 20-day real volatility, 30-day implied volatility, and the date of the next earnings report or big release.
2. **Is there an event before expiry?** If yes, compare the move that options expect (the price of the at-the-money straddle) with the real moves of the last eight quarters. Warn clearly that option prices often drop right after the event.
3. **Keep only strikes you can trade.** Open interest of 500 or more, and a bid-ask spread of 5% of the option's price or less.
4. **Build two candidates** that fit: for example a debit spread, a credit spread, a calendar or an iron condor. The most you can lose must be known for both.
5. **Set the exit now.** For example: close at half of the maximum gain, at the full planned loss, or 45 minutes before expiry.

## What to give back

| | Candidate 1 | Candidate 2 |
|---|---|---|
| Legs | | |
| Cost or credit | | |
| Maximum gain | | |
| Maximum loss | | |
| Breakeven | | |
| Chance of profit (estimate) | | |
| Delta, theta, vega | | |
| Exit rule | | |

Then say which one fits the view better, and why. Draft the order and ask for a clear yes. Never send it yourself.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
