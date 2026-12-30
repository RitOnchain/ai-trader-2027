[Library](../README.md) / [Data feeds](README.md) / Economy

# Economy

Inflation, jobs, growth, trade and other economic numbers. 203 in total, DA-022 to DA-377 on this page.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

Page 1 of 3 · [Next page →](economy-2.md)

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-022 | Available indicators | `obb.economy.available_indicators()` | US and global |  |
| DA-023 | Balance of payments | `obb.economy.balance_of_payments()` | US and global |  |
| DA-024 | Calendar | `obb.economy.calendar()` | US and global |  |
| DA-025 | Central bank holdings | `obb.economy.central_bank_holdings()` | US and global |  |
| DA-026 | Composite leading indicator | `obb.economy.composite_leading_indicator()` | US and global |  |
| DA-027 | Country profile | `obb.economy.country_profile()` | US and global |  |
| DA-028 | Cpi | `obb.economy.cpi()` | US and global |  |
| DA-029 | Direction of trade | `obb.economy.direction_of_trade()` | US and global |  |
| DA-030 | Export destinations | `obb.economy.export_destinations()` | US and global |  |
| DA-031 | Fomc documents | `obb.economy.fomc_documents()` | US and global |  |
| DA-032 | Fred regional | `obb.economy.fred_regional()` | US and global |  |
| DA-033 | Fred release table | `obb.economy.fred_release_table()` | US and global |  |
| DA-034 | Fred search | `obb.economy.fred_search()` | US and global |  |
| DA-035 | Fred series | `obb.economy.fred_series()` | US and global |  |
| DA-036 | House price index | `obb.economy.house_price_index()` | US and global |  |
| DA-037 | Indicators | `obb.economy.indicators()` | US and global |  |
| DA-038 | Interest rates | `obb.economy.interest_rates()` | US and global |  |
| DA-039 | Money measures | `obb.economy.money_measures()` | US and global |  |
| DA-040 | Pce | `obb.economy.pce()` | US and global |  |
| DA-041 | Primary dealer fails | `obb.economy.primary_dealer_fails()` | US and global |  |
| DA-042 | Primary dealer positioning | `obb.economy.primary_dealer_positioning()` | US and global |  |
| DA-043 | Retail prices | `obb.economy.retail_prices()` | US and global |  |
| DA-044 | Risk premium | `obb.economy.risk_premium()` | US and global |  |
| DA-045 | Share price index | `obb.economy.share_price_index()` | US and global |  |
| DA-046 | Total factor productivity | `obb.economy.total_factor_productivity()` | US and global |  |
| DA-047 | Unemployment | `obb.economy.unemployment()` | US and global |  |
| DA-048 | Gdp: forecast | `obb.economy.gdp.forecast()` | US and global |  |
| DA-049 | Gdp: nominal | `obb.economy.gdp.nominal()` | US and global |  |
| DA-050 | Gdp: real | `obb.economy.gdp.real()` | US and global |  |
| DA-051 | Shipping: chokepoint info | `obb.economy.shipping.chokepoint_info()` | US and global |  |
| DA-052 | Shipping: chokepoint volume | `obb.economy.shipping.chokepoint_volume()` | US and global |  |
| DA-053 | Shipping: port info | `obb.economy.shipping.port_info()` | US and global |  |
| DA-054 | Shipping: port volume | `obb.economy.shipping.port_volume()` | US and global |  |
| DA-055 | Survey: bls search | `obb.economy.survey.bls_search()` | US and global |  |
| DA-056 | Survey: bls series | `obb.economy.survey.bls_series()` | US and global |  |
| DA-057 | Survey: economic conditions chicago | `obb.economy.survey.economic_conditions_chicago()` | US and global |  |
| DA-058 | Survey: inflation expectations | `obb.economy.survey.inflation_expectations()` | US and global |  |
| DA-059 | Survey: manufacturing outlook ny | `obb.economy.survey.manufacturing_outlook_ny()` | US and global |  |
| DA-060 | Survey: manufacturing outlook texas | `obb.economy.survey.manufacturing_outlook_texas()` | US and global |  |
| DA-061 | Survey: nonfarm payrolls | `obb.economy.survey.nonfarm_payrolls()` | US and global |  |
| DA-062 | Survey: sloos | `obb.economy.survey.sloos()` | US and global |  |
| DA-063 | Survey: university of michigan | `obb.economy.survey.university_of_michigan()` | US and global |  |
| DA-320 | Australia bank rate | `ak.macro_australia_bank_rate()` | Global |  |
| DA-321 | Australia CPI inflation qoq | `ak.macro_australia_cpi_qoq()` | Global |  |
| DA-322 | Australia CPI inflation yearly change | `ak.macro_australia_cpi_yoy()` | Global |  |
| DA-323 | Australia PPI inflation qoq | `ak.macro_australia_ppi_qoq()` | Global |  |
| DA-324 | Australia retail sales monthly change | `ak.macro_australia_retail_sales_mom()` | Global |  |
| DA-325 | Australia trade | `ak.macro_australia_trade()` | Global |  |
| DA-326 | Australia unemployment rate | `ak.macro_australia_unemployment_rate()` | Global |  |
| DA-327 | Calendar (Baidu) | `ak.macro_calendar_baidu()` | China | Baidu |
| DA-328 | Calendar ws | `ak.macro_calendar_ws()` | China |  |
| DA-329 | Canada bank rate | `ak.macro_canada_bank_rate()` | Global |  |
| DA-330 | Canada core CPI inflation monthly change | `ak.macro_canada_core_cpi_mom()` | Global |  |
| DA-331 | Canada core CPI inflation yearly change | `ak.macro_canada_core_cpi_yoy()` | Global |  |
| DA-332 | Canada CPI inflation monthly change | `ak.macro_canada_cpi_mom()` | Global |  |
| DA-333 | Canada CPI inflation yearly change | `ak.macro_canada_cpi_yoy()` | Global |  |
| DA-334 | Canada GDP monthly change | `ak.macro_canada_gdp_mom()` | Global |  |
| DA-335 | Canada house starts | `ak.macro_canada_house_starts()` | Global |  |
| DA-336 | Canada retail sales monthly change | `ak.macro_canada_retail_sales_mom()` | Global |  |
| DA-337 | Canada trade | `ak.macro_canada_trade()` | Global |  |
| DA-338 | Canada unemployment rate | `ak.macro_canada_unemployment_rate()` | Global |  |
| DA-339 | China agricultural index | `ak.macro_china_agricultural_index()` | China |  |
| DA-340 | China agricultural product | `ak.macro_china_agricultural_product()` | China |  |
| DA-341 | China ai | `ak.macro_china_ai_cx()` | China | Caixin |
| DA-342 | China awpr | `ak.macro_china_awpr_cx()` | China | Caixin |
| DA-343 | China bank financing | `ak.macro_china_bank_financing()` | China |  |
| DA-344 | China bdti index | `ak.macro_china_bdti_index()` | China |  |
| DA-345 | China bei | `ak.macro_china_bei_cx()` | China | Caixin |
| DA-346 | China bsi index | `ak.macro_china_bsi_index()` | China |  |
| DA-347 | China cci | `ak.macro_china_cci_cx()` | China | Caixin |
| DA-348 | China central bank balance | `ak.macro_china_central_bank_balance()` | China |  |
| DA-349 | China cgpi | `ak.macro_china_cgpi()` | China |  |
| DA-350 | China ci | `ak.macro_china_ci_cx()` | China | Caixin |
| DA-351 | China commodity price index | `ak.macro_china_commodity_price_index()` | China |  |
| DA-352 | China construction index | `ak.macro_china_construction_index()` | China |  |
| DA-353 | China construction price index | `ak.macro_china_construction_price_index()` | China |  |
| DA-354 | China consumer confidence | `ak.macro_china_consumer_confidence()` | China |  |
| DA-355 | China consumer goods retail | `ak.macro_china_consumer_goods_retail()` | China |  |
| DA-356 | China CPI inflation | `ak.macro_china_cpi()` | China |  |
| DA-357 | China customs trade | `ak.macro_china_customs_trade()` | China |  |
| DA-358 | China deposit | `ak.macro_china_deposit()` | China |  |
| DA-359 | China energy index | `ak.macro_china_energy_index()` | China |  |
| DA-360 | China enterprise boom index | `ak.macro_china_enterprise_boom_index()` | China |  |
| DA-361 | China fdi | `ak.macro_china_fdi()` | China |  |
| DA-362 | China fiscal revenue | `ak.macro_china_fiscal_revenue()` | China |  |
| DA-363 | China fixed asset investment | `ak.macro_china_fixed_asset_investment()` | China |  |
| DA-364 | China freight index | `ak.macro_china_freight_index()` | China |  |
| DA-365 | China FX gold (Eastmoney) | `ak.macro_china_fx_gold_em()` | Global | Eastmoney |
| DA-366 | China FX gold (Sina) | `ak.macro_china_fx_gold_sina()` | Global | Sina |
| DA-367 | China FX loan | `ak.macro_china_fx_loan()` | Global |  |
| DA-368 | China GDP | `ak.macro_china_gdp()` | China |  |
| DA-369 | China Hong Kong building amount | `ak.macro_china_hk_building_amount()` | Hong Kong |  |
| DA-370 | China Hong Kong building volume | `ak.macro_china_hk_building_volume()` | Hong Kong |  |
| DA-371 | China Hong Kong CPI inflation | `ak.macro_china_hk_cpi()` | Hong Kong |  |
| DA-372 | China Hong Kong CPI inflation yearly change | `ak.macro_china_hk_cpi_yoy()` | Hong Kong |  |
| DA-373 | China Hong Kong GDP | `ak.macro_china_hk_gdp()` | Hong Kong |  |
| DA-374 | China Hong Kong GDP yearly change | `ak.macro_china_hk_gdp_yoy()` | Hong Kong |  |
| DA-375 | China Hong Kong PPI inflation yearly change | `ak.macro_china_hk_ppi_yoy()` | Hong Kong |  |
| DA-376 | China Hong Kong trade balance yearly change | `ak.macro_china_hk_trade_balance_yoy()` | Hong Kong |  |
| DA-377 | China Hong Kong unemployment rate | `ak.macro_china_hk_unemployment_rate()` | Hong Kong |  |

Page 1 of 3 · [Next page →](economy-2.md)

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
