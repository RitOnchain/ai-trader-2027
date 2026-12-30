[Library](../README.md) / [Data feeds](README.md) / Indices

# Indices

Index levels, members and history. 74 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-168 | Available | `obb.index.available()` | US and global |  |
| DA-169 | Constituents | `obb.index.constituents()` | US and global |  |
| DA-170 | Search | `obb.index.search()` | US and global |  |
| DA-171 | Sectors | `obb.index.sectors()` | US and global |  |
| DA-172 | Snapshots | `obb.index.snapshots()` | US and global |  |
| DA-173 | Sp500 multiples | `obb.index.sp500_multiples()` | US and global |  |
| DA-174 | Price: historical | `obb.index.price.historical()` | US and global |  |
| DA-246 | All (CNI) | `ak.index_all_cni()` | China | CNI |
| DA-247 | All (CSI) | `ak.index_all_csindex()` | China | CSI |
| DA-248 | Analysis daily | `ak.index_analysis_daily_sw()` | China | Shenwan |
| DA-249 | Analysis monthly | `ak.index_analysis_monthly_sw()` | China | Shenwan |
| DA-250 | Analysis week month | `ak.index_analysis_week_month_sw()` | China | Shenwan |
| DA-251 | Analysis weekly | `ak.index_analysis_weekly_sw()` | China | Shenwan |
| DA-252 | Commodity price | `ak.index_commodity_price_sina()` | China | Sina |
| DA-253 | Component | `ak.index_component_sw()` | China | Shenwan |
| DA-254 | Detail | `ak.index_detail_cni()` | China | CNI |
| DA-255 | Detail price history | `ak.index_detail_hist_cni()` | China | CNI |
| DA-256 | First details | `ak.index_first_info_sw()` | China | Shenwan |
| DA-257 | Global price history (Eastmoney) | `ak.index_global_hist_em()` | Global | Eastmoney |
| DA-258 | Global price history (Sina) | `ak.index_global_hist_sina()` | Global | Sina |
| DA-259 | Global name table | `ak.index_global_name_table()` | Global |  |
| DA-260 | Global live prices | `ak.index_global_spot_em()` | Global | Eastmoney |
| DA-261 | Price history (CNI) | `ak.index_hist_cni()` | China | CNI |
| DA-262 | Price history (CSI) | `ak.index_hist_csindex()` | China | CSI |
| DA-263 | Price history fund | `ak.index_hist_fund_sw()` | China | Shenwan |
| DA-264 | Price history (Shenwan) | `ak.index_hist_sw()` | China | Shenwan |
| DA-265 | Hong Kong daily (Eastmoney) | `ak.index_hk_daily_em()` | Hong Kong | Eastmoney |
| DA-266 | Hong Kong daily (Sina) | `ak.index_hk_daily_sina()` | Hong Kong | Sina |
| DA-267 | Hong Kong live prices (Eastmoney) | `ak.index_hk_spot_em()` | Hong Kong | Eastmoney |
| DA-268 | Hong Kong live prices (Sina) | `ak.index_hk_spot_sina()` | Hong Kong | Sina |
| DA-269 | Inner quota sugar msweet | `ak.index_inner_quota_sugar_msweet()` | China |  |
| DA-270 | Kq fashion | `ak.index_kq_fashion()` | China |  |
| DA-271 | Minute bars | `ak.index_min_sw()` | China | Shenwan |
| DA-272 | Option 1000index volatility index | `ak.index_option_1000index_qvix()` | China |  |
| DA-273 | Option 100etf minute bars volatility index | `ak.index_option_100etf_min_qvix()` | China |  |
| DA-274 | Option 100etf volatility index | `ak.index_option_100etf_qvix()` | China |  |
| DA-275 | Option 300etf minute bars volatility index | `ak.index_option_300etf_min_qvix()` | China |  |
| DA-276 | Option 300etf volatility index | `ak.index_option_300etf_qvix()` | China |  |
| DA-277 | Option 300index volatility index | `ak.index_option_300index_qvix()` | China |  |
| DA-278 | Option 500etf minute bars volatility index | `ak.index_option_500etf_min_qvix()` | China |  |
| DA-279 | Option 500etf volatility index | `ak.index_option_500etf_qvix()` | China |  |
| DA-280 | Option 50etf minute bars volatility index | `ak.index_option_50etf_min_qvix()` | China |  |
| DA-281 | Option 50etf volatility index | `ak.index_option_50etf_qvix()` | China |  |
| DA-282 | Option 50index volatility index | `ak.index_option_50index_qvix()` | China |  |
| DA-283 | Option cyb minute bars volatility index | `ak.index_option_cyb_min_qvix()` | China |  |
| DA-284 | Option cyb volatility index | `ak.index_option_cyb_qvix()` | China |  |
| DA-285 | Option STAR Market minute bars volatility index | `ak.index_option_kcb_min_qvix()` | China |  |
| DA-286 | Option STAR Market volatility index | `ak.index_option_kcb_qvix()` | China |  |
| DA-287 | Outer quota sugar msweet | `ak.index_outer_quota_sugar_msweet()` | China |  |
| DA-288 | Price cflp | `ak.index_price_cflp()` | China |  |
| DA-289 | Second details | `ak.index_second_info_sw()` | China | Shenwan |
| DA-290 | Live prices fund | `ak.index_spot_fund_sw()` | China | Shenwan |
| DA-291 | Live prices | `ak.index_spot_sw()` | China | Shenwan |
| DA-292 | Stock members | `ak.index_stock_cons()` | China |  |
| DA-293 | Stock members (CSI) | `ak.index_stock_cons_csindex()` | Global | CSI |
| DA-294 | Stock members (Sina) | `ak.index_stock_cons_sina()` | Global | Sina |
| DA-295 | Stock members weight | `ak.index_stock_cons_weight_csindex()` | Global | CSI |
| DA-296 | Stock details | `ak.index_stock_info()` | China |  |
| DA-297 | Sugar msweet | `ak.index_sugar_msweet()` | China |  |
| DA-298 | Third members | `ak.index_third_cons_sw()` | Global | Shenwan |
| DA-299 | Third details | `ak.index_third_info_sw()` | China | Shenwan |
| DA-300 | US daily | `ak.index_us_daily_sina()` | US | Sina |
| DA-301 | US sox | `ak.index_us_sox_em()` | US | Eastmoney |
| DA-302 | US sp500 minute bars | `ak.index_us_sp500_min()` | US |  |
| DA-303 | Value | `ak.index_value_csindex()` | China | CSI |
| DA-304 | Volume cflp | `ak.index_volume_cflp()` | China |  |
| DA-305 | Wci drewry | `ak.index_wci_drewry()` | China |  |
| DA-306 | China daily (Eastmoney) | `ak.index_zh_daily_em()` | China | Eastmoney |
| DA-307 | China daily (Sina) | `ak.index_zh_daily_sina()` | China | Sina |
| DA-308 | China daily (Tencent) | `ak.index_zh_daily_tx()` | China | Tencent |
| DA-309 | China price history | `ak.index_zh_hist_em()` | China | Eastmoney |
| DA-310 | China price history minute bars | `ak.index_zh_hist_min_em()` | China | Eastmoney |
| DA-311 | China live prices (Eastmoney) | `ak.index_zh_spot_em()` | China | Eastmoney |
| DA-312 | China live prices (Sina) | `ak.index_zh_spot_sina()` | China | Sina |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
