[Library](../README.md) / [Data feeds](README.md) / Energy

# Energy

Carbon and oil price data. 4 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-233 | Carbon (Beijing) | `ak.energy_carbon_bj()` | China | Beijing |
| DA-234 | Carbon (Hubei) | `ak.energy_carbon_hb()` | China | Hubei |
| DA-235 | Oil detail | `ak.energy_oil_detail()` | China |  |
| DA-236 | Oil price history | `ak.energy_oil_hist()` | China |  |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
