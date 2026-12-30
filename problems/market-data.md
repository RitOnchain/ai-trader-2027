[Problems](README.md) / Market data

# Market data

Problems with wrong, late or missing prices. 9 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### LLMs hallucinate stock prices, Indian NSE tickers, earnings dates, and historical closes when asked directly.

**Fix.** Never let an LLM answer from parametric memory; force every price/fundamental query through live MCP data servers.

**Why most people skip it.** Prompting raw ChatGPT/Claude is effortless; wiring live MCPs takes 30 minutes of setup.

**How to do it.** OpenBB MCP, tradingmcp, Alpaca MCP, Kite/Dhan MCP, Polygon.io / Databento REST APIs.

**Desk agent:** `DATA-01`, Live MCP Data Gateway. **ID:** PR-009

### Survivorship bias in free equity datasets (missing delisted/bankrupt tickers inflates historical returns dramatically).

**Fix.** Use point-in-time, survivorship-free datasets (Norgate, Sharadar, Databento, QuantConnect) for equity backtests.

**Why most people skip it.** Free Yahoo Finance data only contains surviving tickers and hides dead companies.

**How to do it.** Norgate Data / Nasdaq Data Link (Sharadar) / Databento / QuantConnect Lean data library.

**Desk agent:** `DATA-02`, Historical Lakehouse Builder. **ID:** PR-010

### Unadjusted splits, dividends, and futures contract rolls create phantom price gaps and fake signals.

**Fix.** Run automated corporate-action and continuous-contract roll normalization pipelines before any feature calculation.

**Why most people skip it.** Raw broker OHLCV bars often mix adjusted and unadjusted history across splits.

**How to do it.** Databento continuous futures, Polygon adjusted bars, Polars/DuckDB corporate-action validator.

**Desk agent:** `DATA-03`, Corporate Action &amp; Roll Normalizer. **ID:** PR-011

### Timezone and session-alignment bugs (UTC vs IST vs EST, DST shifts, pre/post-market bars leaking into RTH).

**Fix.** Store all timestamps strictly in UTC nanoseconds with explicit exchange calendar masks (exchange_calendars).

**Why most people skip it.** Traders mix naive pandas timestamps across crypto (24/7) and equities (RTH), causing subtle lookahead bugs.

**How to do it.** Python exchange_calendars / pandas_market_calendars + Parquet/DuckDB UTC-enforced schema.

**Desk agent:** `DATA-04`, Timezone &amp; Exchange Calendar Guard. **ID:** PR-012

### Silent WebSocket disconnects and stale quotes cause bots to trade on 10-minute-old prices.

**Fix.** Implement heartbeat watchdogs, sequence-gap detectors, and automatic stale-data order blocks.

**Why most people skip it.** Most retail scripts assume websockets stay open forever and never test reconnect logic.

**How to do it.** cryptofeed / CCXT Pro / NautilusTrader data client + Redis TTL staleness check + Uptime Kuma.

**Desk agent:** `DATA-05`, WebSocket &amp; Feed Watchdog. **ID:** PR-013

### Paying &#36;500+/month for redundant data subscriptions before having a validated strategy.

**Fix.** Stage data spend: free/low-cost feeds (yfinance, Tiingo, Finnhub, CCXT, Binance Vision) for prototyping; Databento/Polygon only when scaling.

**Why most people skip it.** Traders buy institutional terminals to feel professional instead of fixing their edge.

**How to do it.** Binance Public Data Vision (free), Tiingo, Finnhub, Alpha Vantage, OpenBB, Polygon Starter (&#36;29/mo).

**Desk agent:** `DATA-06`, Data Spend Optimizer. **ID:** PR-014

### Missing order-book depth (L2/L3) and trade-print data makes intraday/scalping backtests pure fiction.

**Fix.** Capture live L2 snapshots and tick trades locally for 30+ days or buy targeted Databento tick slices by symbol.

**Why most people skip it.** Tick storage looks intimidating, so traders backtest 1-minute scalps on OHLCV bars that ignore spread and queue priority.

**How to do it.** Databento pay-as-you-go MBO/MBP-10, Tardis.dev (crypto ticks), DuckDB/ClickHouse Parquet lake.

**Desk agent:** `DATA-07`, Order-Book &amp; Tick Recorder. **ID:** PR-015

### Rate limits and IP bans from scraping Yahoo Finance, SEC EDGAR, or exchange REST endpoints.

**Fix.** Cache historical bars locally in Parquet/DuckDB and use official bulk endpoints + exponential backoff.

**Why most people skip it.** Scripts re-download 5 years of daily bars on every backtest run.

**How to do it.** DuckDB local cache + edgartools (SEC user-agent compliant) + Redis rate-limit token bucket.

**Desk agent:** `DATA-02`, Historical Lakehouse Builder. **ID:** PR-016

### Point-in-time fundamental revisions (restated earnings/macro prints) leak future knowledge into backtests.

**Fix.** Use AS-OF / filing-date timestamps (SEC filing acceptance timestamp, ALFRED vintage macro data), never period-end dates.

**Why most people skip it.** Standard fundamental APIs return Q4 numbers stamped Dec 31 even though the 10-K was filed in late February.

**How to do it.** edgartools filing timestamps + FRED/ALFRED vintage series + Sharadar point-in-time.

**Desk agent:** `DATA-03`, Corporate Action &amp; Roll Normalizer. **ID:** PR-017

**Your next step.** To let Claude check live numbers for you, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

[← Learning](learning.md) · [All problems](README.md) · [News and macro →](news-and-macro.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
