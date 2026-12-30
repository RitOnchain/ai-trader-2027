[Library](../README.md) / [Data feeds](README.md) / Stocks

# Stocks

Share prices, company accounts, filings, dividends and money flow. 381 in total, DA-064 to DA-580 on this page.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

Page 1 of 4 · [Next page →](stocks-2.md)

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-064 | Calendar: dividend | `obb.equity.calendar.dividend()` | US and global |  |
| DA-065 | Calendar: earnings | `obb.equity.calendar.earnings()` | US and global |  |
| DA-066 | Calendar: events | `obb.equity.calendar.events()` | US and global |  |
| DA-067 | Calendar: ipo | `obb.equity.calendar.ipo()` | US and global |  |
| DA-068 | Calendar: splits | `obb.equity.calendar.splits()` | US and global |  |
| DA-069 | Compare: company facts | `obb.equity.compare.company_facts()` | US and global |  |
| DA-070 | Compare: groups | `obb.equity.compare.groups()` | US and global |  |
| DA-071 | Compare: peers | `obb.equity.compare.peers()` | US and global |  |
| DA-072 | Darkpool: otc | `obb.equity.darkpool.otc()` | US and global |  |
| DA-073 | Discovery: active | `obb.equity.discovery.active()` | US and global |  |
| DA-074 | Discovery: aggressive small caps | `obb.equity.discovery.aggressive_small_caps()` | US and global |  |
| DA-075 | Discovery: filings | `obb.equity.discovery.filings()` | US and global |  |
| DA-076 | Discovery: gainers | `obb.equity.discovery.gainers()` | US and global |  |
| DA-077 | Discovery: growth tech | `obb.equity.discovery.growth_tech()` | US and global |  |
| DA-078 | Discovery: latest financial reports | `obb.equity.discovery.latest_financial_reports()` | US and global |  |
| DA-079 | Discovery: losers | `obb.equity.discovery.losers()` | US and global |  |
| DA-080 | Discovery: top retail | `obb.equity.discovery.top_retail()` | US and global |  |
| DA-081 | Discovery: undervalued growth | `obb.equity.discovery.undervalued_growth()` | US and global |  |
| DA-082 | Discovery: undervalued large caps | `obb.equity.discovery.undervalued_large_caps()` | US and global |  |
| DA-083 | Historical market cap | `obb.equity.historical_market_cap()` | US and global |  |
| DA-084 | Market snapshots | `obb.equity.market_snapshots()` | US and global |  |
| DA-085 | Profile | `obb.equity.profile()` | US and global |  |
| DA-086 | Screener | `obb.equity.screener()` | US and global |  |
| DA-087 | Search | `obb.equity.search()` | US and global |  |
| DA-088 | Estimates: analyst search | `obb.equity.estimates.analyst_search()` | US and global |  |
| DA-089 | Estimates: consensus | `obb.equity.estimates.consensus()` | US and global |  |
| DA-090 | Estimates: forward ebitda | `obb.equity.estimates.forward_ebitda()` | US and global |  |
| DA-091 | Estimates: forward eps | `obb.equity.estimates.forward_eps()` | US and global |  |
| DA-092 | Estimates: forward pe | `obb.equity.estimates.forward_pe()` | US and global |  |
| DA-093 | Estimates: forward sales | `obb.equity.estimates.forward_sales()` | US and global |  |
| DA-094 | Estimates: historical | `obb.equity.estimates.historical()` | US and global |  |
| DA-095 | Estimates: price target | `obb.equity.estimates.price_target()` | US and global |  |
| DA-096 | Fundamental: balance | `obb.equity.fundamental.balance()` | US and global |  |
| DA-097 | Fundamental: balance growth | `obb.equity.fundamental.balance_growth()` | US and global |  |
| DA-098 | Fundamental: cash | `obb.equity.fundamental.cash()` | US and global |  |
| DA-099 | Fundamental: cash growth | `obb.equity.fundamental.cash_growth()` | US and global |  |
| DA-100 | Fundamental: dividends | `obb.equity.fundamental.dividends()` | US and global |  |
| DA-101 | Fundamental: employee count | `obb.equity.fundamental.employee_count()` | US and global |  |
| DA-102 | Fundamental: esg score | `obb.equity.fundamental.esg_score()` | US and global |  |
| DA-103 | Fundamental: filings | `obb.equity.fundamental.filings()` | US and global |  |
| DA-104 | Fundamental: historical attributes | `obb.equity.fundamental.historical_attributes()` | US and global |  |
| DA-105 | Fundamental: historical eps | `obb.equity.fundamental.historical_eps()` | US and global |  |
| DA-106 | Fundamental: historical splits | `obb.equity.fundamental.historical_splits()` | US and global |  |
| DA-107 | Fundamental: income | `obb.equity.fundamental.income()` | US and global |  |
| DA-108 | Fundamental: income growth | `obb.equity.fundamental.income_growth()` | US and global |  |
| DA-109 | Fundamental: latest attributes | `obb.equity.fundamental.latest_attributes()` | US and global |  |
| DA-110 | Fundamental: management | `obb.equity.fundamental.management()` | US and global |  |
| DA-111 | Fundamental: management compensation | `obb.equity.fundamental.management_compensation()` | US and global |  |
| DA-112 | Fundamental: management discussion analysis | `obb.equity.fundamental.management_discussion_analysis()` | US and global |  |
| DA-113 | Fundamental: metrics | `obb.equity.fundamental.metrics()` | US and global |  |
| DA-114 | Fundamental: ratios | `obb.equity.fundamental.ratios()` | US and global |  |
| DA-115 | Fundamental: reported financials | `obb.equity.fundamental.reported_financials()` | US and global |  |
| DA-116 | Fundamental: revenue per geography | `obb.equity.fundamental.revenue_per_geography()` | US and global |  |
| DA-117 | Fundamental: revenue per segment | `obb.equity.fundamental.revenue_per_segment()` | US and global |  |
| DA-118 | Fundamental: search attributes | `obb.equity.fundamental.search_attributes()` | US and global |  |
| DA-119 | Fundamental: trailing dividend yield | `obb.equity.fundamental.trailing_dividend_yield()` | US and global |  |
| DA-120 | Fundamental: transcript | `obb.equity.fundamental.transcript()` | US and global |  |
| DA-121 | Ownership: form 13f | `obb.equity.ownership.form_13f()` | US and global |  |
| DA-122 | Ownership: government trades | `obb.equity.ownership.government_trades()` | US and global |  |
| DA-123 | Ownership: insider trading | `obb.equity.ownership.insider_trading()` | US and global |  |
| DA-124 | Ownership: institutional | `obb.equity.ownership.institutional()` | US and global |  |
| DA-125 | Ownership: major holders | `obb.equity.ownership.major_holders()` | US and global |  |
| DA-126 | Ownership: share statistics | `obb.equity.ownership.share_statistics()` | US and global |  |
| DA-127 | Price: historical | `obb.equity.price.historical()` | US and global |  |
| DA-128 | Price: nbbo | `obb.equity.price.nbbo()` | US and global |  |
| DA-129 | Price: performance | `obb.equity.price.performance()` | US and global |  |
| DA-130 | Price: quote | `obb.equity.price.quote()` | US and global |  |
| DA-131 | Shorts: fails to deliver | `obb.equity.shorts.fails_to_deliver()` | US and global |  |
| DA-132 | Shorts: short interest | `obb.equity.shorts.short_interest()` | US and global |  |
| DA-133 | Shorts: short volume | `obb.equity.shorts.short_volume()` | US and global |  |
| DA-551 | A-share all PB ratio | `ak.stock_a_all_pb()` | China |  |
| DA-552 | A-share below net asset statistics | `ak.stock_a_below_net_asset_statistics()` | China |  |
| DA-553 | A-share congestion | `ak.stock_a_congestion_lg()` | China | Legulegu |
| DA-554 | A-share gxl | `ak.stock_a_gxl_lg()` | China | Legulegu |
| DA-555 | A-share high low statistics | `ak.stock_a_high_low_statistics()` | China |  |
| DA-556 | A-share trailing last year | `ak.stock_a_ttm_lyr()` | China |  |
| DA-557 | Account statistics | `ak.stock_account_statistics_em()` | China | Eastmoney |
| DA-558 | Add stock | `ak.stock_add_stock()` | China |  |
| DA-559 | Allotment | `ak.stock_allotment_cninfo()` | China | CNINFO |
| DA-560 | Analyst detail | `ak.stock_analyst_detail_em()` | China | Eastmoney |
| DA-561 | Analyst ranking | `ak.stock_analyst_rank_em()` | China | Eastmoney |
| DA-562 | Balance sheet by report delisted | `ak.stock_balance_sheet_by_report_delisted_em()` | China | Eastmoney |
| DA-563 | Balance sheet by report | `ak.stock_balance_sheet_by_report_em()` | China | Eastmoney |
| DA-564 | Balance sheet by yearly | `ak.stock_balance_sheet_by_yearly_em()` | China | Eastmoney |
| DA-565 | Balance sheet (Tonghuashun) | `ak.stock_balance_sheet_ths()` | China | Tonghuashun |
| DA-566 | Board change | `ak.stock_board_change_em()` | China | Eastmoney |
| DA-567 | Board concept members | `ak.stock_board_concept_cons_em()` | Global | Eastmoney |
| DA-568 | Board concept price history | `ak.stock_board_concept_hist_em()` | China | Eastmoney |
| DA-569 | Board concept price history minute bars | `ak.stock_board_concept_hist_min_em()` | China | Eastmoney |
| DA-570 | Board concept index | `ak.stock_board_concept_index_ths()` | China | Tonghuashun |
| DA-571 | Board concept details | `ak.stock_board_concept_info_ths()` | China | Tonghuashun |
| DA-572 | Board concept name (Eastmoney) | `ak.stock_board_concept_name_em()` | China | Eastmoney |
| DA-573 | Board concept name (Tonghuashun) | `ak.stock_board_concept_name_ths()` | China | Tonghuashun |
| DA-574 | Board concept live prices | `ak.stock_board_concept_spot_em()` | China | Eastmoney |
| DA-575 | Board concept summary | `ak.stock_board_concept_summary_ths()` | China | Tonghuashun |
| DA-576 | Board industry members | `ak.stock_board_industry_cons_em()` | Global | Eastmoney |
| DA-577 | Board industry price history | `ak.stock_board_industry_hist_em()` | China | Eastmoney |
| DA-578 | Board industry price history minute bars | `ak.stock_board_industry_hist_min_em()` | China | Eastmoney |
| DA-579 | Board industry index | `ak.stock_board_industry_index_ths()` | China | Tonghuashun |
| DA-580 | Board industry details | `ak.stock_board_industry_info_ths()` | China | Tonghuashun |

Page 1 of 4 · [Next page →](stocks-2.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
