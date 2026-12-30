[Library](../README.md) / [Data feeds](README.md) / Stocks

# Stocks, page 3

Share prices, company accounts, filings, dividends and money flow. 381 in total, DA-681 to DA-780 on this page.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

[← Previous page](stocks-2.md) · Page 3 of 4 · [Next page →](stocks-4.md)

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-681 | Hold management detail (Eastmoney) | `ak.stock_hold_management_detail_em()` | China | Eastmoney |
| DA-682 | Hold management person | `ak.stock_hold_management_person_em()` | China | Eastmoney |
| DA-683 | Hold num | `ak.stock_hold_num_cninfo()` | China | CNINFO |
| DA-684 | Hot deal | `ak.stock_hot_deal_xq()` | China | Xueqiu |
| DA-685 | Hot follow | `ak.stock_hot_follow_xq()` | China | Xueqiu |
| DA-686 | Hot keyword | `ak.stock_hot_keyword_em()` | China | Eastmoney |
| DA-687 | Hot ranking detail | `ak.stock_hot_rank_detail_em()` | China | Eastmoney |
| DA-688 | Hot ranking detail realtime | `ak.stock_hot_rank_detail_realtime_em()` | China | Eastmoney |
| DA-689 | Hot ranking | `ak.stock_hot_rank_em()` | China | Eastmoney |
| DA-690 | Hot ranking latest | `ak.stock_hot_rank_latest_em()` | China | Eastmoney |
| DA-691 | Hot ranking relate | `ak.stock_hot_rank_relate_em()` | China | Eastmoney |
| DA-692 | Hot search | `ak.stock_hot_search_baidu()` | China | Baidu |
| DA-693 | Hot tweet | `ak.stock_hot_tweet_xq()` | China | Xueqiu |
| DA-694 | Hot up | `ak.stock_hot_up_em()` | China | Eastmoney |
| DA-695 | Stock Connect fund flow summary | `ak.stock_hsgt_fund_flow_summary_em()` | China | Eastmoney |
| DA-696 | Stock Connect fund minute bars | `ak.stock_hsgt_fund_min_em()` | China | Eastmoney |
| DA-697 | Stock Connect price history | `ak.stock_hsgt_hist_em()` | China | Eastmoney |
| DA-698 | Stock Connect individual detail | `ak.stock_hsgt_individual_detail_em()` | China | Eastmoney |
| DA-699 | Stock Connect individual | `ak.stock_hsgt_individual_em()` | China | Eastmoney |
| DA-700 | Stock Connect institution statistics | `ak.stock_hsgt_institution_statistics_em()` | China | Eastmoney |
| DA-701 | Stock Connect Shanghai Hong Kong live prices | `ak.stock_hsgt_sh_hk_spot_em()` | Hong Kong | Eastmoney |
| DA-702 | Stock Connect stock statistics | `ak.stock_hsgt_stock_statistics_em()` | China | Eastmoney |
| DA-703 | Index PB ratio | `ak.stock_index_pb_lg()` | China | Legulegu |
| DA-704 | Index PE ratio | `ak.stock_index_pe_lg()` | China | Legulegu |
| DA-705 | Individual notice report | `ak.stock_individual_notice_report()` | China |  |
| DA-706 | Industry category | `ak.stock_industry_category_cninfo()` | China | CNINFO |
| DA-707 | Industry change | `ak.stock_industry_change_cninfo()` | China | CNINFO |
| DA-708 | Industry clf price history | `ak.stock_industry_clf_hist_sw()` | China | Shenwan |
| DA-709 | Industry PE ratio ratio | `ak.stock_industry_pe_ratio_cninfo()` | China | CNINFO |
| DA-710 | Details A-share code name | `ak.stock_info_a_code_name()` | China |  |
| DA-711 | Details Beijing name code | `ak.stock_info_bj_name_code()` | China |  |
| DA-712 | Details change name | `ak.stock_info_change_name()` | China |  |
| DA-713 | Details Shanghai delist | `ak.stock_info_sh_delist()` | China |  |
| DA-714 | Details Shanghai name code | `ak.stock_info_sh_name_code()` | China |  |
| DA-715 | Details Shenzhen change name | `ak.stock_info_sz_change_name()` | China |  |
| DA-716 | Details Shenzhen delist | `ak.stock_info_sz_delist()` | China |  |
| DA-717 | Details Shenzhen name code | `ak.stock_info_sz_name_code()` | China |  |
| DA-718 | Inner trade | `ak.stock_inner_trade_xq()` | China | Xueqiu |
| DA-719 | Institute hold | `ak.stock_institute_hold()` | China |  |
| DA-720 | Institute hold detail | `ak.stock_institute_hold_detail()` | China |  |
| DA-721 | Institute recommend | `ak.stock_institute_recommend()` | China |  |
| DA-722 | Institute recommend detail | `ak.stock_institute_recommend_detail()` | China |  |
| DA-723 | IPO declare | `ak.stock_ipo_declare_em()` | China | Eastmoney |
| DA-724 | IPO Hong Kong | `ak.stock_ipo_hk_ths()` | Hong Kong | Tonghuashun |
| DA-725 | IPO details | `ak.stock_ipo_info()` | China |  |
| DA-726 | IPO review | `ak.stock_ipo_review_em()` | China | Eastmoney |
| DA-727 | IPO summary | `ak.stock_ipo_summary_cninfo()` | China | CNINFO |
| DA-728 | IPO | `ak.stock_ipo_ths()` | China | Tonghuashun |
| DA-729 | IPO tutor | `ak.stock_ipo_tutor_em()` | China | Eastmoney |
| DA-730 | Irm ans | `ak.stock_irm_ans_cninfo()` | China | CNINFO |
| DA-731 | Irm | `ak.stock_irm_cninfo()` | China | CNINFO |
| DA-732 | Fund visits detail | `ak.stock_jgdy_detail_em()` | China | Eastmoney |
| DA-733 | Fund visits tj | `ak.stock_jgdy_tj_em()` | China | Eastmoney |
| DA-734 | Lh yyb capital | `ak.stock_lh_yyb_capital()` | China |  |
| DA-735 | Lh yyb control | `ak.stock_lh_yyb_control()` | China |  |
| DA-736 | Lh yyb most | `ak.stock_lh_yyb_most()` | China |  |
| DA-737 | Top-trader list detail daily | `ak.stock_lhb_detail_daily_sina()` | China | Sina |
| DA-738 | Top-trader list detail | `ak.stock_lhb_detail_em()` | China | Eastmoney |
| DA-739 | Top-trader list ggtj | `ak.stock_lhb_ggtj_sina()` | China | Sina |
| DA-740 | Top-trader list hyyyb | `ak.stock_lhb_hyyyb_em()` | China | Eastmoney |
| DA-741 | Top-trader list jgmmtj | `ak.stock_lhb_jgmmtj_em()` | China | Eastmoney |
| DA-742 | Top-trader list jgmx | `ak.stock_lhb_jgmx_sina()` | China | Sina |
| DA-743 | Top-trader list jgstatistic | `ak.stock_lhb_jgstatistic_em()` | China | Eastmoney |
| DA-744 | Top-trader list jgzz | `ak.stock_lhb_jgzz_sina()` | China | Sina |
| DA-745 | Top-trader list stock detail date | `ak.stock_lhb_stock_detail_date_em()` | China | Eastmoney |
| DA-746 | Top-trader list stock detail | `ak.stock_lhb_stock_detail_em()` | China | Eastmoney |
| DA-747 | Top-trader list stock statistic | `ak.stock_lhb_stock_statistic_em()` | China | Eastmoney |
| DA-748 | Top-trader list traderstatistic | `ak.stock_lhb_traderstatistic_em()` | China | Eastmoney |
| DA-749 | Top-trader list yyb detail | `ak.stock_lhb_yyb_detail_em()` | China | Eastmoney |
| DA-750 | Top-trader list yybph | `ak.stock_lhb_yybph_em()` | China | Eastmoney |
| DA-751 | Top-trader list yytj | `ak.stock_lhb_yytj_sina()` | China | Sina |
| DA-752 | Income statement | `ak.stock_lrb_em()` | China | Eastmoney |
| DA-753 | Main stock holder | `ak.stock_main_stock_holder()` | China |  |
| DA-754 | Management change | `ak.stock_management_change_ths()` | China | Tonghuashun |
| DA-755 | Margin account details | `ak.stock_margin_account_info()` | China |  |
| DA-756 | Margin (Beijing Exchange) | `ak.stock_margin_bse()` | China | Beijing Exchange |
| DA-757 | Margin detail (Beijing Exchange) | `ak.stock_margin_detail_bse()` | China | Beijing Exchange |
| DA-758 | Margin detail (Shanghai Exchange) | `ak.stock_margin_detail_sse()` | China | Shanghai Exchange |
| DA-759 | Margin detail (Shenzhen Exchange) | `ak.stock_margin_detail_szse()` | China | Shenzhen Exchange |
| DA-760 | Margin ratio pa | `ak.stock_margin_ratio_pa()` | China |  |
| DA-761 | Margin (Shanghai Exchange) | `ak.stock_margin_sse()` | China | Shanghai Exchange |
| DA-762 | Margin sse | `ak.stock_margin_sse_js()` | China | Jin10 |
| DA-763 | Margin (Shenzhen Exchange) | `ak.stock_margin_szse()` | China | Shenzhen Exchange |
| DA-764 | Margin szse | `ak.stock_margin_szse_js()` | China | Jin10 |
| DA-765 | Margin underlying details (Beijing Exchange) | `ak.stock_margin_underlying_info_bse()` | China | Beijing Exchange |
| DA-766 | Margin underlying details (Shenzhen Exchange) | `ak.stock_margin_underlying_info_szse()` | China | Shenzhen Exchange |
| DA-767 | Market activity | `ak.stock_market_activity_legu()` | China | Legulegu |
| DA-768 | Market PB ratio | `ak.stock_market_pb_lg()` | China | Legulegu |
| DA-769 | Market PE ratio | `ak.stock_market_pe_lg()` | China | Legulegu |
| DA-770 | New gh | `ak.stock_new_gh_cninfo()` | China | CNINFO |
| DA-771 | New IPO | `ak.stock_new_ipo_cninfo()` | China | CNINFO |
| DA-772 | News cjzc | `ak.stock_news_cjzc_em()` | China | Eastmoney |
| DA-773 | News | `ak.stock_news_em()` | China | Eastmoney |
| DA-774 | News global cls | `ak.stock_news_global_cls()` | Global |  |
| DA-775 | News global (Eastmoney) | `ak.stock_news_global_em()` | Global | Eastmoney |
| DA-776 | News global futu | `ak.stock_news_global_futu()` | Global |  |
| DA-777 | News global (Sina) | `ak.stock_news_global_sina()` | Global | Sina |
| DA-778 | News global (Tonghuashun) | `ak.stock_news_global_ths()` | Global | Tonghuashun |
| DA-779 | News main | `ak.stock_news_main_cx()` | China | Caixin |
| DA-780 | Notice report | `ak.stock_notice_report()` | China |  |

[← Previous page](stocks-2.md) · Page 3 of 4 · [Next page →](stocks-4.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
