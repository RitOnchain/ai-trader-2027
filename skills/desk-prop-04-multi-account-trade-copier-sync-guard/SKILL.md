---
name: desk-prop-04-multi-account-trade-copier-sync-guard
description: "Copies an approved trade across accounts and stops if one falls out of step. Use when a trader says something like: 'Copy my trade to all my accounts.' 'Why did one account not fill?'"
license: MIT
metadata:
  title: "Multi-Account Trade Copier & Sync Guard"
  department: "Prop firms"
  gate: "R"
  id: "AG-165"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# PROP-04 Multi-Account Trade Copier & Sync Guard

## The job

Copies an approved trade across accounts and stops if one falls out of step.

## When to run it

- **Run it** each time a trade is copied, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

## What it is good at

Copying trades, matching fills, quick stops.

## What you need

- **From you:** accounts, sizes, the approved trade.
- **Tools for the full version:** Firm Rule Engine (Topstep/Tradeify/MFF/FTMO), Trade Copier, Postgres Payout Tracker. You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Check that every linked account has the right symbol and size.
2. Compare fill prices between accounts.
3. Stop copying at once if any account rejects an order or falls out of step.
4. Keep the total risk across accounts inside your own limit.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: account, size, fill, difference.
- Total risk if they all lose.
- Status: RUNNING or HALTED.

## Hand over to

- [PROP-05 Payout Scheduling & Personal-Account Bridge](../desk-prop-05-payout-scheduling-personal-account-bridge/SKILL.md): Tells you when you can ask for a payout and how much cushion to leave. (in [WF23 Prop-Firm Evaluation & Funded-Account Guardrail Loop](../flow-wf23-prop-firm-evaluation-funded-account-guardrail-loop/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- For the automatic steps, the limits the trader set in advance count as that yes, and only inside the broker's or exchange's own tools. Claude never sets or changes those limits by itself.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Firms change their rules often. Check the firm's current rules on its own site before relying on any number.
