[Library](../README.md) / [Data feeds](README.md) / Bonds

# Bonds

Bond prices, yields and convertible bond data. 69 in total.

**How to use this**

- Calls that start `obb.` need `pip install openbb` and then `from openbb import obb`. Calls that start `ak.` need `pip install akshare` and then `import akshare as ak`.
- Many calls need inputs such as a symbol or dates, and some need a free key. Paste the call into Claude and ask for a working example.
- To let Claude read prices without you running code, add a connector marked read-only: [data and broker connectors for Claude](https://quants.md/mcps/).

| ID | Data | Call | Region | Source |
|---|---|---|---|---|
| DA-143 | Corporate: bond prices | `obb.fixedincome.corporate.bond_prices()` | US and global |  |
| DA-144 | Corporate: commercial paper | `obb.fixedincome.corporate.commercial_paper()` | US and global |  |
| DA-145 | Corporate: hqm | `obb.fixedincome.corporate.hqm()` | US and global |  |
| DA-146 | Corporate: spot rates | `obb.fixedincome.corporate.spot_rates()` | US and global |  |
| DA-147 | Bond indices | `obb.fixedincome.bond_indices()` | US and global |  |
| DA-148 | Mortgage indices | `obb.fixedincome.mortgage_indices()` | US and global |  |
| DA-149 | Government: svensson yield curve | `obb.fixedincome.government.svensson_yield_curve()` | US and global |  |
| DA-150 | Government: tips yields | `obb.fixedincome.government.tips_yields()` | US and global |  |
| DA-151 | Government: treasury auctions | `obb.fixedincome.government.treasury_auctions()` | US and global |  |
| DA-152 | Government: treasury prices | `obb.fixedincome.government.treasury_prices()` | US and global |  |
| DA-153 | Government: treasury rates | `obb.fixedincome.government.treasury_rates()` | US and global |  |
| DA-154 | Government: yield curve | `obb.fixedincome.government.yield_curve()` | US and global |  |
| DA-155 | Rate: ameribor | `obb.fixedincome.rate.ameribor()` | US and global |  |
| DA-156 | Rate: dpcredit | `obb.fixedincome.rate.dpcredit()` | US and global |  |
| DA-157 | Rate: ecb | `obb.fixedincome.rate.ecb()` | US and global |  |
| DA-158 | Rate: effr | `obb.fixedincome.rate.effr()` | US and global |  |
| DA-159 | Rate: effr forecast | `obb.fixedincome.rate.effr_forecast()` | US and global |  |
| DA-160 | Rate: estr | `obb.fixedincome.rate.estr()` | US and global |  |
| DA-161 | Rate: iorb | `obb.fixedincome.rate.iorb()` | US and global |  |
| DA-162 | Rate: overnight bank funding | `obb.fixedincome.rate.overnight_bank_funding()` | US and global |  |
| DA-163 | Rate: sofr | `obb.fixedincome.rate.sofr()` | US and global |  |
| DA-164 | Rate: sonia | `obb.fixedincome.rate.sonia()` | US and global |  |
| DA-165 | Spreads: tcm | `obb.fixedincome.spreads.tcm()` | US and global |  |
| DA-166 | Spreads: tcm effr | `obb.fixedincome.spreads.tcm_effr()` | US and global |  |
| DA-167 | Spreads: treasury effr | `obb.fixedincome.spreads.treasury_effr()` | US and global |  |
| DA-185 | Available index | `ak.bond_available_index_cbond()` | China | ChinaBond |
| DA-186 | Cash summary | `ak.bond_cash_summary_sse()` | China | Shanghai Exchange |
| DA-187 | Convertible bond adj logs | `ak.bond_cb_adj_logs_jsl()` | China | Jisilu |
| DA-188 | Convertible bond comparison | `ak.bond_cb_comparison_em()` | China | Eastmoney |
| DA-189 | Convertible bond conversion | `ak.bond_cb_conversion_cninfo()` | China | CNINFO |
| DA-190 | Convertible bond daily | `ak.bond_cb_daily_sina()` | China | Sina |
| DA-191 | Convertible bond price history minute bars | `ak.bond_cb_hist_min_em()` | China | Eastmoney |
| DA-192 | Convertible bond index | `ak.bond_cb_index_jsl()` | China | Jisilu |
| DA-193 | Convertible bond details | `ak.bond_cb_info_em()` | China | Eastmoney |
| DA-194 | Convertible bond issue | `ak.bond_cb_issue_cninfo()` | China | CNINFO |
| DA-195 | Convertible bond | `ak.bond_cb_jsl()` | China | Jisilu |
| DA-196 | Convertible bond list (Eastmoney) | `ak.bond_cb_list_em()` | China | Eastmoney |
| DA-197 | Convertible bond list (Tonghuashun) | `ak.bond_cb_list_ths()` | China | Tonghuashun |
| DA-198 | Convertible bond pre minute bars | `ak.bond_cb_pre_min_em()` | China | Eastmoney |
| DA-199 | Convertible bond profile | `ak.bond_cb_profile_sina()` | China | Sina |
| DA-200 | Convertible bond realtime | `ak.bond_cb_realtime_sina()` | China | Sina |
| DA-201 | Convertible bond redeem | `ak.bond_cb_redeem_jsl()` | China | Jisilu |
| DA-202 | Convertible bond summary | `ak.bond_cb_summary_sina()` | China | Sina |
| DA-203 | Convertible bond value analysis | `ak.bond_cb_value_analysis_em()` | China | Eastmoney |
| DA-204 | China yield | `ak.bond_china_yield()` | China |  |
| DA-205 | Composite index | `ak.bond_composite_index_cbond()` | China | ChinaBond |
| DA-206 | Corporate issue | `ak.bond_corporate_issue_cninfo()` | China | CNINFO |
| DA-207 | Deal summary | `ak.bond_deal_summary_sse()` | China | Shanghai Exchange |
| DA-208 | Debt nafmii | `ak.bond_debt_nafmii()` | China |  |
| DA-209 | Gb US | `ak.bond_gb_us_sina()` | US | Sina |
| DA-210 | Gb China | `ak.bond_gb_zh_sina()` | China | Sina |
| DA-211 | Index general | `ak.bond_index_general_cbond()` | China | ChinaBond |
| DA-212 | Details cm | `ak.bond_info_cm()` | China |  |
| DA-213 | Details cm query | `ak.bond_info_cm_query()` | China |  |
| DA-214 | Details detail cm | `ak.bond_info_detail_cm()` | China |  |
| DA-215 | Local government issue | `ak.bond_local_government_issue_cninfo()` | China | CNINFO |
| DA-216 | New composite index | `ak.bond_new_composite_index_cbond()` | China | ChinaBond |
| DA-217 | Repo price history | `ak.bond_repo_hist_em()` | China | Eastmoney |
| DA-218 | Repo Shanghai | `ak.bond_repo_sh_em()` | China | Eastmoney |
| DA-219 | Repo Shenzhen | `ak.bond_repo_sz_em()` | China | Eastmoney |
| DA-220 | Live prices deal | `ak.bond_spot_deal()` | China |  |
| DA-221 | Live prices quote | `ak.bond_spot_quote()` | China |  |
| DA-222 | Treasury index | `ak.bond_treasury_index_cbond()` | China | ChinaBond |
| DA-223 | Treasury issue | `ak.bond_treasury_issue_cninfo()` | China | CNINFO |
| DA-224 | China close yield cm | `ak.bond_zh_close_yield_cm()` | China |  |
| DA-225 | China close yield map cm | `ak.bond_zh_close_yield_map_cm()` | China |  |
| DA-226 | China hs daily | `ak.bond_zh_hs_daily_sina()` | China | Sina |
| DA-227 | China hs realtime | `ak.bond_zh_hs_realtime_sina()` | China | Sina |
| DA-228 | China US yield | `ak.bond_zh_us_yield_em()` | US | Eastmoney |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
