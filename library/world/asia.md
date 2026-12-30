[Library](../README.md) / [World](README.md) / Asian Equities (Japan TSE, Hong Kong HKEX, Singapore SGX, Korea KRX)

# Asian Equities (Japan TSE, Hong Kong HKEX, Singapore SGX, Korea KRX)

What to know before you trade this market: traps, data, brokers, tools and rules. Guide MK-004.

**How to use this**

- Read the traps first. They are the things that cost new traders money in this market.
- Prices, hours and rules change, and hours are the usual session. Check them with the exchange, the broker and the regulator.
- To see if your broker works with Claude, look it up first: [brokers and platforms that work with Claude](https://quants.md/brokers/).

## Traps to know first

- Lunch-break market closures (TSE 11:30–12:30 JST, HKEX 12:00–13:00 HKT).
- Board-lot minimums (e.g., 100-share lots in Japan, variable lots in HK).
- Daily price-limit bands (TSE/KRX).
- FX exposure (JPY carry swings affect Nikkei heavily).

## Where to get data

- **Free:** J-Quants (JPX free tier), AKShare (China/HK), Stooq, OpenBB.
- **Paid:** Interactive Brokers Asia feeds, EODHD, Databento, FactSet/S&amp;P.

## Brokers and venues

- Interactive Brokers (direct DMA across Tokyo, HK, Singapore), Saxo Markets, Moomoo / Futu OpenD API, Tiger Brokers API.

## Tools

- AKShare, Futu OpenD Python SDK, TradingView, ib_async.

## Rules and tax

- FSA (Japan), SFC (HK), MAS (Singapore). HK charges bilateral stamp duty on stock trades.
- Verify home-country foreign-asset reporting (e.g., India Schedule FA).

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
