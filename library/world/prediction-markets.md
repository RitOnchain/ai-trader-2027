[Library](../README.md) / [World](README.md) / Prediction Markets (Event Contracts)

# Prediction Markets (Event Contracts)

What to know before you trade this market: traps, data, brokers, tools and rules. Guide MK-010.

**How to use this**

- Read the traps first. They are the things that cost new traders money in this market.
- Prices, hours and rules change, and hours are the usual session. Check them with the exchange, the broker and the regulator.
- To see if your broker works with Claude, look it up first: [brokers and platforms that work with Claude](https://quants.md/brokers/).

## Traps to know first

- Binary &#36;0/&#36;1 payoff (tail risk is 100% of stake).
- Resolution-source wording nuances (e.g., UMA oracle disputes on Polymarket).
- Thin mid-book liquidity.
- Capital lockup time-value cost (a 95c Yes contract settling in 6 months yields only \~10% APR).

## Where to get data

- **Free:** Polymarket Gamma &amp; CLOB APIs, Kalshi Market Data API, Metaculus / Manifold probabilities, Polling aggregators.
- **Paid:** News wires (Finnhub/Benzinga) for faster event repricing.

## Brokers and venues

- Polymarket (Polygon USDC CLOB, non-US / geo-restricted), Kalshi (CFTC-regulated US exchange with REST/WebSocket API), Interactive Brokers ForecastEx.

## Tools

- py-clob-client, agents, poly-maker, Awesome-Prediction-Market-Tools, CloddsBot.

## Rules and tax

- Kalshi/ForecastEx are CFTC-regulated in the US. Polymarket enforces geo-restrictions (check local legality before trading). Tax treatment varies (event contracts / capital gains / miscellaneous income, confirm with local CPA/CA).

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
