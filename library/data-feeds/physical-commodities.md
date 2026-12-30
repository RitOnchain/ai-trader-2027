[Library](../README.md) / [Data feeds](README.md) / Physical commodities

# Physical commodities

Prices and reports for oil, metals, grain and livestock. 23 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-001 | Petroleum status report | `obb.commodity.petroleum_status_report()` | US and global |  |
| DA-002 | Psd data | `obb.commodity.psd_data()` | US and global |  |
| DA-003 | Psd report | `obb.commodity.psd_report()` | US and global |  |
| DA-004 | Short term energy outlook | `obb.commodity.short_term_energy_outlook()` | US and global |  |
| DA-005 | Weather bulletins | `obb.commodity.weather_bulletins()` | US and global |  |
| DA-006 | Weather bulletins download | `obb.commodity.weather_bulletins_download()` | US and global |  |
| DA-007 | Price: spot | `obb.commodity.price.spot()` | US and global |  |
| DA-535 | Corn price soozhu | `ak.spot_corn_price_soozhu()` | China |  |
| DA-536 | Golden benchmark | `ak.spot_golden_benchmark_sge()` | China | Shanghai Gold Exchange |
| DA-537 | Price history | `ak.spot_hist_sge()` | China | Shanghai Gold Exchange |
| DA-538 | Hog crossbred soozhu | `ak.spot_hog_crossbred_soozhu()` | China |  |
| DA-539 | Hog lean price soozhu | `ak.spot_hog_lean_price_soozhu()` | China |  |
| DA-540 | Hog soozhu | `ak.spot_hog_soozhu()` | China |  |
| DA-541 | Hog three way soozhu | `ak.spot_hog_three_way_soozhu()` | China |  |
| DA-542 | Hog year trend soozhu | `ak.spot_hog_year_trend_soozhu()` | China |  |
| DA-543 | Mixed feed soozhu | `ak.spot_mixed_feed_soozhu()` | China |  |
| DA-544 | Price | `ak.spot_price_qh()` | China | QH |
| DA-545 | Price table | `ak.spot_price_table_qh()` | China | QH |
| DA-546 | Realtime | `ak.spot_realtime_sge()` | China | Shanghai Gold Exchange |
| DA-547 | Shanghai Gold Exchange report | `ak.spot_sge_report_js()` | China | Jin10 |
| DA-548 | Silver benchmark | `ak.spot_silver_benchmark_sge()` | China | Shanghai Gold Exchange |
| DA-549 | Soybean price soozhu | `ak.spot_soybean_price_soozhu()` | China |  |
| DA-550 | Symbol table | `ak.spot_symbol_table_sge()` | China | Shanghai Gold Exchange |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
