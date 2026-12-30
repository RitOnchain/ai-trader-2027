---
name: playbook-crypto-funding-rate-spot-perp-basis-carry-check
description: "Checks if a spot and perpetual futures funding trade still pays after fees, and when to get out. Use when a trader says something like: 'Is this funding rate worth it?' 'Check a cash and carry trade on ETH.'"
license: MIT
metadata:
  title: "Crypto Funding-Rate & Spot-Perp Basis Carry Check"
  group: "Playbooks"
  id: "PL-006"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Crypto Funding-Rate & Spot-Perp Basis Carry Check

Checks if a spot and perpetual futures funding trade still pays after fees, and when to get out.

## What you need

- The coin, for example BTC, ETH or SOL
- The exchanges you can use
- The amount you plan to use

Funding is a regular payment between buyers and sellers of perpetual futures (contracts with no end date). In this trade you buy the coin and short the perpetual, so price moves mostly cancel out and you collect funding when it is positive.

## Steps

1. **Get live numbers.** Spot price, perpetual mark price, next funding rate, and the average yearly funding over 7 and 30 days.
2. **Take off the fees.** Work out entry and exit fees for both legs, for maker and taker orders. Show how many days of funding it takes to break even.
3. **Test a sudden jump.** Check how close the short leg gets to liquidation if price moves 30% up or down. Keep at least three times the margin you need.
4. **Limit the exchange.** No more than 25% of your trading money at any one exchange.
5. **Set the exit.** Close both legs together if 24-hour funding falls under 5% a year, or turns negative three times in a row.

## What to give back

- Table: exchange, funding per year, fees, net per year, days to break even
- Both legs with size, margin and liquidation price
- Exit triggers
- What can go wrong: funding flips, one leg fails, the exchange has a problem

Then stop and ask for a clear yes. Both legs go in together or not at all.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
