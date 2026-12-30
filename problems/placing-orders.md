[Problems](README.md) / Placing orders

# Placing orders

Problems with getting filled at a fair price. 10 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Slamming market orders into thin books and bleeding 20–100 bps per round-trip in slippage.

**Fix.** Use passive post-only limit orders, mid-peg/adaptive algos, or TWAP/VWAP slicing for larger tickets.

**Why most people skip it.** Market orders are 1 line of code; smart limit chasing takes engineering.

**How to do it.** IBKR Adaptive Algo, Hyperliquid ALO (post-only), CCXT limit-chase execution adapter + EXEC-01.

**Desk agent:** `EXEC-01`, Smart Order &amp; Passive Limit Router. **ID:** PR-072

### Duplicate orders or orphaned stop-losses when network timeouts obscure whether an order was accepted.

**Fix.** Attach deterministic client_order_id (UUID/hash) to every order and reconcile open orders with broker before retrying.

**Why most people skip it.** Naive retry loops on HTTP 504 timeouts send the same buy order 5 times.

**How to do it.** EXEC-02 Idempotent Order Manager + broker-truth reconciliation loop every 5–15 seconds.

**Desk agent:** `EXEC-02`, Idempotent Order State Manager. **ID:** PR-073

### Partial fills leave mismatched hedge legs (e.g., spot bought, perp short unfilled in a basis trade).

**Fix.** Implement atomic leg-monitoring with automatic timeout-sweep or hedge-rebalance on partial fills.

**Why most people skip it.** Unhedged legs turn a 'delta-neutral' trade into naked directional exposure.

**How to do it.** EXEC-03 Multi-Leg Coordinator (Hummingbot / NautilusTrader / custom async leg watcher).

**Desk agent:** `EXEC-03`, Multi-Leg &amp; Hedge Coordinator. **ID:** PR-074

### Broker API disconnects, daily token expirations (India Zerodha/Dhan 2FA), or maintenance windows halt bots silently.

**Fix.** Automate morning auth check + pre-session health probe + instant Telegram/SMS alert if auth fails before open.

**Why most people skip it.** Indian brokers require daily 2FA TOTP/login per SEBI rules; bots fail at 09:15 IST if auth isn't verified at 08:45.

**How to do it.** EXEC-04 Pre-Session Auth &amp; Connectivity Probe + static IP VPS (AWS Mumbai / Singapore).

**Desk agent:** `EXEC-04`, Pre-Session Auth &amp; Broker Health Probe. **ID:** PR-075

### Chasing fills during the first 1–5 minutes of equity open when spreads are 3–5x wider.

**Fix.** Apply an Opening Spread Guard that delays non-opening strategies until spreads normalize below threshold.

**Why most people skip it.** Opening auction imbalances create massive wicks that trigger tight stops immediately.

**How to do it.** EXEC-05 Spread &amp; Auction Guard.

**Desk agent:** `EXEC-05`, Spread Guard &amp; Execution TCA Logger. **ID:** PR-076

### Letting an AI agent place live orders with zero human review or bounded capital sandbox.

**Fix.** Start in Human-Review mode \[R\] (agent drafts order, human clicks approve); graduate only to bounded AI Partitions \[A\].

**Why most people skip it.** Granting an LLM root access to your entire brokerage account risks catastrophic hallucinated sizing.

**How to do it.** IBKR AI Partition, Robinhood Agentic Account, Alpaca Paper→Subaccount, EXEC-06 Approval Router.

**Desk agent:** `EXEC-06`, Human-Review &amp; AI-Partition Router. **ID:** PR-077

### DeFi / on-chain trades getting sandwich-attacked by MEV bots on public mempools.

**Fix.** Route swaps through MEV-protected RPCs (Flashbots Protect, MEV Blocker, Jito bundles) with tight slippage caps.

**Why most people skip it.** Default public RPC swaps leak intent and lose 0.5–3% to sandwich bots.

**How to do it.** Flashbots Protect (ETH), Jito (Solana), CoW Swap intents, strict max-slippage bps.

**Desk agent:** `EXEC-07`, DeFi, DEX &amp; MEV-Protected Router. **ID:** PR-078

### Stop-loss hunting / flash-wick liquidations on thinly traded crypto perps or Indian weekly options.

**Fix.** Use mark-price stops (not last-price), wider volatility-adjusted stops with smaller size, or hard option-defined risk.

**Why most people skip it.** Tight last-price stops on illiquid strikes get triggered by single-second spikes.

**How to do it.** Exchange mark-price trigger type + defined-risk spreads + EXEC-01.

**Desk agent:** `EXEC-01`, Smart Order &amp; Passive Limit Router. **ID:** PR-079

### Ignoring broker/exchange rate limits causes 429 rejections right when trying to exit a losing trade.

**Fix.** Reserve a dedicated priority rate-limit bucket strictly for risk-reducing / exit orders.

**Why most people skip it.** Data-polling loops consume 100% of API quota and block emergency close orders.

**How to do it.** Separate WebSocket data feed from REST order client + priority exit queue in EXEC-02.

**Desk agent:** `EXEC-02`, Idempotent Order State Manager. **ID:** PR-080

### Never measuring actual implementation shortfall (decision price vs fill price).

**Fix.** Log decision timestamp, mid-price at signal, arrival price, and final fill price for every order to measure slippage bps.

**Why most people skip it.** Without TCA (Transaction Cost Analysis), traders never know if execution drift is eating their alpha.

**How to do it.** EXEC-05 Execution TCA Logger → DuckDB/Postgres weekly slippage report.

**Desk agent:** `EXEC-05`, Spread Guard &amp; Execution TCA Logger. **ID:** PR-081

**Your next step.** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/).

[← Paper trading](paper-trading.md) · [All problems](README.md) · [Size and risk →](size-and-risk.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
