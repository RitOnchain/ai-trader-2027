---
name: flow-wf12-options-defined-risk-spread-gex-workflow
description: "Checks the options climate, builds a spread with a known maximum loss, and sizes it. Use when a trader says something like: 'Build an options spread for this view.'"
license: MIT
metadata:
  title: "Options Defined-Risk Spread & GEX Workflow"
  group: "Workflows"
  gate: "R"
  id: "WF-012"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF12 Options Defined-Risk Spread & GEX Workflow

## What it does

Checks the options climate, builds a spread with a known maximum loss, and sizes it.

**In detail:** Checks the gamma levels and the IV rank, builds a vertical, calendar or iron condor with a known loss, limits short gamma, then prepares one combined order for your approval.

## When to run it

- **Run it** daily, or before an event, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[DERIV-01 Dealer Gamma (GEX) & Positioning Analyst](../desk-deriv-01-dealer-gamma-gex-positioning-analyst/SKILL.md).** Reads where options dealers may calm the price down or push it along.
2. **[DERIV-02 IV Rank, Skew & Earnings-Move Pricer](../desk-deriv-02-iv-rank-skew-earnings-move-pricer/SKILL.md).** Compares the move options expect with what the stock has really done.
3. **[DERIV-03 Defined-Risk Spread & Structure Builder](../desk-deriv-03-defined-risk-spread-structure-builder/SKILL.md).** Turns your view into two or three option spreads where the most you can lose is known. *Stop here for a clear yes.*
4. **[RISK-06 Options & Derivatives Greeks Guard](../desk-risk-06-options-derivatives-greeks-guard/SKILL.md).** Adds up the risk of all your options in one place.
5. **[SIZE-01 Fixed-Fractional & Volatility-Target Sizer](../desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md).** Works out exact size from your account, your stop, and the share you are willing to lose.
6. **[EXEC-03 Multi-Leg & Hedge Coordinator](../desk-exec-03-multi-leg-hedge-coordinator/SKILL.md).** Coordinates trades with two or more parts, so you are not left holding half. *Stop here for a clear yes.*
7. **[EXEC-06 Human-Review & AI-Partition Router](../desk-exec-06-human-review-ai-partition-router/SKILL.md).** Prepares the order and waits for you, unless you have set up a small, capped account for automation. *Stop here for a clear yes.*

## If something goes wrong

Reject strikes with wide spreads or low open interest.

## What to give back

- Two candidates with max loss and breakeven, and one draft ticket waiting for your yes.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never suggest a short option position with unlimited loss.

## Words used here

- **IV:** implied volatility, the movement that option prices expect.
- **Open interest:** how many contracts are still open.
