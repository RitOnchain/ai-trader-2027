[Library](../README.md) / [Data feeds](README.md) / Futures

# Futures

Prices and contract details for futures, which are agreements to trade later at a set price. 4 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region |
|---|---|---|---|
| DA-014 | Futures: curve | `obb.derivatives.futures.curve()` | US and global |
| DA-015 | Futures: historical | `obb.derivatives.futures.historical()` | US and global |
| DA-016 | Futures: info | `obb.derivatives.futures.info()` | US and global |
| DA-017 | Futures: instruments | `obb.derivatives.futures.instruments()` | US and global |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
