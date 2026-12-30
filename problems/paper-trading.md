[Problems](README.md) / Paper trading

# Paper trading

Problems with practice trading and knowing when to go live. 8 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Skipping paper trading and deploying a freshly backtested bot directly with full live capital.

**Fix.** Enforce a mandatory 30–60 day (or 50+ trade) paper/shadow staging gate before any real money touches the strategy.

**Why most people skip it.** Impatience and FOMO push traders straight to live production.

**How to do it.** Alpaca Paper, IBKR Paper, Freqtrade dry-run, Binance/Hyperliquid Testnet + PAPER-01.

**Desk agent:** `PAPER-01`, Live-Feed Paper Runner. **ID:** PR-064

### Not comparing live paper fills against what the backtester predicted on the exact same timestamps.

**Fix.** Run an automated Shadow Reconciliation Agent every night comparing paper fills vs backtest replay.

**Why most people skip it.** Without daily reconciliation, subtle data-feed or execution bugs go unnoticed until real capital is lost.

**How to do it.** PAPER-02 Backtest-vs-Paper Drift Detector (alerts if signal match &lt; 98% or slippage &gt; 1.5x model).

**Desk agent:** `PAPER-02`, Backtest-vs-Paper Drift Detector. **ID:** PR-065

### Paper trading fills are unrealistically generous (instant fills at limit touch, zero queue priority).

**Fix.** Require price to trade \*through\* limit price in paper mode, then graduate to micro-live (&#36;500–&#36;2,000) to measure real fills.

**Why most people skip it.** Broker paper engines fill resting limits on a single touch, inflating passive-strategy results.

**How to do it.** PAPER-03 Micro-Live Canary Stage (5–10% target size) + real-fill slippage logger.

**Desk agent:** `PAPER-03`, Micro-Live Canary Controller. **ID:** PR-066

### No objective promotion criteria: traders promote paper bots based on 'feeling ready' after 3 winning trades.

**Fix.** Define a signed Promotion Checklist: min trades, signal parity &gt;= 98%, slippage within budget, zero unhandled exceptions.

**Why most people skip it.** Subjective promotion lets broken bots into live capital during lucky streaks.

**How to do it.** PAPER-04 Promotion Gate Controller (Human sign-off required \[H\]).

**Desk agent:** `PAPER-04`, Promotion Gate Auditor. **ID:** PR-067

### Testnet crypto order books have completely different liquidity and volatility than mainnet.

**Fix.** Use mainnet live market data fed into a local dry-run simulator rather than illiquid exchange testnets.

**Why most people skip it.** Exchange testnets have fake prices and erratic matching engines.

**How to do it.** Freqtrade dry-run / Hummingbot paper / NautilusTrader sandbox against live mainnet WebSockets.

**Desk agent:** `PAPER-01`, Live-Feed Paper Runner. **ID:** PR-068

### Failing to test crash recovery, partial fills, and restart idempotency before going live.

**Fix.** Run chaos drills in paper mode: kill process mid-order, drop internet for 5 minutes, verify clean state recovery.

**Why most people skip it.** A bot that restarts and duplicates an open position can 2x leverage instantly.

**How to do it.** PAPER-05 Chaos &amp; Idempotency Drill (client_order_id deduplication + broker state sync on boot).

**Desk agent:** `PAPER-05`, Chaos &amp; Crash-Recovery Tester. **ID:** PR-069

### No staging environment for broker API or library upgrades.

**Fix.** Pin dependencies in Docker/uv lockfiles and soak every broker SDK or strategy update in paper for 48 hours.

**Why most people skip it.** Running pip install -U on a live trading VPS breaks API payloads mid-session.

**How to do it.** Docker + uv.lock + PAPER-06 Release Staging Pipeline.

**Desk agent:** `PAPER-06`, Release &amp; Dependency Soak Manager. **ID:** PR-070

### Mixing paper and live API keys in the same config file, leading to accidental live orders during tests.

**Fix.** Enforce physically separate env profiles, distinct account prefixes, and an explicit LIVE_TRADING=true safety lock.

**Why most people skip it.** Copy-pasting keys between scripts has caused countless accidental live market orders.

**How to do it.** IBKR AI Partition / Robinhood Agentic Account / SOPS-encrypted separate .env.paper vs .env.live.

**Desk agent:** `SEC-01`, API Key Vault &amp; Permission Auditor. **ID:** PR-071

**Your next step.** To see if your broker works with Claude, look it up first: [brokers and platforms that work with Claude](https://quants.md/brokers/).

[← Backtesting](backtesting.md) · [All problems](README.md) · [Placing orders →](placing-orders.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
