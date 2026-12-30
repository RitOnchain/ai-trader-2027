[Problems](README.md) / Finding trades

# Finding trades

Problems with finding ideas and choosing what to watch. 9 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Staring at the same 5 mega-cap tickers while cleaner setups occur across 5,000+ symbols.

**Fix.** Run automated nightly &amp; intraday multi-market screeners that rank the top 15 setups by liquidity, volatility, and catalyst.

**Why most people skip it.** Manual chart flipping across 200 tickers burns 2 hours daily and causes decision fatigue.

**How to do it.** TradingView Screener, Finviz, Chartink (India), OpenBB, Python Polars nightly universe scanner.

**Desk agent:** `SCRN-01`, Nightly Multi-Market Universe Scanner. **ID:** PR-027

### Confusing an interesting narrative with a quantifiable, repeatable market inefficiency.

**Fix.** Force every idea through a 1-page Hypothesis Card: who is on the other side, why are they forced to trade, and how will we falsify it?

**Why most people skip it.** Narratives feel clever; structural counterparty analysis is hard.

**How to do it.** IDEA-01 Hypothesis Card template in Markdown + Obsidian/Git versioned research log.

**Desk agent:** `IDEA-01`, Hypothesis Card Architect. **ID:** PR-028

### Scanning illiquid tickers with wide bid-ask spreads that look great on daily charts but are untradeable live.

**Fix.** Hard-code minimum Average Daily Dollar Volume (ADDV), spread-bps cap, and OI filters at the top of every screener.

**Why most people skip it.** Screeners default to % gainers, which are dominated by thin, unfillable micro-caps.

**How to do it.** SCRN-02 Liquidity Gate (min ADDV, max spread bps, min option OI).

**Desk agent:** `SCRN-02`, Liquidity &amp; Tradability Gate. **ID:** PR-029

### Missing relative strength / sector rotation leaders at the start of a trend.

**Fix.** Compute daily/weekly sector &amp; factor relative-strength matrices (RS vs SPY/Nifty/BTC) automatically.

**Why most people skip it.** Traders buy laggards hoping for a catch-up instead of riding institutional flow in leaders.

**How to do it.** Python RS matrix + TradingView / OpenBB sector heatmaps + SCRN-03 rotation tracker.

**Desk agent:** `SCRN-03`, Sector &amp; Relative Strength Matrix. **ID:** PR-030

### Missing extreme crypto perp funding rates and spot-perp basis dislocations across exchanges.

**Fix.** Run a 15-minute cross-exchange funding/basis scanner across Binance, Bybit, OKX, Hyperliquid, and dYdX.

**Why most people skip it.** Manual tab-switching across 6 exchanges misses transient 40–100% APR basis spikes.

**How to do it.** CCXT + Coinglass API + Hyperliquid info API + SCRN-04 funding/basis radar.

**Desk agent:** `SCRN-04`, Crypto Funding &amp; Basis Radar. **ID:** PR-031

### Missing mispriced or correlated contracts on Polymarket and Kalshi when breaking news hits.

**Fix.** Monitor cross-venue probability spreads and news-to-orderbook lag via Polymarket CLOB + Kalshi APIs.

**Why most people skip it.** Prediction market liquidity is fragmented across thousands of markets.

**How to do it.** py-clob-client + agents + Awesome-Prediction-Market-Tools.

**Desk agent:** `SCRN-05`, Prediction Market Mispricing Scanner. **ID:** PR-032

### Discovering chart patterns too late after 80% of the move is over.

**Fix.** Use alert-driven pre-breakout proximity scanners (within 1–2% of key level + volume contraction) rather than post-breakout scanners.

**Why most people skip it.** Standard breakout alerts fire only after the candle closes extended.

**How to do it.** TradingView webhooks + Python proximity alert engine → Telegram/Slack alert.

**Desk agent:** `SCRN-06`, Pre-Breakout Proximity Alert Engine. **ID:** PR-033

### Re-inventing failed ideas because past dead-end research is never indexed.

**Fix.** Maintain a searchable Research Graveyard of rejected hypotheses with exact failure metrics so agents never re-test them.

**Why most people skip it.** Solo traders repeat the same failed RSI/MACD tweaks every 6 months.

**How to do it.** SQLite/Markdown Research Graveyard + IDEA-04 deduplication check before backtesting.

**Desk agent:** `IDEA-04`, Research Graveyard Curator. **ID:** PR-034

### Relying on a single alpha source that decays when market volatility shifts.

**Fix.** Build a diversified idea pipeline across 3+ uncorrelated edge families (trend, mean reversion, carry/vol/event).

**Why most people skip it.** Traders fall in love with one style and keep forcing it through a 12-month drawdown.

**How to do it.** IDEA-02 Multi-Family Idea Backlog + correlation matrix against existing live sleeves.

**Desk agent:** `IDEA-02`, Multi-Family Edge Diversifier. **ID:** PR-035

**Your next step.** To let Claude check live numbers for you, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

[← News and macro](news-and-macro.md) · [All problems](README.md) · [Charts and fundamentals →](charts-and-fundamentals.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
