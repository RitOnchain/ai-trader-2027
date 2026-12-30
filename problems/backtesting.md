[Problems](README.md) / Backtesting

# Backtesting

Problems that make a test on old prices look better than real life. 10 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Multiple-testing bias: testing 500 variations and picking the best Sharpe almost always gives a false positive.

**Fix.** Compute Deflated Sharpe Ratio (DSR) and Probability of Backtest Overfitting (PBO) accounting for total trials tested.

**Why most people skip it.** Standard backtesters report raw Sharpe as if it were the very first hypothesis ever tested.

**How to do it.** Bailey &amp; Lopez de Prado DSR/PBO Python implementation + BTEST-02 Overfitting Auditor.

**Desk agent:** `BTEST-02`, Overfitting, DSR &amp; PBO Auditor. **ID:** PR-054

### Single train/test split gets contaminated once the trader tweaks parameters after peeking at the test set.

**Fix.** Use Purged &amp; Embargoed K-Fold CV + Anchored/Rolling Walk-Forward Analysis + a sealed untouched holdout vault.

**Why most people skip it.** Human curiosity makes it almost impossible not to tweak after seeing a weak out-of-sample curve.

**How to do it.** skfolio / mlfinlab / BTEST-01 Walk-Forward Engine + sealed holdout policy.

**Desk agent:** `BTEST-01`, Walk-Forward &amp; Purged-CV Engine. **ID:** PR-055

### Assuming mid-price or bar-close fills without modeling bid-ask spread, slippage, and market impact.

**Fix.** Stress-test every strategy at 1x, 2x, and 3x realistic slippage &amp; commission; reject any edge that dies at 2x.

**Why most people skip it.** Many intraday strategies are purely harvesting illusory backtest spread.

**How to do it.** NautilusTrader / VectorBT Pro / Backtrader realistic fill &amp; slippage stress harness.

**Desk agent:** `BTEST-04`, Cost, Slippage &amp; Capacity Stress Tester. **ID:** PR-056

### Small sample size: trusting a backtest with only 25 trades over a single bull year.

**Fix.** Require &gt;= 100–200 independent trades (or multi-regime 5–10 year equity history / 2+ crypto cycles) + bootstrap CI.

**Why most people skip it.** A lucky 18-month bull run makes any long-only strategy look like Renaissance Technologies.

**How to do it.** Monte Carlo trade-order &amp; block-bootstrap simulator (10,000 runs) in BTEST-05.

**Desk agent:** `BTEST-05`, Monte Carlo &amp; Tail-Risk Simulator. **ID:** PR-057

### Ignoring regime breakdown: overall positive Sharpe hides a -45% drawdown during 2022 bear / high-vol regimes.

**Fix.** Slice every backtest by volatility quartile, bull/bear/sideways regime, and year-by-year attribution.

**Why most people skip it.** Aggregate equity curves hide multi-year underwater periods no solo trader can survive emotionally.

**How to do it.** QuantStats regime-slice report + BTEST-06 Regime Stress Tester.

**Desk agent:** `BTEST-06`, Regime &amp; Crisis Attribution Slicer. **ID:** PR-058

### Optimizing on a single ticker (e.g., NVDA or BTC) instead of validating cross-sectional robustness.

**Fix.** Test the identical un-tuned rules across a basket of 20–100 peer assets; real edges generalize across peers.

**Why most people skip it.** Single-asset optimization just memorizes that asset's idiosyncratic past path.

**How to do it.** VectorBT / Qlib multi-asset cross-sectional validation sweep.

**Desk agent:** `BTEST-03`, Cross-Sectional Robustness Tester. **ID:** PR-059

### Using LLMs to interpret backtests leads to sycophantic praise ('Great Sharpe of 2.1! Ready to deploy!').

**Fix.** Configure an adversarial Red-Team Quant Agent whose sole job is to try to break and reject the strategy.

**Why most people skip it.** Default LLM personas are agreeable and confirm the trader's bias.

**How to do it.** BTEST-07 Adversarial Red-Team Skill (30-point quant rejection checklist).

**Desk agent:** `BTEST-07`, Adversarial Red-Team Quant. **ID:** PR-060

### Ignoring capacity and liquidity limits when compounding simulated equity to &#36;10M+.

**Fix.** Cap simulated order size at &lt;= 1–2% of bar volume / L1-L3 book depth and model square-root market impact.

**Why most people skip it.** Compounding on illiquid altcoins or small-cap options creates fantasy &#36;1B backtests.

**How to do it.** Volume-participation cap &amp; impact model in BTEST-04.

**Desk agent:** `BTEST-04`, Cost, Slippage &amp; Capacity Stress Tester. **ID:** PR-061

### Backtesting options strategies using Black-Scholes theoretical prices instead of real historical option chains.

**Fix.** Use historical NBBO option chains (Databento OPRA, Polygon, ORATS, OptionNet Explorer) with realistic bid-ask fills.

**Why most people skip it.** Constant-IV Black-Scholes ignores skew, bid-ask width, assignment risk, and liquidity drying up in crashes.

**How to do it.** ORATS / OptionOmega / Polygon Options / Databento OPRA + DERIV-03.

**Desk agent:** `DERIV-03`, Defined-Risk Spread &amp; Structure Builder. **ID:** PR-062

### Forgetting borrow availability and borrow fees on short equity legs.

**Fix.** Model hard-to-borrow fees (5–50% APR for small-caps) and restrict short backtests to liquid ETB universes.

**Why most people skip it.** Shorting small-cap pump-and-dumps looks like free money until you see 80% borrow fees and buy-ins.

**How to do it.** IBKR SLB (Short Stock Availability) feed + realistic short-borrow cost parameter.

**Desk agent:** `BTEST-04`, Cost, Slippage &amp; Capacity Stress Tester. **ID:** PR-063

**Your next step.** To test your own idea with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/).

[← Building strategies](building-strategies.md) · [All problems](README.md) · [Paper trading →](paper-trading.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
