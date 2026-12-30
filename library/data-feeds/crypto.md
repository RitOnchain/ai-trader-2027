[Library](../README.md) / [Data feeds](README.md) / Crypto

# Crypto

Prices and reference data for crypto coins. 5 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-008 | Search | `obb.crypto.search()` | US and global |  |
| DA-009 | Price: historical | `obb.crypto.price.historical()` | US and global |  |
| DA-230 | Bitcoin cme | `ak.crypto_bitcoin_cme()` | Global |  |
| DA-231 | Bitcoin hold report | `ak.crypto_bitcoin_hold_report()` | Global |  |
| DA-232 | Realtime | `ak.crypto_realtime_js()` | Global | Jin10 |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
