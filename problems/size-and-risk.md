[Problems](README.md) / Size and risk

# Size and risk

Problems with risking too much on one trade or one idea. 10 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Sizing positions by gut feel or fixed dollar amounts instead of volatility and stop distance.

**Fix.** Size every trade strictly by fixed fractional risk (0.25%–1.0% equity per trade) or volatility-targeting (Carver method).

**Why most people skip it.** Fixed dollar sizing puts 5x more real risk into a volatile altcoin than a calm blue-chip.

**How to do it.** SIZE-01 Volatility-Targeted &amp; Fixed-Fractional Position Sizer.

**Desk agent:** `SIZE-01`, Fixed-Fractional &amp; Volatility-Target Sizer. **ID:** PR-082

### Over-betting full Kelly Criterion (which has brutal \~50% drawdown probability) instead of fractional Kelly.

**Fix.** Cap sizing at 0.25x–0.5x Kelly with a hard max-position and max-leverage ceiling.

**Why most people skip it.** Parameter estimation error turns theoretical full Kelly into steady over-betting.

**How to do it.** SIZE-02 Fractional Kelly Calculator with estimation-error haircut.

**Desk agent:** `SIZE-02`, Fractional Kelly &amp; Edge-Confidence Sizer. **ID:** PR-083

### No hard daily loss limit: one bad afternoon turns into a -15% account wipeout.

**Fix.** Enforce an independent, broker-side + local hard daily loss kill switch (e.g., -2% daily / -6% weekly → flatten &amp; lock).

**Why most people skip it.** Self-imposed mental loss limits always get overridden during tilt.

**How to do it.** RISK-01 Hard Kill-Switch Daemon (separate process from strategy bot + broker daily loss lock).

**Desk agent:** `RISK-01`, Hard Daily/Weekly Loss Kill Switch. **ID:** PR-084

### Hidden correlation blowup: holding 6 'different' longs (NVDA, AMD, QQQ, BTC, SOL, ETH) that are all 1 beta-1 risk-on trade.

**Fix.** Measure real-time portfolio beta, rolling 30d pairwise correlation, and factor exposure; cap net cluster risk.

**Why most people skip it.** Correlations spike toward 1.0 during liquidity panics, turning 6 × 1% bets into one 6% loss.

**How to do it.** Riskfolio-Lib / PyPortfolioOpt + RISK-02 Correlation &amp; Cluster Cap Engine.

**Desk agent:** `RISK-02`, Correlation &amp; Beta Cluster Monitor. **ID:** PR-085

### Runaway bot bug (infinite loop buying every second) drains account in minutes.

**Fix.** Enforce hard pre-trade risk middleware: max order notional, max orders/minute, max open positions, fat-finger price collar.

**Why most people skip it.** Strategy code should never have direct, unchecked access to broker order submission.

**How to do it.** RISK-03 Pre-Trade Firewall (sits between all agents and broker API; cannot be bypassed by LLM).

**Desk agent:** `RISK-03`, Pre-Trade Deterministic Firewall. **ID:** PR-086

### Cross-margin liquidation contagion: one bad perp position liquidates the entire exchange wallet.

**Fix.** Use isolated margin per strategy/symbol and keep at most 15–25% of total trading capital on any single crypto exchange.

**Why most people skip it.** Cross-margin feels convenient until a 30% flash crash wipes out your entire collateral pool.

**How to do it.** RISK-04 Margin &amp; Counterparty Cap Policy + isolated subaccounts.

**Desk agent:** `RISK-04`, Margin, Leverage &amp; Liquidation Guard. **ID:** PR-087

### Overnight gap and weekend risk on leveraged futures, options, or equities.

**Fix.** Run a pre-close Exposure &amp; Gap Stress Check (simulate a -5% equity / -15% crypto gap against margin requirements).

**Why most people skip it.** Stops do not protect against overnight or weekend gaps.

**How to do it.** RISK-05 Gap &amp; Tail-Risk Simulator (CVaR / stress scenarios) run 30 min before close.

**Desk agent:** `RISK-05`, Overnight Gap &amp; Tail-Risk Stress Tester. **ID:** PR-088

### Failing to scale down during a drawdown, accelerating into ruin.

**Fix.** Implement automatic Drawdown De-Leveraging (e.g., at -5% DD cut size 25%; at -10% DD cut size 50%; at -15% halt &amp; audit).

**Why most people skip it.** Traders emotionally double size during drawdowns to 'make it back fast' (martingale tilt).

**How to do it.** SIZE-03 Equity-Curve Drawdown Throttler.

**Desk agent:** `SIZE-03`, Equity-Curve Drawdown Throttler. **ID:** PR-089

### Prop-firm trailing drawdown traps (intraday unrealized equity high-water mark breaches funded accounts).

**Fix.** Track exact firm-specific trailing/EOD drawdown rules in real time and auto-flatten at 70% of daily/trailing limit.

**Why most people skip it.** Traders violate prop rules on unrealized spikes before a trade even closes.

**How to do it.** PROP-01 Prop-Rule Guardrail Engine (Topstep/Apex/FTMO/Tradeify rule profiles).

**Desk agent:** `PROP-01`, Firm-Specific Rule &amp; Trailing-DD Guard. **ID:** PR-090

### Zero manual emergency panic button when away from desktop.

**Fix.** Wire a 1-tap Telegram/SMS 'FLATTEN ALL &amp; REVOKE' kill switch that cancels all open orders and closes positions.

**Why most people skip it.** Logging into 4 exchanges on mobile during a crash takes 5 minutes too long.

**How to do it.** RISK-01 Telegram/Webhook Emergency Kill Switch (requires signed PIN/2FA confirmation).

**Desk agent:** `RISK-01`, Hard Daily/Weekly Loss Kill Switch. **ID:** PR-091

**Your next step.** To get the size in seconds, add /position-size: [trading commands for Claude Code](https://quants.md/commands/).

[← Placing orders](placing-orders.md) · [All problems](README.md) · [Journal and mindset →](journal-and-mindset.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
