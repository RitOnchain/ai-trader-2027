[Library](../README.md) / [World](README.md) / Equity &amp; Index Options (US OPRA &amp; India NSE)

# Equity &amp; Index Options (US OPRA &amp; India NSE)

What to know before you trade this market: traps, data, brokers, tools and rules. Guide MK-006.

**How to use this**

- Read the traps first. They are the things that cost new traders money in this market.
- Prices, hours and rules change, and hours are the usual session. Check them with the exchange, the broker and the regulator.
- To see if your broker works with Claude, look it up first: [brokers and platforms that work with Claude](https://quants.md/brokers/).

## Traps to know first

- Multi-dimensional risk (Delta, Gamma, Vega, Theta).
- Wide bid-ask spreads on illiquid strikes eat edge instantly.
- American-style early assignment risk (US equity options around ex-dividends) vs European-style cash-settled indices (SPX, Nifty).
- 0DTE gamma explosions.

## Where to get data

- **Free:** Delayed chains via broker APIs/yfinance.
- **Paid:** Polygon Options, Databento OPRA, ORATS (historical + live Greeks), OptionOmega, Unusual Whales, Sensibull / Quantsapp (India).

## Brokers and venues

- US: Interactive Brokers (MCP), tastytrade (API + MCP), Tradier (developer-first options API), TradeStation, Schwab/thinkorswim. India: Zerodha, Dhan, Fyers, Upstox.

## Tools

- ORATS, OptionOmega, OptionNet Explorer, QuantLib, Sensibull, Opstra, DERIV-01..04 agents.

## Rules and tax

- OCC/SEC (US) / SEBI (India). US index options (SPX, NDX, RUT) qualify for Section 1256 60/40 tax.
- Equity options follow standard short/long capital gains. India options taxed as non-speculative business income.

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
