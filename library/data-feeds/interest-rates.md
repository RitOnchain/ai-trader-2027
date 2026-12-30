[Library](../README.md) / [Data feeds](README.md) / Interest rates

# Interest rates

Interbank, repo and prime lending rates. 7 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-313 | Interest rate hibor | `ak.interest_rate_hibor_js()` | China | Jin10 |
| DA-314 | Interest rate interbank | `ak.interest_rate_interbank_em()` | China | Eastmoney |
| DA-315 | Interest rate loan prime rate | `ak.interest_rate_lpr_em()` | China | Eastmoney |
| DA-316 | Interest rate repo price history cm | `ak.interest_rate_repo_hist_cm()` | China |  |
| DA-317 | Interest rate repo query cm | `ak.interest_rate_repo_query_cm()` | China |  |
| DA-318 | Interest rate Shibor | `ak.interest_rate_shibor_js()` | China | Jin10 |
| DA-319 | Interest rate swap cm | `ak.interest_rate_swap_cm()` | China |  |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
