[Library](../README.md) / [Data feeds](README.md) / Research

# Research

Research datasets such as policy uncertainty and factor returns. 8 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-527 | Research epu index | `ak.research_epu_index()` | China |  |
| DA-528 | Research ff crr | `ak.research_ff_crr()` | China |  |
| DA-529 | Research FRED monthly | `ak.research_fred_md()` | China |  |
| DA-530 | Research FRED quarterly | `ak.research_fred_qd()` | China |  |
| DA-531 | Research rv input futures | `ak.research_rv_input_futures_sina()` | China | Sina |
| DA-532 | Research rv input stock | `ak.research_rv_input_stock_em()` | China | Eastmoney |
| DA-533 | Research rv rlab | `ak.research_rv_rlab()` | China |  |
| DA-534 | Research yz rv | `ak.research_yz_rv()` | China |  |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
