[Library](../README.md) / [Data feeds](README.md) / Funds

# Funds

Prices and holdings for funds and ETFs (funds that trade like a share). 9 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region |
|---|---|---|---|
| DA-134 | Countries | `obb.etf.countries()` | US and global |
| DA-135 | Equity exposure | `obb.etf.equity_exposure()` | US and global |
| DA-136 | Historical | `obb.etf.historical()` | US and global |
| DA-137 | Holdings | `obb.etf.holdings()` | US and global |
| DA-138 | Info | `obb.etf.info()` | US and global |
| DA-139 | Nport disclosure | `obb.etf.nport_disclosure()` | US and global |
| DA-140 | Price performance | `obb.etf.price_performance()` | US and global |
| DA-141 | Search | `obb.etf.search()` | US and global |
| DA-142 | Sectors | `obb.etf.sectors()` | US and global |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
