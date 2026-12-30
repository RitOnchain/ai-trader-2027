---
name: flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop
description: "Finds high funding on perpetual futures, checks what is left after fees, sizes both legs and watches for the exit. Use when a trader says something like: 'Is there a funding trade worth doing?'"
license: MIT
metadata:
  title: "Crypto Funding Rate & Spot-Perp Basis Carry Loop"
  group: "Workflows"
  gate: "R"
  id: "WF-011"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF11 Crypto Funding Rate & Spot-Perp Basis Carry Loop

## What it does

Finds high funding on perpetual futures, checks what is left after fees, sizes both legs and watches for the exit.

**In detail:** Looks for funding above 30% a year on exchanges such as Hyperliquid and dYdX, checks what is left after fees, plans the spot buy and the perp short together with separate margin, and watches for funding that flips.

## When to run it

- **Run it** every 15 minutes, or when you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[SCRN-04 Crypto Funding & Basis Radar](../desk-scrn-04-crypto-funding-basis-radar/SKILL.md).** Scans perpetual futures across exchanges for extreme funding and wide price gaps against spot.
2. **[DERIV-05 Crypto Perp Basis & Funding Arb Specialist](../desk-deriv-05-crypto-perp-basis-funding-arb-specialist/SKILL.md).** Works out what is left from a funding trade after fees, and when to get out. *Stop here for a clear yes.*
3. **[FUND-04 On-Chain & Protocol Fundamentals Analyst](../desk-fund-04-on-chain-protocol-fundamentals-analyst/SKILL.md).** Judges a crypto project by fees, users and supply, not by hype.
4. **[RISK-04 Margin, Leverage & Liquidation Guard](../desk-risk-04-margin-leverage-liquidation-guard/SKILL.md).** Watches margin and leverage, so one bad position cannot take the whole account.
5. **[EXEC-03 Multi-Leg & Hedge Coordinator](../desk-exec-03-multi-leg-hedge-coordinator/SKILL.md).** Coordinates trades with two or more parts, so you are not left holding half. *Stop here for a clear yes.*
6. **[EXEC-02 Idempotent Order State Manager](../desk-exec-02-idempotent-order-state-manager/SKILL.md).** Keeps your order list and the broker's list identical, with no doubles and no forgotten stops.

## If something goes wrong

Close both legs together if funding stays negative 3 times in a row.

## What to give back

- Funding table after fees, and two matched legs waiting for your yes.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.

## Words used here

- **Funding:** a regular payment between buyers and sellers of perpetual futures.
- **Perp:** a crypto futures contract with no end date.
