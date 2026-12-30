[Problems](README.md) / Building strategies

# Building strategies

Problems with turning an idea into clear rules and code. 9 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Spaghetti strategy scripts where data fetching, signals, sizing, and broker calls are tangled in one 1,000-line file.

**Fix.** Enforce strict modular separation: Data → Alpha Signal → Portfolio/Sizing → Risk Gate → Execution Adapter.

**Why most people skip it.** Monolithic scripts cannot be backtested identically to live execution, creating silent live-vs-backtest drift.

**How to do it.** NautilusTrader / QuantConnect Lean / clean Python hexagonal architecture + CODE-01.

**Desk agent:** `CODE-01`, Modular Strategy Engineer. **ID:** PR-045

### TradingView Pine Script repainting (request.security lookahead, barstate.isconfirmed omitted) shows fake 90% win rates.

**Fix.** Run a mandatory Pine Script anti-repaint linter checking barstate.isconfirmed, lookahead_off, and calc_on_every_tick.

**Why most people skip it.** Repainting strategies look unbelievable on historical charts and fail immediately on live webhooks.

**How to do it.** CODE-02 Pine Script Auditor + TradingView Bar Replay + live paper webhook check.

**Desk agent:** `CODE-02`, Pine Script &amp; TradingView Engineer. **ID:** PR-046

### LLM-generated strategy code silently uses future bars (shift(-1), full-dataset normalization, center=True rolling).

**Fix.** Run automated static &amp; dynamic lookahead detection (truncation invariance test: compare signals at T with data sliced at T vs T+100).

**Why most people skip it.** LLMs frequently call StandardScaler.fit_transform(df) on the entire DataFrame out of habit.

**How to do it.** lookahead-detector + CODE-04 Truncation Invariance pytest harness.

**Desk agent:** `CODE-04`, Lookahead &amp; Leakage Static Auditor. **ID:** PR-047

### Strategy has 12+ tunable parameters, which all but ensures curve-fitting to historical noise.

**Fix.** Cap free parameters at &lt;= 4 per strategy and require flat performance plateaus across +/-20% parameter perturbations.

**Why most people skip it.** Grid-searching 10 parameters always finds a gorgeous equity curve on past data.

**How to do it.** Optuna parameter-sensitivity heatmap + STRAT-02 Complexity Cap Gate.

**Desk agent:** `STRAT-02`, Parsimony &amp; Parameter Cap Auditor. **ID:** PR-048

### No version control or experiment tracking: trader forgets which code commit produced which backtest or live PnL.

**Fix.** Git-commit every strategy spec + hash every backtest config, dataset snapshot, and live deployment.

**Why most people skip it.** Traders edit live scripts directly in production and lose track of what changed.

**How to do it.** Git + MLflow / Weights &amp; Biases / SQLite experiment registry + CODE-05.

**Desk agent:** `CODE-05`, Git, Experiment &amp; Config Librarian. **ID:** PR-049

### Exit logic is an afterthought compared to entry signals.

**Fix.** Design symmetric, testable exit rules first: time stop, volatility trailing stop, signal invalidation, and regime exit.

**Why most people skip it.** 90% of trader effort goes into entries, even though exits and sizing determine distribution skew.

**How to do it.** STRAT-03 Exit Architecture Lab + MAE/MFE (Maximum Adverse/Favorable Excursion) analysis.

**Desk agent:** `STRAT-03`, Exit &amp; Payoff-Skew Lab. **ID:** PR-050

### Silent floating-point, NaN, or division-by-zero bugs crash live bots mid-position.

**Fix.** Enforce strict schema typing, NaN guards, and unit tests on edge cases (zero volume, halt bars, empty orderbooks).

**Why most people skip it.** Backtests often drop NaNs silently while live feeds pass None and crash execution loops.

**How to do it.** Pydantic / mypy / pytest property tests + CODE-06 Reliability Harness.

**Desk agent:** `CODE-06`, Edge-Case &amp; Resilience Test Writer. **ID:** PR-051

### Backtest engine written in vectorized pandas disagrees with event-driven live execution engine.

**Fix.** Use a unified research-to-live engine (NautilusTrader, Lean, Freqtrade) or run a mandatory reconciliation diff.

**Why most people skip it.** Vectorized engines assume close-price fills with zero bar-path ambiguity.

**How to do it.** NautilusTrader (Rust/Python) or QuantConnect Lean for identical backtest &amp; live execution code.

**Desk agent:** `CODE-03`, Research-to-Live Parity Engineer. **ID:** PR-052

### Prompting AI to 'build me a profitable trading bot' produces generic moving-average crossovers.

**Fix.** Provide structured Strategy Specs (universe, economic rationale, edge hypothesis, constraints, validation gates) via SKILL.md.

**Why most people skip it.** Vague prompts elicit textbook toy strategies with zero edge.

**How to do it.** Claude Code + structured STRAT-01 Strategy Spec Markdown template.

**Desk agent:** `STRAT-01`, Strategy Spec Architect. **ID:** PR-053

**Your next step.** Want the exact maths, with a box to type in the asset you trade? [151 strategies you can run in one step](https://quants.md/151-strategies/).

[← Charts and fundamentals](charts-and-fundamentals.md) · [All problems](README.md) · [Backtesting →](backtesting.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
