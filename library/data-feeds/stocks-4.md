[Library](../README.md) / [Data feeds](README.md) / Stocks

# Stocks, page 4

Share prices, company accounts, filings, dividends and money flow. 381 in total, DA-781 to DA-861 on this page.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

[← Previous page](stocks-3.md) · Page 4 of 4

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-781 | Rights issue | `ak.stock_pg_em()` | China | Eastmoney |
| DA-782 | Profile (CNINFO) | `ak.stock_profile_cninfo()` | China | CNINFO |
| DA-783 | Profit forecast (Eastmoney) | `ak.stock_profit_forecast_em()` | China | Eastmoney |
| DA-784 | Profit forecast (Tonghuashun) | `ak.stock_profit_forecast_ths()` | China | Tonghuashun |
| DA-785 | Profit sheet by quarterly | `ak.stock_profit_sheet_by_quarterly_em()` | China | Eastmoney |
| DA-786 | Profit sheet by report delisted | `ak.stock_profit_sheet_by_report_delisted_em()` | China | Eastmoney |
| DA-787 | Profit sheet by report | `ak.stock_profit_sheet_by_report_em()` | China | Eastmoney |
| DA-788 | Profit sheet by yearly | `ak.stock_profit_sheet_by_yearly_em()` | China | Eastmoney |
| DA-789 | Profit sheet | `ak.stock_profit_sheet_ths()` | China | Tonghuashun |
| DA-790 | Share offerings | `ak.stock_qbzf_em()` | China | Eastmoney |
| DA-791 | Qsjy | `ak.stock_qsjy_em()` | China | Eastmoney |
| DA-792 | Ranking new lows | `ak.stock_rank_cxd_ths()` | China | Tonghuashun |
| DA-793 | Ranking rising volume | `ak.stock_rank_cxfl_ths()` | China | Tonghuashun |
| DA-794 | Ranking new highs | `ak.stock_rank_cxg_ths()` | China | Tonghuashun |
| DA-795 | Ranking shrinking volume | `ak.stock_rank_cxsl_ths()` | China | Tonghuashun |
| DA-796 | Ranking price and volume down | `ak.stock_rank_ljqd_ths()` | China | Tonghuashun |
| DA-797 | Ranking price and volume up | `ak.stock_rank_ljqs_ths()` | China | Tonghuashun |
| DA-798 | Ranking rising streaks | `ak.stock_rank_lxsz_ths()` | China | Tonghuashun |
| DA-799 | Ranking falling streaks | `ak.stock_rank_lxxd_ths()` | China | Tonghuashun |
| DA-800 | Ranking breaks above average | `ak.stock_rank_xstp_ths()` | China | Tonghuashun |
| DA-801 | Ranking breaks below average | `ak.stock_rank_xxtp_ths()` | China | Tonghuashun |
| DA-802 | Ranking insurer buying | `ak.stock_rank_xzjp_ths()` | China | Tonghuashun |
| DA-803 | Rating forecast | `ak.stock_rating_forecast_cninfo()` | China | CNINFO |
| DA-804 | Register all | `ak.stock_register_all_em()` | China | Eastmoney |
| DA-805 | Register (Beijing) | `ak.stock_register_bj()` | China | Beijing |
| DA-806 | Register cyb | `ak.stock_register_cyb()` | China |  |
| DA-807 | Register db | `ak.stock_register_db()` | China |  |
| DA-808 | Register STAR Market | `ak.stock_register_kcb()` | China |  |
| DA-809 | Register Shanghai | `ak.stock_register_sh()` | China |  |
| DA-810 | Register (Shenzhen) | `ak.stock_register_sz()` | China | Shenzhen |
| DA-811 | Report disclosure | `ak.stock_report_disclosure()` | China |  |
| DA-812 | Report fund hold | `ak.stock_report_fund_hold()` | China |  |
| DA-813 | Report fund hold detail | `ak.stock_report_fund_hold_detail()` | China |  |
| DA-814 | Buybacks | `ak.stock_repurchase_em()` | China | Eastmoney |
| DA-815 | Research report | `ak.stock_research_report_em()` | China | Eastmoney |
| DA-816 | Restricted release detail | `ak.stock_restricted_release_detail_em()` | China | Eastmoney |
| DA-817 | Restricted release queue (Eastmoney) | `ak.stock_restricted_release_queue_em()` | China | Eastmoney |
| DA-818 | Restricted release queue (Sina) | `ak.stock_restricted_release_queue_sina()` | China | Sina |
| DA-819 | Restricted release stockholder | `ak.stock_restricted_release_stockholder_em()` | China | Eastmoney |
| DA-820 | Restricted release summary | `ak.stock_restricted_release_summary_em()` | China | Eastmoney |
| DA-821 | Sector detail | `ak.stock_sector_detail()` | China |  |
| DA-822 | Sector live prices | `ak.stock_sector_spot()` | China |  |
| DA-823 | Sgt reference exchange rate (Shanghai Exchange) | `ak.stock_sgt_reference_exchange_rate_sse()` | China | Shanghai Exchange |
| DA-824 | Sgt reference exchange rate (Shenzhen Exchange) | `ak.stock_sgt_reference_exchange_rate_szse()` | China | Shenzhen Exchange |
| DA-825 | Sgt settlement exchange rate (Shanghai Exchange) | `ak.stock_sgt_settlement_exchange_rate_sse()` | China | Shanghai Exchange |
| DA-826 | Sgt settlement exchange rate (Shenzhen Exchange) | `ak.stock_sgt_settlement_exchange_rate_szse()` | China | Shenzhen Exchange |
| DA-827 | Share change all | `ak.stock_share_change_all_cninfo()` | China | CNINFO |
| DA-828 | Share change | `ak.stock_share_change_cninfo()` | China | CNINFO |
| DA-829 | Share hold change (Beijing Exchange) | `ak.stock_share_hold_change_bse()` | China | Beijing Exchange |
| DA-830 | Share hold change (Shanghai Exchange) | `ak.stock_share_hold_change_sse()` | China | Shanghai Exchange |
| DA-831 | Share hold change (Shenzhen Exchange) | `ak.stock_share_hold_change_szse()` | China | Shenzhen Exchange |
| DA-832 | Shareholder change | `ak.stock_shareholder_change_ths()` | China | Tonghuashun |
| DA-833 | Sns sseinfo | `ak.stock_sns_sseinfo()` | China |  |
| DA-834 | Sy | `ak.stock_sy_em()` | China | Eastmoney |
| DA-835 | Sy hy | `ak.stock_sy_hy_em()` | China | Eastmoney |
| DA-836 | Sy jz | `ak.stock_sy_jz_em()` | China | Eastmoney |
| DA-837 | Sy profile | `ak.stock_sy_profile_em()` | China | Eastmoney |
| DA-838 | Sy yq | `ak.stock_sy_yq_em()` | China | Eastmoney |
| DA-839 | Target price | `ak.stock_target_price_js()` | China | Jin10 |
| DA-840 | Trading halts | `ak.stock_tfp_em()` | China | Eastmoney |
| DA-841 | US valuation | `ak.stock_us_valuation_baidu()` | US | Baidu |
| DA-842 | Value | `ak.stock_value_em()` | China | Eastmoney |
| DA-843 | Xgsglb | `ak.stock_xgsglb_em()` | China | Eastmoney |
| DA-844 | Cash flow statement | `ak.stock_xjll_em()` | China | Eastmoney |
| DA-845 | Earnings report | `ak.stock_yjbb_em()` | China | Eastmoney |
| DA-846 | Earnings preview | `ak.stock_yjkb_em()` | China | Eastmoney |
| DA-847 | Earnings forecast | `ak.stock_yjyg_em()` | China | Eastmoney |
| DA-848 | Yysj | `ak.stock_yysj_em()` | China | Eastmoney |
| DA-849 | Yzxdr | `ak.stock_yzxdr_em()` | China | Eastmoney |
| DA-850 | Balance sheet Beijing | `ak.stock_zcfz_bj_em()` | China | Eastmoney |
| DA-851 | Balance sheet (Eastmoney) | `ak.stock_zcfz_em()` | China | Eastmoney |
| DA-852 | Zdhtmx | `ak.stock_zdhtmx_em()` | China | Eastmoney |
| DA-853 | China A-share disclosure relation | `ak.stock_zh_a_disclosure_relation_cninfo()` | China | CNINFO |
| DA-854 | China A-share disclosure report | `ak.stock_zh_a_disclosure_report_cninfo()` | China | CNINFO |
| DA-855 | China A-share capital structure | `ak.stock_zh_a_gbjg_em()` | China | Eastmoney |
| DA-856 | China A-share gdhs | `ak.stock_zh_a_gdhs()` | China |  |
| DA-857 | China A-share gdhs detail | `ak.stock_zh_a_gdhs_detail_em()` | China | Eastmoney |
| DA-858 | China valuation | `ak.stock_zh_valuation_baidu()` | China | Baidu |
| DA-859 | China vote | `ak.stock_zh_vote_baidu()` | China | Baidu |
| DA-860 | Business mix | `ak.stock_zygc_em()` | China | Eastmoney |
| DA-861 | Zyjs | `ak.stock_zyjs_ths()` | China | Tonghuashun |

[← Previous page](stocks-3.md) · Page 4 of 4

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
