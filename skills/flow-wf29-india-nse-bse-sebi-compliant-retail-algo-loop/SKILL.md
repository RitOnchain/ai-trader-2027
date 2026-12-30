---
name: flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop
description: "Runs the daily login, fixed-address and order-rate checks that Indian retail algo trading needs. Use when a trader says something like: 'Run my algo in India by the rules.'"
license: MIT
metadata:
  title: "India NSE/BSE SEBI-Compliant Retail Algo Loop"
  group: "Workflows"
  gate: "R"
  id: "WF-029"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF29 India NSE/BSE SEBI-Compliant Retail Algo Loop

## What it does

Runs the daily login, fixed-address and order-rate checks that Indian retail algo trading needs.

**In detail:** Logs in each day with two-step login from a registered fixed address, stays at 10 orders per second or fewer, uses an Algo ID and a kill switch, and records F&O turnover for tax.

## When to run it

- **Run it** daily, before the Indian market opens, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[EXEC-04 Pre-Session Auth & Broker Health Probe](../desk-exec-04-pre-session-auth-broker-health-probe/SKILL.md).** Checks logins, connection and margin before the session starts.
2. **[DATA-04 Timezone & Exchange Calendar Guard](../desk-data-04-timezone-exchange-calendar-guard/SKILL.md).** Keeps times and trading hours right across markets, including holidays and clock changes.
3. **[SCRN-01 Nightly Multi-Market Universe Scanner](../desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md).** Scans your markets after the close and ranks the best 15 setups.
4. **[RISK-03 Pre-Trade Deterministic Firewall](../desk-risk-03-pre-trade-deterministic-firewall/SKILL.md).** Checks every order against hard limits before it goes out.
5. **[EXEC-01 Smart Order & Passive Limit Router](../desk-exec-01-smart-order-passive-limit-router/SKILL.md).** Chooses the order type that costs least and drafts it with the stop attached. *Stop here for a clear yes.*
6. **[TAX-02 Wash-Sale & Jurisdictional Rule Monitor](../desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md).** Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules.

## If something goes wrong

Block orders if the address does not match, or if the daily login fails before 09:00 IST.

## What to give back

- Ready or blocked before 09:00 IST, order log, and turnover for tax.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Indian algo rules change. Confirm today's SEBI, exchange and broker rules before relying on any number here.

## Words used here

- **Kill switch:** a tool that closes everything and stops trading.
- **F&O:** futures and options, the name used in India.
- **Wash sale:** a US rule: you lose the tax benefit if you buy back within 30 days.
