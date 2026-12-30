[Problems](README.md) / Charts and fundamentals

# Charts and fundamentals

Problems with reading charts and company accounts. 9 on this page.

**How to use this**

- Find the line that sounds like you and do its fix this week. One fix at a time is enough.
- The desk agent is the AI helper that owns the job. See [what each desk agent does](../desk/README.md).

### Indicator soup: stacking 7 collinear oscillators (RSI, Stoch, CCI, MACD) that all measure the same price momentum.

**Fix.** Restrict technical features to orthogonal dimensions: trend/structure, volatility/ATR, volume/liquidity, and relative strength.

**Why most people skip it.** Adding more indicators creates false confidence via redundant confirmation.

**How to do it.** TA-Lib / pandas-ta feature orthogonality check (VIF / correlation matrix) in TECH-01.

**Desk agent:** `TECH-01`, Orthogonal Feature &amp; Indicator Engine. **ID:** PR-036

### Multi-timeframe whiplash: taking a 5m long directly into a daily/weekly resistance supply zone.

**Fix.** Require higher-timeframe (HTF) structure alignment before lower-timeframe (LTF) entries are permitted.

**Why most people skip it.** Zoomed-in intraday charts hide major HTF levels and volume profiles.

**How to do it.** TECH-02 Multi-Timeframe Alignment Agent (Weekly → Daily → 1H → Entry TF).

**Desk agent:** `TECH-02`, Multi-Timeframe Alignment Agent. **ID:** PR-037

### Subjective support/resistance lines that shift every time the trader redraws the chart.

**Fix.** Anchor levels to objective market-generated anchors: prior day/week H/L, anchored VWAP, VPOC/VAH/VAL, and round options strikes.

**Why most people skip it.** Hand-drawn trendlines suffer from confirmation bias.

**How to do it.** Python volume-profile &amp; anchored-VWAP calculator + TradingView lightweight-charts.

**Desk agent:** `TECH-03`, Objective Key-Level &amp; VWAP Mapper. **ID:** PR-038

### Buying value traps (cheap P/E stocks with collapsing free cash flow, rising debt, or dilution).

**Fix.** Automate a fundamental quality &amp; forensic screen (FCF conversion, Piotroski F-Score, Altman Z, share dilution, promoter pledge in India).

**Why most people skip it.** Headline P/E ratios hide accounting deterioration and pending equity dilution.

**How to do it.** edgartools + Screener.in / OpenBB + FUND-01 Quality &amp; Forensic Agent.

**Desk agent:** `FUND-01`, Forensic Quality &amp; Value-Trap Filter. **ID:** PR-039

### Ignoring insider buying/selling, institutional 13F flows, and corporate buyback windows.

**Fix.** Track Form 4 clusters (open-market buys by CEO/CFO) and institutional accumulation alongside technical bases.

**Why most people skip it.** Raw SEC Form 4 XML feeds are noisy with routine 10b5-1 sales.

**How to do it.** edgartools Form 4 filter + OpenInsider + Unusual Whales / Quiver Quant.

**Desk agent:** `FUND-02`, Insider, 13F &amp; Buyback Flow Tracker. **ID:** PR-040

### In crypto, trading tokens without checking TVL, protocol fees, unlock cliffs, and smart-money wallet flows.

**Fix.** Combine on-chain fundamentals (DefiLlama fees/TVL, Dune, Nansen/Arkham flows) with perp OI and funding.

**Why most people skip it.** Crypto traders treat tokens purely as tickers while insiders dump unlock allocations.

**How to do it.** DefiLlama API (free) + Dune API + Tokenomist + FUND-04 On-Chain Fundamental Agent.

**Desk agent:** `FUND-04`, On-Chain &amp; Protocol Fundamentals Analyst. **ID:** PR-041

### Using LLMs to read chart images directly and hallucinate exact price levels.

**Fix.** Pass structured numerical OHLCV + indicator arrays to the LLM via MCP/JSON; use vision only for coarse structure checks.

**Why most people skip it.** Multimodal LLMs misread y-axis numbers on screenshots by 1–5%, ruining stop placement.

**How to do it.** JSON OHLCV + TA-Lib payload to Claude/Grok + tradingmcp.

**Desk agent:** `TECH-04`, Structured Numerical Chart Analyst. **ID:** PR-042

### Ignoring options Greeks and dealer gamma levels when trading major indices (SPX, QQQ, Nifty).

**Fix.** Compute daily GEX (gamma exposure), max-pain, and put/call wall levels to anticipate pin vs trend-expansion days.

**Why most people skip it.** Dealer hedging flows dominate intraday index volatility around zero-gamma flips.

**How to do it.** Polygon Options / Sensibull / Unusual Whales + DERIV-01 Gamma &amp; Vol Desk.

**Desk agent:** `DERIV-01`, Dealer Gamma (GEX) &amp; Positioning Analyst. **ID:** PR-043

### Failing to adapt stop/target distances when asset volatility doubles or halves.

**Fix.** Express all stops, targets, and breakout thresholds in ATR / realized-volatility multiples, never fixed dollar or % numbers.

**Why most people skip it.** Fixed 2% stops get constantly wicked out in high-vol regimes and sit too wide in low-vol regimes.

**How to do it.** ATR-normalized bracket calculator in TECH-05 and SIZE-02.

**Desk agent:** `TECH-05`, Volatility &amp; ATR Stop-Target Architect. **ID:** PR-044

**Your next step.** To see an indicator on your own TradingView chart, copy a ready script: [136 free chart scripts](https://quants.md/tradingview/).

[← Finding trades](finding-trades.md) · [All problems](README.md) · [Building strategies →](building-strategies.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
