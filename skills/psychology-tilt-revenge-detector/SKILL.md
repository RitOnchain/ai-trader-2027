---
name: psychology-tilt-revenge-detector
description: "Quantitatively detects behavioral tilt, revenge trading, size escalation after losses, FOMO chasing, and overtrading clusters directly from timestamps and position sizes in trade logs. Use when a trader asks: Am I revenge trading?"
license: MIT
effort: high
metadata:
  title: "Am I revenge trading?"
  category: "Risk & journal"
  markets: "Stocks, Crypto, Futures, Forex, Options"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# Trader Psychology & Tilt / Revenge-Trade Detector

**Am I revenge trading?** Finds tilt in your trade times and sizes, and what it cost you.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: your trades as a CSV. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Scan my trade log timestamps and sizes for revenge trading, tilt, and FOMO patterns."
- "How much money did I lose specifically on trades taken within 10 minutes of a losing trade?"
- "Detect if I secretly size up after losses or overtrade on red days."
- "Build a personalized pre-trade anti-tilt protocol based on my actual behavioral triggers."

## What you need

- Chronological trade history CSV (with exact entry/exit timestamps, size/notional, PnL) and optional journal notes.
- **Free data:** User Trade Log CSV, Daily Trader Notes / Reflections

## Steps

1. Run 5 Behavioral Forensics Algorithms on the chronological trade log: (1) Rapid-Re-Entry / Revenge Metric: compare expectancy of trades entered within < 15 minutes of a closed loss vs normal cooldown trades; (2) Post-Loss Size Escalation (Hidden Martingale): check if average notional size increases >= 25% immediately after 1 or 2 losses; (3) Overtrading Cliff: compute marginal expectancy of Trade #1-#3 per day vs Trade #4+; (4) Disposition Effect Ratio: Avg Hold Time of Losers / Avg Hold Time of Winners (flag > 1.8x); (5) Euphoria Giveback: check expectancy of trades taken immediately after a > +3R big winner.
2. Quantify the exact 'Behavioral Tax' ($ and % of total losses caused purely by tilt/revenge/overtrading buckets).
3. Identify the trader's specific Trigger Signature (e.g., 'Morning red trade -> 3 rapid-fire double-sized revenge trades between 10:15-11:00 ET').
4. Prescribe mechanical Friction Barriers (hard daily trade-count cap, mandatory 30-min post-loss lockout, fixed pre-set order-entry hotkeys) that physically block the trigger.

## What to give back

- | Behavioral Pattern | Triggered Trades | Win Rate | Expectancy ($) | Total Behavioral Tax ($) | Severity |
- Personal Tilt Trigger Signature Diagnosis.
- Mechanical Anti-Tilt Intervention Protocol (Hard Limits & Pre-Trade Checklist).

## Rules

- Anchor every psychological diagnosis strictly in timestamp/sizing data from the trade log—never deliver generic motivational platitudes.
- Distinguish valid systematic scale-in/pyramiding strategies from unscheduled emotional size-doubling.
- Keep feedback objective, clinical, and blame-free so the trader actually adopts the guardrails.

## Example

```text
Run psychology-tilt-revenge-detector on my uploaded trade log CSV. Quantify my Behavioral Tax across rapid post-loss re-entries (<15m), post-loss size escalation, Trade #4+ overtrading, and loser-vs-winner hold ratio.
```
