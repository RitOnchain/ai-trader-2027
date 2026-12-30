[Library](../README.md) / [World](README.md) / US Equities &amp; ETFs (NYSE, NASDAQ, ARCA)

# US Equities &amp; ETFs (NYSE, NASDAQ, ARCA)

What to know before you trade this market: traps, data, brokers, tools and rules. Guide MK-001.

**How to use this**

- Read the traps first. They are the things that cost new traders money in this market.
- Prices, hours and rules change, and hours are the usual session. Check them with the exchange, the broker and the regulator.
- To see if your broker works with Claude, look it up first: [brokers and platforms that work with Claude](https://quants.md/brokers/).

## Traps to know first

- The old &#36;25,000 day-trader minimum was replaced by new intraday margin rules on June 4, 2026, and brokers have until October 2027 to switch, so ask yours.
- T+1 settlement.
- Pre/post-market thin liquidity.
- Hard-to-borrow short fees &amp; buy-ins.
- 30-day wash-sale rule.

## Where to get data

- **Free:** yfinance (prototyping only), Tiingo, Finnhub, Alpha Vantage, SEC EDGAR (edgartools), OpenBB.
- **Paid:** Polygon.io (&#36;29–&#36;199/mo), Databento (pay-as-you-go), Norgate Data (survivorship-free), Sharadar.

## Brokers and venues

- Interactive Brokers (IBKR API + official AI Integration MCP &amp; AI Partition), Alpaca (alpaca-py, official alpaca-mcp &amp; alpaca-skills), Robinhood (Trading MCP + Agentic Account), tastytrade, TradeStation, Webull, Schwab (no retail MCP yet).

## Tools

- QuantConnect Lean, NautilusTrader, VectorBT, Finviz, TradingView, TradeZella, OpenInsider.

## Rules and tax

- SEC/FINRA regulated. US residents: short-term gains at ordinary income rate.
- Wash-sale disallowance. Non-US/India residents: W-8BEN for 0% US capital gains (taxed in home country), 25%–30% dividend withholding (25% India-US DTAA).
- India LRS &#36;250K/yr outbound cap.

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
