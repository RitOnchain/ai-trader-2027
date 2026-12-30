[Library](../README.md) / [World](README.md) / Indian Equities &amp; F&amp;O (NSE, BSE, MCX)

# Indian Equities &amp; F&amp;O (NSE, BSE, MCX)

What to know before you trade this market: traps, data, brokers, tools and rules. Guide MK-002.

**How to use this**

- Read the traps first. They are the things that cost new traders money in this market.
- Prices, hours and rules change, and hours are the usual session. Check them with the exchange, the broker and the regulator.
- To see if your broker works with Claude, look it up first: [brokers and platforms that work with Claude](https://quants.md/brokers/).

## Traps to know first

- Daily 2FA/TOTP broker login mandatory before 09:15 IST.
- Massive retail concentration in weekly index options (SEBI FY26 study: 87.7% individual F&amp;O traders lost money).
- STT, stamp duty, SEBI/exchange charges eat high-turnover edges.
- Physical settlement on stock F&amp;O expiry.

## Where to get data

- **Free/Low-cost:** Broker WebSockets (Zerodha Kite Connect Rs 500–2,000/mo, Dhan HQ Free data API, Fyers, Upstox, Shoonya), NSE Bhavcopy, Screener.in, Chartink.
- **Paid:** TrueData, Global Datafeeds, Sensibull, Quantsapp, Opstra.

## Brokers and venues

- Zerodha (Kite Connect + Kite MCP), Dhan (DhanHQ API + tradehull-dhan-live-algo-skills), Fyers, Upstox, Angel One SmartAPI, Finvasia Shoonya, Interactive Brokers India.

## Tools

- OpenAlgo (open-source India broker bridge), Sensibull, Quantsapp, Chartink, Tradehull skills, Quicko / ClearTax.

## Rules and tax

- SEBI 2025/2026 Retail Algo Rules: Legal for own code up to 10 orders/sec without exchange algo registration, PROVIDED you use a broker-registered static IP, daily 2FA, broker risk checks/kill switch, and Exchange Algo ID. Third-party algos require exchange empanelment. Tax: Equity STCG 20% / LTCG 12.5%.
- F&amp;O is non-speculative business income (slab rate, tax audit rules apply).
- Intraday equity is speculative business income.

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
