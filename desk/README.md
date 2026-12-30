# Your AI trading desk

A trading firm has people for research, charts, risk and records. You have Claude. This desk splits the work into **24 departments and 168 agents**. An agent is one skill with one job. **40 workflows** run several agents in order.

You do not need all of it. Start with one workflow: [Run my morning brief](../skills/flow-wf01-pre-market-morning-desk-brief/SKILL.md).

## Three letters keep you in charge

Every agent and workflow has one letter. It says who decides.

| Letter | What it means | Example |
|---|---|---|
| **A** | Runs on its own. It reads, checks and reports. A few safety agents can also close or lock things, inside limits you set first. | [MAC-01 Economic Calendar & Blackout Guard](../skills/desk-mac-01-economic-calendar-blackout-guard/SKILL.md) |
| **R** | Waits for your yes. Claude prepares it, then stops. | [EXEC-06 Human-Review & AI-Partition Router](../skills/desk-exec-06-human-review-ai-partition-router/SKILL.md) |
| **H** | You do it yourself. Claude gives you facts and a checklist. | [PORT-03 Custody, Counterparty & Reserve Sweep](../skills/desk-port-03-custody-counterparty-reserve-sweep/SKILL.md) |

Agents: 125 are A, 25 are R, 18 are H. Workflows: 17 are A, 15 are R, 8 are H.

## A trading day on the desk

```mermaid
flowchart TD
    A["Before the open<br/>brief and safety check"] --> B["Setup alert<br/>from last night's list"]
    B --> C["Chart, stop and size<br/>checked"]
    C --> D{"Risk check<br/>passes?"}
    D -- No --> B
    D -- Yes --> E{"Your yes?"}
    E -- No --> B
    E -- Yes --> F["Order, on paper first"]
    F --> G["After the close<br/>log, grade, back up"]
    G --> H["Night scan<br/>for tomorrow"]
    H --> A
    K["Loss limit or tilt"] -. stops the day .-> G
```

## Switch it on in four stages

Do not start everything at once. Move to the next stage when the last one feels boring.

### Stage 1: Core (12 departments, 84 agents)

Learn, plan, test, size and stay safe. Everything here works with paper money.

```text
/plugin install desk-1-core@ai-trader
```

| Department | What it looks after | Agents |
|---|---|---|
| **Command** (CMD) | Plans the day, sorts alerts, and holds anything that needs your yes | [01](../skills/desk-cmd-01-desk-orchestrator/SKILL.md "Desk Orchestrator") [02](../skills/desk-cmd-02-approval-gatekeeper/SKILL.md "Approval Gatekeeper") [03](../skills/desk-cmd-03-capital-allocator/SKILL.md "Capital Allocator") [04](../skills/desk-cmd-04-playbook-skill-md-compiler/SKILL.md "Playbook & SKILL.md Compiler") [05](../skills/desk-cmd-05-alert-noise-triage-router/SKILL.md "Alert & Noise Triage Router") [06](../skills/desk-cmd-06-weekly-desk-ceo-reviewer/SKILL.md "Weekly Desk CEO Reviewer") [07](../skills/desk-cmd-07-incident-post-mortem-lead/SKILL.md "Incident & Post-Mortem Lead") |
| **Learning** (LRN) | Teaches you costs, sizing and testing before real money | [01](../skills/desk-lrn-01-curriculum-stage-coach/SKILL.md "Curriculum & Stage Coach") [02](../skills/desk-lrn-02-playbook-structurer/SKILL.md "Playbook Structurer") [03](../skills/desk-lrn-03-discretionary-to-rules-interviewer/SKILL.md "Discretionary-to-Rules Interviewer") [04](../skills/desk-lrn-04-coding-for-traders-tutor/SKILL.md "Coding-for-Traders Tutor") [05](../skills/desk-lrn-05-market-microstructure-librarian/SKILL.md "Market Microstructure Librarian") [06](../skills/desk-lrn-06-academic-paper-book-distiller/SKILL.md "Academic Paper & Book Distiller") [07](../skills/desk-lrn-07-metrics-statistics-explainer/SKILL.md "Metrics & Statistics Explainer") |
| **Market data** (DATA) | Gets live prices and clean history, so Claude never guesses a number | [01](../skills/desk-data-01-live-mcp-data-gateway/SKILL.md "Live MCP Data Gateway") [02](../skills/desk-data-02-historical-lakehouse-builder/SKILL.md "Historical Lakehouse Builder") [03](../skills/desk-data-03-corporate-action-roll-normalizer/SKILL.md "Corporate Action & Roll Normalizer") [04](../skills/desk-data-04-timezone-exchange-calendar-guard/SKILL.md "Timezone & Exchange Calendar Guard") [05](../skills/desk-data-05-websocket-feed-watchdog/SKILL.md "WebSocket & Feed Watchdog") [06](../skills/desk-data-06-data-spend-optimizer/SKILL.md "Data Spend Optimizer") [07](../skills/desk-data-07-order-book-tick-recorder/SKILL.md "Order-Book & Tick Recorder") |
| **Finding trades** (SCRN) | Scans markets and hands you a short list | [01](../skills/desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md "Nightly Multi-Market Universe Scanner") [02](../skills/desk-scrn-02-liquidity-tradability-gate/SKILL.md "Liquidity & Tradability Gate") [03](../skills/desk-scrn-03-sector-relative-strength-matrix/SKILL.md "Sector & Relative Strength Matrix") [04](../skills/desk-scrn-04-crypto-funding-basis-radar/SKILL.md "Crypto Funding & Basis Radar") [05](../skills/desk-scrn-05-prediction-market-mispricing-scanner/SKILL.md "Prediction Market Mispricing Scanner") [06](../skills/desk-scrn-06-pre-breakout-proximity-alert-engine/SKILL.md "Pre-Breakout Proximity Alert Engine") [07](../skills/desk-scrn-07-unusual-volume-options-flow-scanner/SKILL.md "Unusual Volume & Options Flow Scanner") |
| **Charts** (TECH) | Trend, levels, stops and setup grades from real price data | [01](../skills/desk-tech-01-orthogonal-feature-indicator-engine/SKILL.md "Orthogonal Feature & Indicator Engine") [02](../skills/desk-tech-02-multi-timeframe-alignment-agent/SKILL.md "Multi-Timeframe Alignment Agent") [03](../skills/desk-tech-03-objective-key-level-vwap-mapper/SKILL.md "Objective Key-Level & VWAP Mapper") [04](../skills/desk-tech-04-structured-numerical-chart-analyst/SKILL.md "Structured Numerical Chart Analyst") [05](../skills/desk-tech-05-volatility-atr-stop-target-architect/SKILL.md "Volatility & ATR Stop-Target Architect") [06](../skills/desk-tech-06-market-breadth-internals-monitor/SKILL.md "Market Breadth & Internals Monitor") [07](../skills/desk-tech-07-orderflow-footprint-summarizer/SKILL.md "Orderflow & Footprint Summarizer") |
| **Backtesting** (BTEST) | Tests the rules on old data and tries hard to break them | [01](../skills/desk-btest-01-walk-forward-purged-cv-engine/SKILL.md "Walk-Forward & Purged-CV Engine") [02](../skills/desk-btest-02-overfitting-dsr-pbo-auditor/SKILL.md "Overfitting, DSR & PBO Auditor") [03](../skills/desk-btest-03-cross-sectional-robustness-tester/SKILL.md "Cross-Sectional Robustness Tester") [04](../skills/desk-btest-04-cost-slippage-capacity-stress-tester/SKILL.md "Cost, Slippage & Capacity Stress Tester") [05](../skills/desk-btest-05-monte-carlo-tail-risk-simulator/SKILL.md "Monte Carlo & Tail-Risk Simulator") [06](../skills/desk-btest-06-regime-crisis-attribution-slicer/SKILL.md "Regime & Crisis Attribution Slicer") [07](../skills/desk-btest-07-adversarial-red-team-quant/SKILL.md "Adversarial Red-Team Quant") |
| **Paper trading** (PAPER) | Runs the rules on live prices with pretend money | [01](../skills/desk-paper-01-live-feed-paper-runner/SKILL.md "Live-Feed Paper Runner") [02](../skills/desk-paper-02-backtest-vs-paper-drift-detector/SKILL.md "Backtest-vs-Paper Drift Detector") [03](../skills/desk-paper-03-micro-live-canary-controller/SKILL.md "Micro-Live Canary Controller") [04](../skills/desk-paper-04-promotion-gate-auditor/SKILL.md "Promotion Gate Auditor") [05](../skills/desk-paper-05-chaos-crash-recovery-tester/SKILL.md "Chaos & Crash-Recovery Tester") [06](../skills/desk-paper-06-release-dependency-soak-manager/SKILL.md "Release & Dependency Soak Manager") [07](../skills/desk-paper-07-paper-performance-readiness-tracker/SKILL.md "Paper Performance & Readiness Tracker") |
| **Position size** (SIZE) | Works out how much to buy, and when to go smaller | [01](../skills/desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md "Fixed-Fractional & Volatility-Target Sizer") [02](../skills/desk-size-02-fractional-kelly-edge-confidence-sizer/SKILL.md "Fractional Kelly & Edge-Confidence Sizer") [03](../skills/desk-size-03-equity-curve-drawdown-throttler/SKILL.md "Equity-Curve Drawdown Throttler") [04](../skills/desk-size-04-regime-volatility-multiplier/SKILL.md "Regime & Volatility Multiplier") [05](../skills/desk-size-05-pyramiding-scaling-in-controller/SKILL.md "Pyramiding & Scaling-In Controller") [06](../skills/desk-size-06-multi-currency-margin-converter/SKILL.md "Multi-Currency & Margin Converter") [07](../skills/desk-size-07-strategy-capital-budgeter/SKILL.md "Strategy Capital Budgeter") |
| **Risk limits** (RISK) | Daily loss limits, order checks and overnight gap tests | [01](../skills/desk-risk-01-hard-daily-weekly-loss-kill-switch/SKILL.md "Hard Daily/Weekly Loss Kill Switch") [02](../skills/desk-risk-02-correlation-beta-cluster-monitor/SKILL.md "Correlation & Beta Cluster Monitor") [03](../skills/desk-risk-03-pre-trade-deterministic-firewall/SKILL.md "Pre-Trade Deterministic Firewall") [04](../skills/desk-risk-04-margin-leverage-liquidation-guard/SKILL.md "Margin, Leverage & Liquidation Guard") [05](../skills/desk-risk-05-overnight-gap-tail-risk-stress-tester/SKILL.md "Overnight Gap & Tail-Risk Stress Tester") [06](../skills/desk-risk-06-options-derivatives-greeks-guard/SKILL.md "Options & Derivatives Greeks Guard") [07](../skills/desk-risk-07-independent-risk-audit-reporter/SKILL.md "Independent Risk Audit Reporter") |
| **Journal** (JRNL) | Logs trades, grades your rules, and finds the leaks | [01](../skills/desk-jrnl-01-automated-api-fill-ingestor-tagger/SKILL.md "Automated API Fill Ingestor & Tagger") [02](../skills/desk-jrnl-02-rule-adherence-process-grader/SKILL.md "Rule-Adherence & Process Grader") [03](../skills/desk-jrnl-03-mfe-mae-exit-efficiency-analyzer/SKILL.md "MFE/MAE & Exit-Efficiency Analyzer") [04](../skills/desk-jrnl-04-weekly-edge-attribution-leak-plugger/SKILL.md "Weekly Edge Attribution & Leak Plugger") [05](../skills/desk-jrnl-05-edge-decay-strategy-retirement-monitor/SKILL.md "Edge Decay & Strategy Retirement Monitor") [06](../skills/desk-jrnl-06-screenshot-replay-archive-builder/SKILL.md "Screenshot & Replay Archive Builder") [07](../skills/desk-jrnl-07-quarterly-deep-dive-performance-report/SKILL.md "Quarterly Deep-Dive Performance Report") |
| **Mindset** (PSYC) | Spots tilt, boredom trades and chasing | [01](../skills/desk-psyc-01-real-time-tilt-revenge-detector/SKILL.md "Real-Time Tilt & Revenge Detector") [02](../skills/desk-psyc-02-overtrading-boredom-cap-enforcer/SKILL.md "Overtrading & Boredom Cap Enforcer") [03](../skills/desk-psyc-03-pre-session-cognitive-readiness-coach/SKILL.md "Pre-Session Cognitive Readiness Coach") [04](../skills/desk-psyc-04-post-windfall-euphoria-guard/SKILL.md "Post-Windfall Euphoria Guard") [05](../skills/desk-psyc-05-fomo-social-media-detox-filter/SKILL.md "FOMO & Social-Media Detox Filter") [06](../skills/desk-psyc-06-loss-recovery-drawdown-coach/SKILL.md "Loss-Recovery & Drawdown Coach") [07](../skills/desk-psyc-07-weekly-behavioral-pattern-synthesizer/SKILL.md "Weekly Behavioral Pattern Synthesizer") |
| **Security** (SEC) | Protects keys, logins, wallets and AI permissions | [01](../skills/desk-sec-01-api-key-vault-permission-auditor/SKILL.md "API Key Vault & Permission Auditor") [02](../skills/desk-sec-02-prompt-injection-untrusted-data-firewall/SKILL.md "Prompt-Injection & Untrusted-Data Firewall") [03](../skills/desk-sec-03-git-codebase-secret-scanner/SKILL.md "Git & Codebase Secret Scanner") [04](../skills/desk-sec-04-vps-network-hardening-auditor/SKILL.md "VPS & Network Hardening Auditor") [05](../skills/desk-sec-05-hardware-wallet-defi-signing-hygiene/SKILL.md "Hardware Wallet & DeFi Signing Hygiene") [06](../skills/desk-sec-06-account-2fa-phishing-defense-monitor/SKILL.md "Account 2FA & Phishing Defense Monitor") [07](../skills/desk-sec-07-broker-mcp-ai-partition-scope-reviewer/SKILL.md "Broker MCP & AI-Partition Scope Reviewer") |

### Stage 2: Research (6 departments, 42 agents)

Add news, the economy, company research, your own strategies and code.

```text
/plugin install desk-2-research@ai-trader
```

| Department | What it looks after | Agents |
|---|---|---|
| **Economy and calendar** (MAC) | Watches rates, central banks, big releases and the kind of market you are in | [01](../skills/desk-mac-01-economic-calendar-blackout-guard/SKILL.md "Economic Calendar & Blackout Guard") [02](../skills/desk-mac-02-volatility-regime-classifier/SKILL.md "Volatility & Regime Classifier") [03](../skills/desk-mac-03-cross-asset-lead-lag-monitor/SKILL.md "Cross-Asset Lead-Lag Monitor") [04](../skills/desk-mac-04-central-bank-policy-parser/SKILL.md "Central Bank & Policy Parser") [05](../skills/desk-mac-05-global-session-handover-brief/SKILL.md "Global Session Handover Brief") [06](../skills/desk-mac-06-inflation-growth-credit-pulse/SKILL.md "Inflation, Growth & Credit Pulse") [07](../skills/desk-mac-07-expiry-rebalance-calendar-tracker/SKILL.md "Expiry & Rebalance Calendar Tracker") |
| **News and filings** (NEWS) | Reads headlines, company filings and posts, and throws out the noise | [01](../skills/desk-news-01-headline-triage-materiality-scorer/SKILL.md "Headline Triage & Materiality Scorer") [02](../skills/desk-news-02-sec-exchange-filing-transcript-diff/SKILL.md "SEC/Exchange Filing & Transcript Diff") [03](../skills/desk-news-03-social-x-sentiment-anti-bot-filter/SKILL.md "Social & X Sentiment Anti-Bot Filter") [04](../skills/desk-news-04-second-order-catalyst-sympathy-mapper/SKILL.md "Second-Order Catalyst & Sympathy Mapper") [05](../skills/desk-news-05-crypto-unlocks-governance-listings-watcher/SKILL.md "Crypto Unlocks, Governance & Listings Watcher") [06](../skills/desk-news-06-analyst-revisions-consensus-tracker/SKILL.md "Analyst Revisions & Consensus Tracker") [07](../skills/desk-news-07-narrative-theme-lifecycle-tracker/SKILL.md "Narrative & Theme Lifecycle Tracker") |
| **Ideas** (IDEA) | Turns hunches into ideas that can be tested, and remembers the ones that failed | [01](../skills/desk-idea-01-hypothesis-card-architect/SKILL.md "Hypothesis Card Architect") [02](../skills/desk-idea-02-multi-family-edge-diversifier/SKILL.md "Multi-Family Edge Diversifier") [03](../skills/desk-idea-03-anomaly-microstructure-miner/SKILL.md "Anomaly & Microstructure Miner") [04](../skills/desk-idea-04-research-graveyard-curator/SKILL.md "Research Graveyard Curator") [05](../skills/desk-idea-05-cross-market-edge-translator/SKILL.md "Cross-Market Edge Translator") [06](../skills/desk-idea-06-x-quant-community-signal-harvester/SKILL.md "X & Quant Community Signal Harvester") [07](../skills/desk-idea-07-feature-factor-lab/SKILL.md "Feature & Factor Lab") |
| **Company and coin research** (FUND) | Checks if a business or a crypto project is healthy | [01](../skills/desk-fund-01-forensic-quality-value-trap-filter/SKILL.md "Forensic Quality & Value-Trap Filter") [02](../skills/desk-fund-02-insider-13f-buyback-flow-tracker/SKILL.md "Insider, 13F & Buyback Flow Tracker") [03](../skills/desk-fund-03-valuation-relative-multiples-engine/SKILL.md "Valuation & Relative Multiples Engine") [04](../skills/desk-fund-04-on-chain-protocol-fundamentals-analyst/SKILL.md "On-Chain & Protocol Fundamentals Analyst") [05](../skills/desk-fund-05-smart-money-whale-wallet-tracker/SKILL.md "Smart-Money & Whale Wallet Tracker") [06](../skills/desk-fund-06-earnings-quality-unit-economics-auditor/SKILL.md "Earnings Quality & Unit Economics Auditor") [07](../skills/desk-fund-07-short-interest-squeeze-risk-analyst/SKILL.md "Short-Interest & Squeeze Risk Analyst") |
| **Strategy design** (STRAT) | Writes exact rules for entry, exit, filters and retirement | [01](../skills/desk-strat-01-strategy-spec-architect/SKILL.md "Strategy Spec Architect") [02](../skills/desk-strat-02-parsimony-parameter-cap-auditor/SKILL.md "Parsimony & Parameter Cap Auditor") [03](../skills/desk-strat-03-exit-payoff-skew-lab/SKILL.md "Exit & Payoff-Skew Lab") [04](../skills/desk-strat-04-regime-gating-meta-labeling-designer/SKILL.md "Regime-Gating & Meta-Labeling Designer") [05](../skills/desk-strat-05-multi-asset-ensemble-architect/SKILL.md "Multi-Asset Ensemble Architect") [06](../skills/desk-strat-06-cost-turnover-viability-modeler/SKILL.md "Cost & Turnover Viability Modeler") [07](../skills/desk-strat-07-strategy-lifecycle-retirement-planner/SKILL.md "Strategy Lifecycle & Retirement Planner") |
| **Coding** (CODE) | Builds the script or bot, and checks it does not cheat | [01](../skills/desk-code-01-modular-strategy-engineer/SKILL.md "Modular Strategy Engineer") [02](../skills/desk-code-02-pine-script-tradingview-engineer/SKILL.md "Pine Script & TradingView Engineer") [03](../skills/desk-code-03-research-to-live-parity-engineer/SKILL.md "Research-to-Live Parity Engineer") [04](../skills/desk-code-04-lookahead-leakage-static-auditor/SKILL.md "Lookahead & Leakage Static Auditor") [05](../skills/desk-code-05-git-experiment-config-librarian/SKILL.md "Git, Experiment & Config Librarian") [06](../skills/desk-code-06-edge-case-resilience-test-writer/SKILL.md "Edge-Case & Resilience Test Writer") [07](../skills/desk-code-07-mcp-skill-integration-builder/SKILL.md "MCP & Skill Integration Builder") |

### Stage 3: Live (4 departments, 28 agents)

Real orders. Switch this on only after a strategy has passed paper trading.

```text
/plugin install desk-3-live@ai-trader
```

| Department | What it looks after | Agents |
|---|---|---|
| **Placing orders** (EXEC) | Drafts orders, checks the broker link, and measures real costs | [01](../skills/desk-exec-01-smart-order-passive-limit-router/SKILL.md "Smart Order & Passive Limit Router") [02](../skills/desk-exec-02-idempotent-order-state-manager/SKILL.md "Idempotent Order State Manager") [03](../skills/desk-exec-03-multi-leg-hedge-coordinator/SKILL.md "Multi-Leg & Hedge Coordinator") [04](../skills/desk-exec-04-pre-session-auth-broker-health-probe/SKILL.md "Pre-Session Auth & Broker Health Probe") [05](../skills/desk-exec-05-spread-guard-execution-tca-logger/SKILL.md "Spread Guard & Execution TCA Logger") [06](../skills/desk-exec-06-human-review-ai-partition-router/SKILL.md "Human-Review & AI-Partition Router") [07](../skills/desk-exec-07-defi-dex-mev-protected-router/SKILL.md "DeFi, DEX & MEV-Protected Router") |
| **Portfolio** (PORT) | Compares you with the index, spreads risk, and moves profit somewhere safer | [01](../skills/desk-port-01-benchmark-alpha-attribution-engine/SKILL.md "Benchmark & Alpha Attribution Engine") [02](../skills/desk-port-02-cross-strategy-portfolio-optimizer/SKILL.md "Cross-Strategy Portfolio Optimizer") [03](../skills/desk-port-03-custody-counterparty-reserve-sweep/SKILL.md "Custody, Counterparty & Reserve Sweep") [04](../skills/desk-port-04-tail-risk-crash-hedge-advisor/SKILL.md "Tail-Risk & Crash Hedge Advisor") [05](../skills/desk-port-05-cash-yield-collateral-optimizer/SKILL.md "Cash Yield & Collateral Optimizer") [06](../skills/desk-port-06-currency-home-base-fx-hedger/SKILL.md "Currency & Home-Base FX Hedger") [07](../skills/desk-port-07-long-term-compounding-runway-planner/SKILL.md "Long-Term Compounding & Runway Planner") |
| **Servers and costs** (MON) | Keeps bots, backups and AI bills under control | [01](../skills/desk-mon-01-vps-docker-process-uptime-guardian/SKILL.md "VPS, Docker & Process Uptime Guardian") [02](../skills/desk-mon-02-api-latency-error-rate-tracker/SKILL.md "API Latency & Error-Rate Tracker") [03](../skills/desk-mon-03-dead-mans-switch-failover-controller/SKILL.md "Dead-Man's Switch & Failover Controller") [04](../skills/desk-mon-04-log-aggregation-anomaly-detector/SKILL.md "Log Aggregation & Anomaly Detector") [05](../skills/desk-mon-05-llm-cloud-spend-cost-controller/SKILL.md "LLM & Cloud Spend Cost Controller") [06](../skills/desk-mon-06-database-backup-disaster-recovery/SKILL.md "Database Backup & Disaster Recovery") [07](../skills/desk-mon-07-broker-exchange-api-changelog-watcher/SKILL.md "Broker & Exchange API Changelog Watcher") |
| **Options, futures and perps** (DERIV) | Specialist help for options, expiry days, funding and futures rolls | [01](../skills/desk-deriv-01-dealer-gamma-gex-positioning-analyst/SKILL.md "Dealer Gamma (GEX) & Positioning Analyst") [02](../skills/desk-deriv-02-iv-rank-skew-earnings-move-pricer/SKILL.md "IV Rank, Skew & Earnings-Move Pricer") [03](../skills/desk-deriv-03-defined-risk-spread-structure-builder/SKILL.md "Defined-Risk Spread & Structure Builder") [04](../skills/desk-deriv-04-0dte-weekly-expiry-risk-specialist/SKILL.md "0DTE & Weekly Expiry Risk Specialist") [05](../skills/desk-deriv-05-crypto-perp-basis-funding-arb-specialist/SKILL.md "Crypto Perp Basis & Funding Arb Specialist") [06](../skills/desk-deriv-06-futures-roll-term-structure-analyst/SKILL.md "Futures Roll & Term-Structure Analyst") [07](../skills/desk-deriv-07-volatility-surface-dispersion-researcher/SKILL.md "Volatility Surface & Dispersion Researcher") |

### Stage 4: Scale (2 departments, 14 agents)

Tax records and prop firm accounts, for when there is something to manage.

```text
/plugin install desk-4-scale@ai-trader
```

| Department | What it looks after | Agents |
|---|---|---|
| **Tax records** (TAX) | Keeps tax records and questions ready for your accountant | [01](../skills/desk-tax-01-continuous-trade-cost-basis-ledger/SKILL.md "Continuous Trade & Cost-Basis Ledger") [02](../skills/desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md "Wash-Sale & Jurisdictional Rule Monitor") [03](../skills/desk-tax-03-estimated-tax-reserve-quarterly-set-aside/SKILL.md "Estimated Tax Reserve & Quarterly Set-Aside") [04](../skills/desk-tax-04-tax-loss-harvesting-scanner/SKILL.md "Tax-Loss Harvesting Scanner") [05](../skills/desk-tax-05-expense-trading-business-deduction-tracker/SKILL.md "Expense & Trading Business Deduction Tracker") [06](../skills/desk-tax-06-audit-trail-regulatory-compliance-packager/SKILL.md "Audit-Trail & Regulatory Compliance Packager") [07](../skills/desk-tax-07-entity-residency-tax-prep-coordinator/SKILL.md "Entity & Residency Tax Prep Coordinator") |
| **Prop firms** (PROP) | Tracks firm rules, fees and payouts | [01](../skills/desk-prop-01-firm-specific-rule-trailing-dd-guard/SKILL.md "Firm-Specific Rule & Trailing-DD Guard") [02](../skills/desk-prop-02-evaluation-roi-expected-value-modeler/SKILL.md "Evaluation ROI & Expected-Value Modeler") [03](../skills/desk-prop-03-funded-account-preservation-controller/SKILL.md "Funded-Account Preservation Controller") [04](../skills/desk-prop-04-multi-account-trade-copier-sync-guard/SKILL.md "Multi-Account Trade Copier & Sync Guard") [05](../skills/desk-prop-05-payout-scheduling-personal-account-bridge/SKILL.md "Payout Scheduling & Personal-Account Bridge") [06](../skills/desk-prop-06-prop-firm-counterparty-rule-change-watcher/SKILL.md "Prop-Firm Counterparty & Rule-Change Watcher") [07](../skills/desk-prop-07-prop-to-live-transition-architect/SKILL.md "Prop-to-Live Transition Architect") |

New to the plugin menu? Run this once first:

```text
/plugin marketplace add RitOnchain/ai-trader-2027
/plugin install library@ai-trader
```

Before stage 3, a strategy should have at least 30 days of paper trading and your signature on [Paper Soak to Chaos Drill to Micro-Live Promotion Gate](../skills/flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate/SKILL.md). Most day traders lose money, so this gate matters more than any strategy.

## Connect what you need

Most skills work with a screenshot or pasted numbers. Add a tool only when a skill asks for one.

- **Live prices:** add a read-only connector first. [Data and broker connectors for Claude](https://quants.md/mcps/)
- **Your own broker:** follow its setup card. [Brokers and platforms that work with Claude](https://quants.md/brokers/)
- **Before a real account:** switch on a paper-only guard and an order size limit. [Safety guards for Claude Code](https://quants.md/hooks/)

These pages are on quants.md, which is made by the same person as this library ([X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)).

## All 40 workflows

| Say this | Who decides | When |
|---|---|---|
| [Run my morning brief](../skills/flow-wf01-pre-market-morning-desk-brief/SKILL.md) | A | Daily, 45 minutes before the open |
| [Is everything ready before I trade?](../skills/flow-wf02-pre-session-auth-broker-health-readiness-gate/SKILL.md) | A | Daily, 30 minutes before the open |
| [Scan the market for tomorrow](../skills/flow-wf03-nightly-multi-market-universe-scan-liquidity-gate/SKILL.md) | A | Daily, after the close |
| [Check this setup and draft the order](../skills/flow-wf04-discretionary-setup-proposal-human-review-order/SKILL.md) | R | When a setup alert fires |
| [Run my approved bot inside a small capped account](../skills/flow-wf05-autonomous-bounded-partition-execution/SKILL.md) | A | When an approved bot sends a signal |
| [Stop everything now](../skills/flow-wf06-real-time-kill-switch-panic-flatten/SKILL.md) | A | When the day's loss reaches 2%, or when you say stop |
| [Test my idea properly](../skills/flow-wf07-hypothesis-card-backtest-red-team-validation-pipeline/SKILL.md) | R | When you have a new idea |
| [Take my strategy from paper to tiny real money](../skills/flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate/SKILL.md) | H | After a strategy passes the final backtest review |
| [Turn my TradingView strategy into safe alerts](../skills/flow-wf09-pine-script-non-repainting-build-webhook-bridge/SKILL.md) | R | When you want a TradingView strategy |
| [These earnings just came out, what changed?](../skills/flow-wf10-earnings-sec-nse-filing-rapid-catalyst-dossier/SKILL.md) | A | When a filing or earnings report comes out |
| [Is there a funding trade worth doing?](../skills/flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop/SKILL.md) | R | Every 15 minutes, or when you ask |
| [Build an options spread for this view](../skills/flow-wf12-options-defined-risk-spread-gex-workflow/SKILL.md) | R | Daily, or before an event |
| [Trade expiry day with strict rules](../skills/flow-wf13-0dte-indian-weekly-expiry-guarded-session/SKILL.md) | R | On expiry days |
| [Find a mispriced prediction market](../skills/flow-wf14-prediction-market-cross-venue-news-lag-scanner/SKILL.md) | R | Every 30 minutes, or when you ask |
| [Check this token and swap it safely](../skills/flow-wf15-defi-on-chain-mev-protected-swap-whale-check/SKILL.md) | H | When you want to buy or sell a token on-chain |
| [Close out my trading day](../skills/flow-wf16-daily-eod-automated-trade-journal-process-audit/SKILL.md) | A | Daily, after the close |
| [Stop me when I tilt](../skills/flow-wf17-real-time-tilt-overtrading-intervention/SKILL.md) | A | All the time while you trade |
| [Do my Sunday review](../skills/flow-wf18-weekly-sunday-edge-attribution-leak-plugger-review/SKILL.md) | A | Every Sunday |
| [Should I retire this strategy?](../skills/flow-wf19-strategy-edge-decay-audit-retirement-protocol/SKILL.md) | R | When a strategy drifts from its test, or falls 10% |
| [Should I hold this overnight?](../skills/flow-wf20-pre-close-overnight-gap-tail-risk-check/SKILL.md) | R | Daily, 30 minutes before the close |
| [Get me through the Fed or CPI](../skills/flow-wf21-macro-event-blackout-post-release-re-entry/SKILL.md) | A | On days with a big release |
| [Rebalance my portfolio this month](../skills/flow-wf22-monthly-portfolio-rebalance-benchmark-profit-sweep/SKILL.md) | H | On the 1st of each month |
| [Keep my prop account alive](../skills/flow-wf23-prop-firm-evaluation-funded-account-guardrail-loop/SKILL.md) | A | All the time while a prop account is open |
| [Check my keys and permissions](../skills/flow-wf24-api-key-security-mcp-scope-secret-leak-audit/SKILL.md) | R | Weekly |
| [Keep my taxes ready all year](../skills/flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack/SKILL.md) | H | Daily for the record, quarterly for the pack |
| [Keep my bot and server healthy](../skills/flow-wf26-24-7-infrastructure-health-dead-man-switch-cost-guard/SKILL.md) | A | All the time, with a daily summary |
| [Turn this paper into something I can test](../skills/flow-wf27-academic-paper-quant-repo-replicated-hypothesis/SKILL.md) | A | Weekly |
| [Turn my best trades into rules](../skills/flow-wf28-discretionary-screenshot-review-codified-rules/SKILL.md) | A | Weekly |
| [Run my algo in India by the rules](../skills/flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop/SKILL.md) | R | Daily, before the Indian market opens |
| [Roll my futures in time](../skills/flow-wf30-futures-contract-roll-first-notice-avoidance/SKILL.md) | R | Weekly |
| [Is this stock healthy enough to hold?](../skills/flow-wf31-forensic-value-trap-promoter-insider-quality-screen/SKILL.md) | A | Weekly |
| [Is this coin risky to hold now?](../skills/flow-wf32-crypto-on-chain-token-unlock-risk-screen/SKILL.md) | A | Daily |
| [The market just changed, what should I do?](../skills/flow-wf33-multi-asset-regime-shift-exposure-re-scaling/SKILL.md) | R | When the market label flips |
| [Update my bot safely](../skills/flow-wf34-broker-sdk-strategy-release-staging-soak/SKILL.md) | R | On every code or library update |
| [Are my real costs worse than I tested?](../skills/flow-wf35-execution-tca-slippage-feedback-loop/SKILL.md) | A | Weekly |
| [Find losses I can use for tax](../skills/flow-wf36-tax-loss-harvesting-year-end-optimization/SKILL.md) | H | Monthly, from October to December |
| [Is crash protection cheap right now?](../skills/flow-wf37-tail-risk-hedge-pricing-convexity-check/SKILL.md) | H | Monthly, or when volatility is low |
| [Something broke, make sure it never happens again](../skills/flow-wf38-post-incident-root-cause-guardrail-upgrade/SKILL.md) | R | After any serious incident |
| [Am I ready for the next stage?](../skills/flow-wf39-quarterly-deep-dive-tearsheet-stage-graduation/SKILL.md) | H | Every quarter |
| [I want to trade a new market](../skills/flow-wf40-new-market-onboarding-venue-spec-certification/SKILL.md) | H | Before you trade any new market |

## Good to know

- **In a chat, nothing runs by itself.** You ask, Claude does the job once. To repeat a job, set up a scheduled task in Claude, or run your own script.
- **No broker needed to start.** Paste numbers, a CSV or a screenshot, and most agents can do the job.
- **Keys and passwords never go in the chat.** Start with [the weekly security check](../skills/playbook-weekly-api-key-mcp-scope-prompt-injection-security/SKILL.md).

[See every skill with a one-line summary](../skills/README.md)

---

[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain) · Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice
