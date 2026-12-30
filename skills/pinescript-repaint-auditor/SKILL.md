---
name: pinescript-repaint-auditor
description: "Forensically audits Pine Script indicators and strategies for repainting, future look-ahead leaks, intrabar cheating, pivot lag illusions, and unrealistic broker emulator fills. Use when a trader asks: Is this indicator lying?"
license: MIT
effort: high
metadata:
  title: "Is this indicator lying?"
  category: "Backtests & Pine Script"
  markets: "Stocks, Crypto, Futures, Forex"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Pine Script Repaint & Look-Ahead Auditor

**Is this indicator lying?** Finds repainting and future leaks, then hands you a fixed script.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: the Pine Script code. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Audit this Pine Script for repainting or look-ahead bias before I trust the backtest."
- "Why does this TradingView strategy show 90% win rate in backtest but fail live?"
- "Find every repaint bug in this script and give me the patched non-repainting version."
- "Check if this MTF request.security call is leaking future bars."

## What you need

- Full Pine Script source code (v4, v5, or v6) and optional backtest summary screenshot.
- **Free data:** User Pine Script Source Code

## Steps

1. Scan all request.security() and request.security_lower_tf() calls and classify each higher-timeframe call: expr[1] + lookahead_on = correct; expr + lookahead_on = CRITICAL future leak; expr + lookahead_off = repaints on the live bar; expr[1] + lookahead_off = past bars and live bars disagree.
2. Audit ta.pivothigh(), ta.pivotlow(), ZigZag, and negative-offset plots (offset=-N) that visually plot signals N bars in the past while only becoming knowable N bars later.
3. Check strategy execution flags: calc_on_every_tick=true, process_orders_on_close=true, zero commission/slippage, and strategy.exit limit/stop placement inside the same bar without bar-magnifier.
4. Inspect barstate.isrealtime / barstate.isconfirmed branching that behaves differently on historical bars vs live ticks.
5. Check for chart-type traps (Heikin Ashi, Renko, Kagi, Line Break) where synthetic prices create impossible fills.
6. Assign a Repaint Severity Rating (CLEAN / MINOR VISUAL / CRITICAL LOOK-AHEAD) and provide line-by-line patched code.

## What to give back

- | Line # | Vulnerability Type | Severity | Exact Mechanism of Bias | Fix |
- Overall Trustworthiness Verdict & Expected Live-vs-Backtest Degradation.
- Clean Patched Pine Script Code Block.

## Rules

- Never declare a script 'non-repainting' unless every request.security, pivot, and barstate branch has been explicitly verified.
- Distinguish benign realtime-bar flickering (resolves on barstate.isconfirmed) from destructive historical look-ahead leakage.
- Flag suspiciously high Profit Factor (> 4.0) or Sharpe (> 4.0) with > 100 trades as probable hidden leakage even if syntax looks clean.

## Example

```text
Run pinescript-repaint-auditor on the pasted Pine Script strategy. List every look-ahead leak, pivot offset illusion, and emulator flaw by line number, then output the clean non-repainting v6 patch.
```

## Set up

To see an indicator on your own TradingView chart, copy a ready script: [136 free chart scripts](https://quants.md/tradingview/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
