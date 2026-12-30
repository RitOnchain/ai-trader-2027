[Library](../README.md) / [Data feeds](README.md) / Economy

# Economy, page 3

Inflation, jobs, growth, trade and other economic numbers. 203 in total, DA-478 to DA-480 on this page.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

[← Previous page](economy-2.md) · Page 3 of 3

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-478 | US retail sales monthly change | `ak.macro_usa_retail_sales_mom_em()` | US | Eastmoney |
| DA-479 | US trade balance | `ak.macro_usa_trade_balance_em()` | US | Eastmoney |
| DA-480 | US unemployment rate | `ak.macro_usa_unemployment_rate_em()` | US | Eastmoney |

[← Previous page](economy-2.md) · Page 3 of 3

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
