---
name: flow-wf33-multi-asset-regime-shift-exposure-re-scaling
description: "Notices a change from calm to stress, or from trend to chop, and adjusts size. Use when a trader says something like: 'The market just changed, what should I do?'"
license: MIT
metadata:
  title: "Multi-Asset Regime Shift & Exposure Re-Scaling"
  group: "Workflows"
  gate: "R"
  id: "WF-033"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF33 Multi-Asset Regime Shift & Exposure Re-Scaling

## What it does

Notices a change from calm to stress, or from trend to chop, and adjusts size.

**In detail:** Notices a change from calm to stress or from trend to chop, changes the size multiplier for each strategy, and asks you to look at hedges.

## When to run it

- **Run it** when the market label flips, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.
- **Automatic actions:** some steps here close, cancel or lock things without asking at that moment. Set them up once, with limits you wrote down first, inside your broker's or exchange's own tools, and test them on a paper account. In a chat, Claude tells you what to do and waits for your yes.

**Set up:** Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[MAC-02 Volatility & Regime Classifier](../desk-mac-02-volatility-regime-classifier/SKILL.md).** Labels each market as trending, ranging, stressed or quiet, and says how much size fits.
2. **[MAC-03 Cross-Asset Lead-Lag Monitor](../desk-mac-03-cross-asset-lead-lag-monitor/SKILL.md).** Checks the dollar, bond yields, yen, oil, gold and Bitcoin for moves that could reach your market.
3. **[TECH-06 Market Breadth & Internals Monitor](../desk-tech-06-market-breadth-internals-monitor/SKILL.md).** Measures how many stocks take part in a move.
4. **[SIZE-04 Regime & Volatility Multiplier](../desk-size-04-regime-volatility-multiplier/SKILL.md).** Adjusts your total exposure to how wild the market is today.
5. **[PORT-04 Tail-Risk & Crash Hedge Advisor](../desk-port-04-tail-risk-crash-hedge-advisor/SKILL.md).** Prices a few ways to protect the portfolio when protection is cheap. *The trader does this step.*

## If something goes wrong

If VIX or real volatility jumps into its top 5% (above the 95th percentile), cut size to 0.5 times at once.

## What to give back

- Old and new label, new size for each strategy, and hedge ideas for your yes.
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

- **VIX:** an index of how much movement US stock options expect.
