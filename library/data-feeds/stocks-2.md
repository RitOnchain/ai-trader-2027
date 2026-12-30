[Library](../README.md) / [Data feeds](README.md) / Stocks

# Stocks, page 2

Share prices, company accounts, filings, dividends and money flow. 381 in total, DA-581 to DA-680 on this page.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

[← Previous page](stocks.md) · Page 2 of 4 · [Next page →](stocks-3.md)

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-581 | Board industry name (Eastmoney) | `ak.stock_board_industry_name_em()` | China | Eastmoney |
| DA-582 | Board industry name (Tonghuashun) | `ak.stock_board_industry_name_ths()` | China | Tonghuashun |
| DA-583 | Board industry live prices | `ak.stock_board_industry_spot_em()` | China | Eastmoney |
| DA-584 | Board industry summary | `ak.stock_board_industry_summary_ths()` | China | Tonghuashun |
| DA-585 | Buffett index | `ak.stock_buffett_index_lg()` | China | Legulegu |
| DA-586 | Calendar dividend | `ak.stock_calendar_dividend_baidu()` | China | Baidu |
| DA-587 | Calendar report | `ak.stock_calendar_report_baidu()` | China | Baidu |
| DA-588 | Calendar suspend | `ak.stock_calendar_suspend_baidu()` | China | Baidu |
| DA-589 | Cash flow sheet by quarterly | `ak.stock_cash_flow_sheet_by_quarterly_em()` | China | Eastmoney |
| DA-590 | Cash flow sheet by report delisted | `ak.stock_cash_flow_sheet_by_report_delisted_em()` | China | Eastmoney |
| DA-591 | Cash flow sheet by report | `ak.stock_cash_flow_sheet_by_report_em()` | China | Eastmoney |
| DA-592 | Cash flow sheet by yearly | `ak.stock_cash_flow_sheet_by_yearly_em()` | China | Eastmoney |
| DA-593 | Cash flow sheet | `ak.stock_cash_flow_sheet_ths()` | China | Tonghuashun |
| DA-594 | Cg equity mortgage | `ak.stock_cg_equity_mortgage_cninfo()` | China | CNINFO |
| DA-595 | Cg guarantee | `ak.stock_cg_guarantee_cninfo()` | China | CNINFO |
| DA-596 | Cg lawsuit | `ak.stock_cg_lawsuit_cninfo()` | China | CNINFO |
| DA-597 | Circulate stock holder | `ak.stock_circulate_stock_holder()` | China |  |
| DA-598 | Classify | `ak.stock_classify_sina()` | China | Sina |
| DA-599 | Stock score detail scrd desire | `ak.stock_comment_detail_scrd_desire_em()` | China | Eastmoney |
| DA-600 | Stock score detail scrd focus | `ak.stock_comment_detail_scrd_focus_em()` | China | Eastmoney |
| DA-601 | Stock score detail zhpj lspf | `ak.stock_comment_detail_zhpj_lspf_em()` | China | Eastmoney |
| DA-602 | Stock score detail zlkp jgcyd | `ak.stock_comment_detail_zlkp_jgcyd_em()` | China | Eastmoney |
| DA-603 | Stock score | `ak.stock_comment_em()` | China | Eastmoney |
| DA-604 | Cyq | `ak.stock_cyq_em()` | China | Eastmoney |
| DA-605 | Dividend | `ak.stock_dividend_cninfo()` | China | CNINFO |
| DA-606 | Dxsyl | `ak.stock_dxsyl_em()` | China | Eastmoney |
| DA-607 | Block trades detail | `ak.stock_dzjy_detail_em()` | China | Eastmoney |
| DA-608 | Block trades hygtj | `ak.stock_dzjy_hygtj()` | China |  |
| DA-609 | Block trades hyyybtj | `ak.stock_dzjy_hyyybtj()` | China |  |
| DA-610 | Block trades mrmx | `ak.stock_dzjy_mrmx()` | China |  |
| DA-611 | Block trades mrtj | `ak.stock_dzjy_mrtj()` | China |  |
| DA-612 | Block trades sctj | `ak.stock_dzjy_sctj()` | China |  |
| DA-613 | Block trades yybph | `ak.stock_dzjy_yybph()` | China |  |
| DA-614 | Ebs | `ak.stock_ebs_lg()` | China | Legulegu |
| DA-615 | ESG hz | `ak.stock_esg_hz_sina()` | China | Sina |
| DA-616 | ESG msci | `ak.stock_esg_msci_sina()` | China | Sina |
| DA-617 | ESG rft | `ak.stock_esg_rft_sina()` | China | Sina |
| DA-618 | ESG zd | `ak.stock_esg_zd_sina()` | China | Sina |
| DA-619 | Dividends detail (Eastmoney) | `ak.stock_fhps_detail_em()` | China | Eastmoney |
| DA-620 | Dividends detail (Tonghuashun) | `ak.stock_fhps_detail_ths()` | China | Tonghuashun |
| DA-621 | Dividends | `ak.stock_fhps_em()` | China | Eastmoney |
| DA-622 | Financial abstract | `ak.stock_financial_abstract()` | China |  |
| DA-623 | Financial analysis indicator | `ak.stock_financial_analysis_indicator()` | China |  |
| DA-624 | Financial analysis indicator (Eastmoney) | `ak.stock_financial_analysis_indicator_em()` | China | Eastmoney |
| DA-625 | Financial Hong Kong analysis indicator | `ak.stock_financial_hk_analysis_indicator_em()` | Hong Kong | Eastmoney |
| DA-626 | Financial Hong Kong report | `ak.stock_financial_hk_report_em()` | Hong Kong | Eastmoney |
| DA-627 | Financial key indicator | `ak.stock_financial_key_indicator_ths()` | China | Tonghuashun |
| DA-628 | Financial report | `ak.stock_financial_report_sina()` | China | Sina |
| DA-629 | Financial US analysis indicator | `ak.stock_financial_us_analysis_indicator_em()` | US | Eastmoney |
| DA-630 | Financial US report | `ak.stock_financial_us_report_em()` | US | Eastmoney |
| DA-631 | Fund flow big deal | `ak.stock_fund_flow_big_deal_ths()` | China | Tonghuashun |
| DA-632 | Fund flow concept price history | `ak.stock_fund_flow_concept_hist_em()` | China | Eastmoney |
| DA-633 | Fund flow concept | `ak.stock_fund_flow_concept_ths()` | China | Tonghuashun |
| DA-634 | Fund flow individual price history | `ak.stock_fund_flow_individual_hist_em()` | China | Eastmoney |
| DA-635 | Fund flow individual ranking | `ak.stock_fund_flow_individual_rank_em()` | China | Eastmoney |
| DA-636 | Fund flow individual | `ak.stock_fund_flow_individual_ths()` | China | Tonghuashun |
| DA-637 | Fund flow industry | `ak.stock_fund_flow_industry_ths()` | China | Tonghuashun |
| DA-638 | Fund flow main | `ak.stock_fund_flow_main_em()` | China | Eastmoney |
| DA-639 | Fund flow market | `ak.stock_fund_flow_market_em()` | China | Eastmoney |
| DA-640 | Fund flow sector price history | `ak.stock_fund_flow_sector_hist_em()` | China | Eastmoney |
| DA-641 | Fund flow sector ranking | `ak.stock_fund_flow_sector_rank_em()` | China | Eastmoney |
| DA-642 | Fund flow sector summary | `ak.stock_fund_flow_sector_summary_em()` | China | Eastmoney |
| DA-643 | Fund stock holder | `ak.stock_fund_stock_holder()` | China |  |
| DA-644 | Gddh | `ak.stock_gddh_em()` | China | Eastmoney |
| DA-645 | Shareholders free holding analyse | `ak.stock_gdfx_free_holding_analyse_em()` | Global | Eastmoney |
| DA-646 | Shareholders free holding change | `ak.stock_gdfx_free_holding_change_em()` | Global | Eastmoney |
| DA-647 | Shareholders free holding detail | `ak.stock_gdfx_free_holding_detail_em()` | Global | Eastmoney |
| DA-648 | Shareholders free holding statistics | `ak.stock_gdfx_free_holding_statistics_em()` | Global | Eastmoney |
| DA-649 | Shareholders free holding teamwork | `ak.stock_gdfx_free_holding_teamwork_em()` | Global | Eastmoney |
| DA-650 | Shareholders free top 10 | `ak.stock_gdfx_free_top_10_em()` | Global | Eastmoney |
| DA-651 | Shareholders holding analyse | `ak.stock_gdfx_holding_analyse_em()` | Global | Eastmoney |
| DA-652 | Shareholders holding change | `ak.stock_gdfx_holding_change_em()` | Global | Eastmoney |
| DA-653 | Shareholders holding detail | `ak.stock_gdfx_holding_detail_em()` | Global | Eastmoney |
| DA-654 | Shareholders holding statistics | `ak.stock_gdfx_holding_statistics_em()` | Global | Eastmoney |
| DA-655 | Shareholders holding teamwork | `ak.stock_gdfx_holding_teamwork_em()` | Global | Eastmoney |
| DA-656 | Shareholders top 10 | `ak.stock_gdfx_top_10_em()` | Global | Eastmoney |
| DA-657 | Insider holdings | `ak.stock_ggcg_em()` | China | Eastmoney |
| DA-658 | Share pledges distribute statistics bank | `ak.stock_gpzy_distribute_statistics_bank_em()` | China | Eastmoney |
| DA-659 | Share pledges distribute statistics company | `ak.stock_gpzy_distribute_statistics_company_em()` | China | Eastmoney |
| DA-660 | Share pledges individual pledge ratio detail | `ak.stock_gpzy_individual_pledge_ratio_detail_em()` | China | Eastmoney |
| DA-661 | Share pledges industry data | `ak.stock_gpzy_industry_data_em()` | China | Eastmoney |
| DA-662 | Share pledges pledge ratio chinaclear | `ak.stock_gpzy_pledge_ratio_chinaclear()` | China |  |
| DA-663 | Share pledges pledge ratio detail | `ak.stock_gpzy_pledge_ratio_detail_em()` | China | Eastmoney |
| DA-664 | Share pledges pledge ratio | `ak.stock_gpzy_pledge_ratio_em()` | China | Eastmoney |
| DA-665 | Share pledges profile | `ak.stock_gpzy_profile_em()` | China | Eastmoney |
| DA-666 | Gsrl gsdt | `ak.stock_gsrl_gsdt_em()` | China | Eastmoney |
| DA-667 | History dividend | `ak.stock_history_dividend()` | China |  |
| DA-668 | History dividend detail | `ak.stock_history_dividend_detail()` | China |  |
| DA-669 | Hong Kong fhpx detail | `ak.stock_hk_fhpx_detail_ths()` | Hong Kong | Tonghuashun |
| DA-670 | Hong Kong Stock Connect components | `ak.stock_hk_ggt_components_em()` | Hong Kong | Eastmoney |
| DA-671 | Hong Kong gxl | `ak.stock_hk_gxl_lg()` | Hong Kong | Legulegu |
| DA-672 | Hong Kong hot ranking detail | `ak.stock_hk_hot_rank_detail_em()` | Hong Kong | Eastmoney |
| DA-673 | Hong Kong hot ranking detail realtime | `ak.stock_hk_hot_rank_detail_realtime_em()` | Hong Kong | Eastmoney |
| DA-674 | Hong Kong hot ranking | `ak.stock_hk_hot_rank_em()` | Hong Kong | Eastmoney |
| DA-675 | Hong Kong hot ranking latest | `ak.stock_hk_hot_rank_latest_em()` | Hong Kong | Eastmoney |
| DA-676 | Hong Kong indicator eniu | `ak.stock_hk_indicator_eniu()` | Hong Kong |  |
| DA-677 | Hong Kong profit forecast et | `ak.stock_hk_profit_forecast_et()` | Hong Kong |  |
| DA-678 | Hong Kong valuation | `ak.stock_hk_valuation_baidu()` | Hong Kong | Baidu |
| DA-679 | Hold control | `ak.stock_hold_control_cninfo()` | China | CNINFO |
| DA-680 | Hold management detail (CNINFO) | `ak.stock_hold_management_detail_cninfo()` | China | CNINFO |

[← Previous page](stocks.md) · Page 2 of 4 · [Next page →](stocks-3.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
