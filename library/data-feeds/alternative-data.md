[Library](../README.md) / [Data feeds](README.md) / Alternative data

# Alternative data

Unusual data such as rich lists, game rankings and TV news. 8 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region |
|---|---|---|---|
| DA-177 | Alternative billionaires price history bloomberg | `ak.alternative_billionaires_hist_bloomberg()` | China |
| DA-178 | Alternative game hot ranking taptap | `ak.alternative_game_hot_rank_taptap()` | China |
| DA-179 | Alternative news cctv | `ak.alternative_news_cctv()` | China |
| DA-180 | Alternative ranking forbes | `ak.alternative_rank_forbes()` | China |
| DA-181 | Alternative ranking fortune | `ak.alternative_rank_fortune()` | China |
| DA-182 | Alternative ranking hurun | `ak.alternative_rank_hurun()` | China |
| DA-183 | Alternative sunrise daily tad | `ak.alternative_sunrise_daily_tad()` | China |
| DA-184 | Alternative sunrise monthly tad | `ak.alternative_sunrise_monthly_tad()` | China |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
