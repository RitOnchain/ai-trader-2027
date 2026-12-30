[Problems](README.md) / Journal and mindset

# Journal and mindset

Problems with records, habits and emotions. 9 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Manual trade journaling dies after 2 weeks because data entry is tedious.

**Fix.** Auto-ingest every fill via broker/exchange API into a structured journal; AI pre-tags setup, session, MFE/MAE, and context.

**Why most people skip it.** After a losing day, the last thing a trader wants to do is type 15 trades into a spreadsheet.

**How to do it.** TradeZella / TraderSync / TradesViz / Edgewonk OR self-hosted Postgres + JRNL-01 Auto-Ingestor.

**Desk agent:** `JRNL-01`, Automated API Fill Ingestor &amp; Tagger. **ID:** PR-092

### Revenge trading and tilt immediately after a sharp loss destroys a month of disciplined gains in 30 minutes.

**Fix.** Deploy an automated Tilt Detector that spots rapid re-entries, size spikes (&gt;1.5x normal), or 3 consecutive losses and triggers a cool-down lock.

**Why most people skip it.** In the middle of tilt, the trader's rational prefrontal cortex is offline.

**How to do it.** PSYC-01 Real-Time Tilt Detector + mandatory 2-hour/EOD trading lock.

**Desk agent:** `PSYC-01`, Real-Time Tilt &amp; Revenge Detector. **ID:** PR-093

### Overtrading during low-volatility chop out of boredom.

**Fix.** Enforce a hard daily trade-count cap and minimum setup-grade threshold (A/B only; zero C-grade boredom trades).

**Why most people skip it.** High trade frequency feeds dopamine while compounding commissions and negative expectancy.

**How to do it.** PSYC-02 Overtrading &amp; Boredom Cap + pre-trade 3-question checklist gate.

**Desk agent:** `PSYC-02`, Overtrading &amp; Boredom Cap Enforcer. **ID:** PR-094

### Moving stop-losses further away or averaging down on losers ('hopium').

**Fix.** Lock bracket stop-loss orders at entry; alert and log any manual stop-widening as a Rule Violation in the journal.

**Why most people skip it.** Taking a small loss hurts ego; widening a stop postpones pain while inviting catastrophic tail loss.

**How to do it.** JRNL-02 Rule-Adherence Auditor (tracks Planned Risk vs Actual Loss on every trade).

**Desk agent:** `JRNL-02`, Rule-Adherence &amp; Process Grader. **ID:** PR-095

### Cutting winners too early out of fear of giving back unrealized profit.

**Fix.** Analyze MFE (Maximum Favorable Excursion) vs captured R across 100 trades to calibrate systematic trailing stops / partials.

**Why most people skip it.** Loss aversion makes unrealized gains feel fragile, flipping reward-to-risk upside down.

**How to do it.** JRNL-03 MFE/MAE &amp; Exit-Efficiency Analyzer.

**Desk agent:** `JRNL-03`, MFE/MAE &amp; Exit-Efficiency Analyzer. **ID:** PR-096

### Not knowing which specific setups, sessions, or days of week actually make or lose money.

**Fix.** Generate an automated weekly Edge Attribution Matrix (PnL, Expectancy, Profit Factor by setup tag, market, hour, and regime).

**Why most people skip it.** Traders look only at total account balance, so one profitable setup subsidizes three leaking setups.

**How to do it.** JRNL-04 Weekly Attribution &amp; Leak-Plugger Report.

**Desk agent:** `JRNL-04`, Weekly Edge Attribution &amp; Leak Plugger. **ID:** PR-097

### Trading while sleep-deprived, stressed, sick, or distracted.

**Fix.** Run a 60-second Pre-Session Readiness Check (sleep, stress, focus 1–5); auto-halve size or switch to paper if score &lt; 3.

**Why most people skip it.** Traders treat peak cognitive performance as optional in an adversarial zero-sum arena.

**How to do it.** PSYC-03 Daily Readiness &amp; Biometric Check-in (Telegram/CLI prompt).

**Desk agent:** `PSYC-03`, Pre-Session Cognitive Readiness Coach. **ID:** PR-098

### Euphoria after a big winning streak causes sudden 3x position sizing right before a regime change.

**Fix.** Enforce a Post-Windfall Cooling Rule: lock size increases to monthly reviews, never mid-week after a hot streak.

**Why most people skip it.** Overconfidence after wins is just as lethal as tilt after losses.

**How to do it.** PSYC-04 Euphoria &amp; Sizing-Drift Guard.

**Desk agent:** `PSYC-04`, Post-Windfall Euphoria Guard. **ID:** PR-099

### Never retiring decaying strategies out of sunk-cost attachment.

**Fix.** Monitor rolling live Sharpe / expectancy vs backtest distribution (CUSUM / Page-Hinkley drift test) and auto-demote decayed bots.

**Why most people skip it.** Traders keep bleeding on a dead edge for 6 months hoping 'it will come back.'.

**How to do it.** JRNL-05 Edge Decay &amp; Strategy Retirement Monitor.

**Desk agent:** `JRNL-05`, Edge Decay &amp; Strategy Retirement Monitor. **ID:** PR-100

**Your next step.** To let Claude help with your trade journal, copy a ready skill: [the 94 skills in tap-to-copy form](https://quants.md/opus-5.6/).

[← Size and risk](size-and-risk.md) · [All problems](README.md) · [Portfolio, tax and security →](portfolio-tax-and-security.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
