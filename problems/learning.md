[Problems](README.md) / Learning

# Learning

Problems people meet while they are still learning. 8 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Beginners jump straight into live leverage (F&amp;O, perps, 0DTE) without understanding expectancy, fees, or base rates.

**Fix.** Run a mandatory simulation + paper curriculum calibrated against empirical retail loss studies before funding live size.

**Why most people skip it.** Courses sell dopamine and quick-rich screenshots; nobody earns affiliate fees telling beginners to paper trade 90 days.

**How to do it.** Paper accounts on Alpaca / IBKR / Freqtrade dry-run + Claude Code LRN-01 syllabus + TradeZella/Edgewonk baseline.

**Desk agent:** `LRN-01`, Curriculum &amp; Stage Coach. **ID:** PR-001

### Information overload: 10,000 conflicting YouTube/X indicators and contradictory guru systems cause strategy-hopping.

**Fix.** Distill trading into a single canonical hypothesis template (regime, signal, entry, exit, risk, cost) tested systematically.

**Why most people skip it.** Strategy-hopping feels productive and avoids facing a negative backtest.

**How to do it.** Obsidian vault + LRN-02 Playbook Compiler + claude-trading-skills hypothesis templates.

**Desk agent:** `LRN-02`, Playbook Structurer. **ID:** PR-002

### Traders cannot translate discretionary chart intuition into falsifiable, testable rules.

**Fix.** Use an LLM interview agent to extract explicit entry/exit/invalidation conditions from annotated trade screenshots.

**Why most people skip it.** Discretionary traders mistake hindsight pattern recognition for repeatable edge.

**How to do it.** Claude Code + Vision screenshot ingestion + Pine Script / Python rule spec generator.

**Desk agent:** `LRN-03`, Discretionary-to-Rules Interviewer. **ID:** PR-003

### Non-coders feel locked out of systematic trading and rely on black-box signal groups.

**Fix.** Use Claude Code or Codex with domain-specific SKILL.md repos (alpaca-skills, claude-trading-skills) to write, test, and audit code.

**Why most people skip it.** Traders paste unverified LLM code straight into live accounts without unit tests or lookahead audits.

**How to do it.** Claude Code / Codex + alpaca-skills + lookahead-detector + pytest suite.

**Desk agent:** `LRN-04`, Coding-for-Traders Tutor. **ID:** PR-004

### Confusing market microstructure across asset classes (tick sizes, lot sizes, settlement, funding, day-trade rules, margin).

**Fix.** Maintain a machine-readable Market Spec Sheet per venue read automatically by strategy and sizing agents.

**Why most people skip it.** Traders copy an equity script onto crypto perps or Indian F&amp;O and get wrecked by expiry, funding, or lot multipliers.

**How to do it.** JSON/YAML venue registry + CCXT exchange metadata + IBKR contract details API + NSE instrument master CSV.

**Desk agent:** `LRN-05`, Market Microstructure Librarian. **ID:** PR-005

### Reading academic quant papers takes hours and rarely yields runnable code.

**Fix.** Auto-summarize SSRN/arXiv papers into structured hypothesis cards with data requirements and replication scripts.

**Why most people skip it.** Most papers omit transaction costs, borrow fees, and short-sale constraints.

**How to do it.** arXiv/SSRN MCP + Claude Code paper-to-backtest skill + QuantConnect Lean / Qlib replication harness.

**Desk agent:** `LRN-06`, Academic Paper &amp; Book Distiller. **ID:** PR-006

### Misinterpreting backtest metrics (high win rate with catastrophic tail loss; Sharpe inflated by illiquidity).

**Fix.** Standardize every strategy scorecard on Profit Factor, Expectancy, Max DD, Calmar, Sortino, Ulcer Index, and Deflated Sharpe.

**Why most people skip it.** Win rate feels good emotionally even when average loss is 5x average win.

**How to do it.** QuantStats + PyFolio-reloaded + BTEST-03 automated scorecard gate.

**Desk agent:** `LRN-07`, Metrics &amp; Statistics Explainer. **ID:** PR-007

### Underestimating the true drag of commissions, spreads, funding, slippage, and short-term taxes.

**Fix.** Enforce net-of-all-costs simulation (commission + half-spread + impact + borrow/funding + tax drag) from day one.

**Why most people skip it.** Gross backtests look magical; net backtests expose that 95% of retail high-turnover ideas are negative expectancy.

**How to do it.** NautilusTrader / Backtrader custom commission &amp; slippage models + venue fee tables.

**Desk agent:** `LRN-01`, Curriculum &amp; Stage Coach. **ID:** PR-008

**Your next step.** New to this? Read the short setup guides first: [setup guides for traders](https://quants.md/learn/).

[All problems](README.md) · [Market data →](market-data.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
