[Library](../README.md) / [Data feeds](README.md) / Options

# Options

Option chains, prices and activity. 50 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-018 | Options: chains | `obb.derivatives.options.chains()` | US and global |  |
| DA-019 | Options: snapshots | `obb.derivatives.options.snapshots()` | US and global |  |
| DA-020 | Options: surface | `obb.derivatives.options.surface()` | US and global |  |
| DA-021 | Options: unusual | `obb.derivatives.options.unusual()` | US and global |  |
| DA-481 | Cffex hs300 daily | `ak.option_cffex_hs300_daily_sina()` | China | Sina |
| DA-482 | Cffex hs300 list | `ak.option_cffex_hs300_list_sina()` | China | Sina |
| DA-483 | Cffex hs300 realtime | `ak.option_cffex_hs300_realtime_sina()` | China | Sina |
| DA-484 | Cffex sz50 daily | `ak.option_cffex_sz50_daily_sina()` | China | Sina |
| DA-485 | Cffex sz50 list | `ak.option_cffex_sz50_list_sina()` | China | Sina |
| DA-486 | Cffex sz50 realtime | `ak.option_cffex_sz50_realtime_sina()` | China | Sina |
| DA-487 | Cffex zz1000 daily | `ak.option_cffex_zz1000_daily_sina()` | China | Sina |
| DA-488 | Cffex zz1000 list | `ak.option_cffex_zz1000_list_sina()` | China | Sina |
| DA-489 | Cffex zz1000 realtime | `ak.option_cffex_zz1000_realtime_sina()` | China | Sina |
| DA-490 | Commodity contract | `ak.option_commodity_contract_sina()` | China | Sina |
| DA-491 | Commodity contract table | `ak.option_commodity_contract_table_sina()` | China | Sina |
| DA-492 | Commodity price history | `ak.option_commodity_hist_sina()` | China | Sina |
| DA-493 | Contract details ctp | `ak.option_contract_info_ctp()` | China |  |
| DA-494 | Current day (Shanghai Exchange) | `ak.option_current_day_sse()` | China | Shanghai Exchange |
| DA-495 | Current day (Shenzhen Exchange) | `ak.option_current_day_szse()` | China | Shenzhen Exchange |
| DA-496 | Daily stats (Shanghai Exchange) | `ak.option_daily_stats_sse()` | China | Shanghai Exchange |
| DA-497 | Daily stats (Shenzhen Exchange) | `ak.option_daily_stats_szse()` | China | Shenzhen Exchange |
| DA-498 | Fee 9qihuo | `ak.option_fee_9qihuo()` | China |  |
| DA-499 | Fee symbol 9qihuo | `ak.option_fee_symbol_9qihuo()` | China |  |
| DA-500 | Finance board | `ak.option_finance_board()` | China |  |
| DA-501 | Finance minute bars | `ak.option_finance_min_sina()` | China | Sina |
| DA-502 | Finance underlying | `ak.option_finance_underlying_sse()` | China | Shanghai Exchange |
| DA-503 | Price history (CZCE) | `ak.option_hist_czce()` | China | CZCE |
| DA-504 | Price history (DCE) | `ak.option_hist_dce()` | China | DCE |
| DA-505 | Price history (GFEX) | `ak.option_hist_gfex()` | China | GFEX |
| DA-506 | Price history (SHFE) | `ak.option_hist_shfe()` | China | SHFE |
| DA-507 | Price history yearly | `ak.option_hist_yearly_czce()` | China | CZCE |
| DA-508 | Top-trader list | `ak.option_lhb_em()` | China | Eastmoney |
| DA-509 | Margin | `ak.option_margin()` | China |  |
| DA-510 | Margin symbol | `ak.option_margin_symbol()` | China |  |
| DA-511 | Minute bars | `ak.option_min_em()` | China | Eastmoney |
| DA-512 | Premium analysis | `ak.option_premium_analysis_em()` | China | Eastmoney |
| DA-513 | Realtime | `ak.option_realtime_em()` | China | Eastmoney |
| DA-514 | Risk analysis | `ak.option_risk_analysis_em()` | China | Eastmoney |
| DA-515 | Risk indicator | `ak.option_risk_indicator_sse()` | China | Shanghai Exchange |
| DA-516 | Sse codes | `ak.option_sse_codes_sina()` | China | Sina |
| DA-517 | Sse daily | `ak.option_sse_daily_sina()` | China | Sina |
| DA-518 | Sse expire day | `ak.option_sse_expire_day_sina()` | China | Sina |
| DA-519 | Sse greeks | `ak.option_sse_greeks_sina()` | China | Sina |
| DA-520 | Sse list | `ak.option_sse_list_sina()` | China | Sina |
| DA-521 | Sse minute bars | `ak.option_sse_min_sina()` | China | Sina |
| DA-522 | Sse realtime | `ak.option_sse_realtime_sina()` | China | Sina |
| DA-523 | Sse underlying realtime | `ak.option_sse_underlying_realtime_sina()` | China | Sina |
| DA-524 | Value analysis | `ak.option_value_analysis_em()` | China | Eastmoney |
| DA-525 | Vol (GFEX) | `ak.option_vol_gfex()` | China | GFEX |
| DA-526 | Vol (SHFE) | `ak.option_vol_shfe()` | China | SHFE |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
