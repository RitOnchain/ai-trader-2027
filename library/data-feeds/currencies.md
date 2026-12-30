[Library](../README.md) / [Data feeds](README.md) / Currencies

# Currencies

Exchange rates and currency reference data. 13 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-010 | Reference rates | `obb.currency.reference_rates()` | US and global |  |
| DA-011 | Search | `obb.currency.search()` | US and global |  |
| DA-012 | Snapshots | `obb.currency.snapshots()` | US and global |  |
| DA-013 | Price: historical | `obb.currency.price.historical()` | US and global |  |
| DA-237 | Boc rate | `ak.fx_boc_rate_sina()` | Global | Sina |
| DA-238 | C swap cm | `ak.fx_c_swap_cm()` | Global |  |
| DA-239 | Central parity | `ak.fx_central_parity_safe()` | Global | SAFE |
| DA-240 | Price history | `ak.fx_hist_em()` | Global | Eastmoney |
| DA-241 | Quote | `ak.fx_quote_baidu()` | Global | Baidu |
| DA-242 | Realtime | `ak.fx_realtime_em()` | Global | Eastmoney |
| DA-243 | Sentiment | `ak.fx_sentiment_js()` | Global | Jin10 |
| DA-244 | Live prices quote | `ak.fx_spot_quote()` | Global |  |
| DA-245 | Swap quote | `ak.fx_swap_quote()` | Global |  |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
