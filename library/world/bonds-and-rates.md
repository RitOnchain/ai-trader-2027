[Library](../README.md) / [World](README.md) / Bonds, Rates &amp; Yield-Curve Trading

# Bonds, Rates &amp; Yield-Curve Trading

What to know before you trade this market: traps, data, brokers, tools and rules. Guide MK-011.

**How to use this**

- Read the traps first. They are the things that cost new traders money in this market.
- Prices, hours and rules change, and hours are the usual session. Check them with the exchange, the broker and the regulator.
- To see if your broker works with Claude, look it up first: [brokers and platforms that work with Claude](https://quants.md/brokers/).

## Traps to know first

- Price moves inversely to yield.
- Duration/DV01 governs true risk (a 30-year ZB move is \~5x a 2-year ZT move).
- Massive sensitivity to CPI, NFP, Treasury auctions, and central-bank dot plots.
- T-bills pay a yield and can also serve as trading collateral.

## Where to get data

- **Free:** FRED / ALFRED (Treasury yields, spreads, Fed RRP/TGA), US Treasury Fiscal Data API, RBI DBIE (India G-Secs), CME FedWatch.
- **Paid:** Databento (CBOT ZN/ZB/ZT, SOFR SR3), Interactive Brokers fixed income.

## Brokers and venues

- Interactive Brokers (direct Treasury bonds, CBOT futures, bond ETFs), Tradovate/AMP (Treasury &amp; SOFR futures), TreasuryDirect (US T-bills), RBI Retail Direct (India G-Secs).

## Tools

- QuantLib, OpenBB Fixed Income, Python yield-curve / duration calculators, FRED API.

## Rules and tax

- US Treasury interest is exempt from state/local income tax.
- CBOT Treasury futures get Section 1256 (60/40). India G-Sec interest taxed at slab rate.

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
