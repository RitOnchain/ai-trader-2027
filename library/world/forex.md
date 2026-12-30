[Library](../README.md) / [World](README.md) / Spot Forex (G10 &amp; Emerging Markets)

# Spot Forex (G10 &amp; Emerging Markets)

What to know before you trade this market: traps, data, brokers, tools and rules. Guide MK-007.

**How to use this**

- Read the traps first. They are the things that cost new traders money in this market.
- Prices, hours and rules change, and hours are the usual session. Check them with the exchange, the broker and the regulator.
- To see if your broker works with Claude, look it up first: [brokers and platforms that work with Claude](https://quants.md/brokers/).

## Traps to know first

- Decentralized OTC market (no unified exchange volume.
- Broker tick volume is proxy).
- 5pm NY rollover/swap fees (triple swap on Wednesdays).
- Massive spreads during 17:00–17:15 EST rollover and tier-1 NFP/CPI releases.
- Broker B-book conflict on unregulated offshore shops.

## Where to get data

- **Free:** OANDA practice API, Dukascopy historical tick data (free!), HistData, Alpha Vantage.
- **Paid:** TrueFX, Polygon FX, LMAX, Refinitiv.

## Brokers and venues

- OANDA (clean REST/v20 API), Interactive Brokers (IDEALPRO institutional spreads), Pepperstone / IC Markets (cTrader / MT5 / FIX), IG Group, Saxo.

## Tools

- NautilusTrader, Backtrader, cTrader Automate, PyTrader (MT4/MT5 bridge), ForexFactory calendar.

## Rules and tax

- CFTC/NFA (50:1 US cap, FIFO rule, no hedging), FCA/ESMA (30:1), ASIC. India residents: FEMA strictly restricts retail offshore FX trading to INR-paired contracts on NSE/BSE/MSEI, do NOT violate FEMA with unauthorized offshore FX brokers.

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
