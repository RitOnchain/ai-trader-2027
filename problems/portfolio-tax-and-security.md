[Problems](README.md) / Portfolio, tax and security

# Portfolio, tax and security

Problems with the whole account, tax records and keeping keys safe. 8 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### API keys stored in plaintext .env files or accidentally committed to a public repo get drained in seconds.

**Fix.** Use encrypted vaults (1Password CLI / SOPS / AWS Secrets Manager), IP-whitelist keys, and strictly DISABLE withdrawal permissions.

**Why most people skip it.** Developers rush setup with chmod 644 .env and unrestricted exchange API keys.

**How to do it.** sops + pre-commit gitleaks + exchange IP-whitelist + withdrawal-disabled key policy (SEC-01).

**Desk agent:** `SEC-01`, API Key Vault &amp; Permission Auditor. **ID:** PR-101

### Prompt injection via malicious news headlines, X posts, or token metadata hijacking an autonomous trading agent.

**Fix.** Treat all external text as untrusted data; separate untrusted research LLMs from deterministic execution &amp; risk layers.

**Why most people skip it.** Giving a browsing LLM direct access to order-execution tools lets any webpage trigger trades.

**How to do it.** SEC-02 Prompt-Injection Firewall + strict typed JSON schema between research and execution.

**Desk agent:** `SEC-02`, Prompt-Injection &amp; Untrusted-Data Firewall. **ID:** PR-102

### Tax-season nightmare: thousands of fragmented trades across brokers, crypto CEX/DEX, and perps with missing cost basis.

**Fix.** Sync every trade continuously into an immutable tax ledger (FIFO/LIFO/specific-ID, wash-sale flags, India VDA 30% + 1% TDS / F&amp;O business income).

**Why most people skip it.** Reconstructing 5,000 fills in March/April takes weeks and triggers penalties or overpaid tax.

**How to do it.** Koinly / CoinTracker / TradeLog / Quicko &amp; ClearTax (India) + TAX-01 Continuous Ledger.

**Desk agent:** `TAX-01`, Continuous Trade &amp; Cost-Basis Ledger. **ID:** PR-103

### Accidental US wash-sale disallowances (or Indian F&amp;O tax audit triggers) from high-frequency bot churn.

**Fix.** Run a pre-trade Wash-Sale / Tax-Lot Awareness check for taxable equity accounts and track turnover thresholds for tax audit.

**Why most people skip it.** Bots happily re-buy a stock sold at a loss 2 days earlier, creating phantom tax bills.

**How to do it.** TAX-02 Wash-Sale &amp; Turnover Monitor + CA/CPA quarterly sync.

**Desk agent:** `TAX-02`, Wash-Sale &amp; Jurisdictional Rule Monitor. **ID:** PR-104

### Home internet/power outage or laptop sleep kills live bots mid-session.

**Fix.** Run live execution on a low-latency VPS near the exchange (AWS/Hetzner/Vultr) with systemd, Docker restart, and UPS/failover alerts.

**Why most people skip it.** Running production bots on a personal laptop is an outage waiting to happen.

**How to do it.** Hetzner/AWS VPS + Docker + Uptime Kuma + Prometheus/Grafana + MON-01.

**Desk agent:** `MON-01`, VPS, Docker &amp; Process Uptime Guardian. **ID:** PR-105

### Exchange or broker counterparty failure (FTX-style freeze) wipes out a trader's entire net worth.

**Fix.** Enforce strict custody tiering: keep dry powder in T-bills/bank/hardware cold storage; hold only active margin on exchanges.

**Why most people skip it.** Leaving 100% of net worth on a single offshore crypto exchange invites total loss.

**How to do it.** PORT-03 Counterparty &amp; Custody Allocation Cap + weekly sweep of realized profits.

**Desk agent:** `PORT-03`, Custody, Counterparty &amp; Reserve Sweep. **ID:** PR-106

### Zero portfolio-level attribution: trader doesn't know if their active trading actually beat a simple SPY/Nifty/BTC buy-and-hold.

**Fix.** Benchmark total net-of-tax, net-of-fee risk-adjusted return monthly against passive index + T-bill baseline.

**Why most people skip it.** Many active traders work 40 hours/week to underperform a passive ETF with 3x the drawdown.

**How to do it.** PORT-01 Benchmark &amp; Alpha Attribution Engine (QuantStats vs SPY/Nifty/BTC/T-Bills).

**Desk agent:** `PORT-01`, Benchmark &amp; Alpha Attribution Engine. **ID:** PR-107

### Unbounded LLM API spend from 24/7 polling agents (&#36;500+/month wasted scanning dead overnight charts).

**Fix.** Route routine screening/parsing to deterministic Python + cheap/local models (Ollama/Haiku/Mini); reserve frontier models for deep synthesis.

**Why most people skip it.** Calling frontier LLMs on every 1-minute candle burns cash faster than commissions.

**How to do it.** LiteLLM / OpenRouter model router + Ollama local inference + MON-05 Cost Cap Guard.

**Desk agent:** `MON-05`, LLM &amp; Cloud Spend Cost Controller. **ID:** PR-108

**Your next step.** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/).

[← Journal and mindset](journal-and-mindset.md) · [All problems](README.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
