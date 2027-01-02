#### 2027-01-03
* 新增 [台灣利率 TaiwanInterestRate](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwaninterestrate)，資料區間 1987-05-31 ~ now（定期存款自 2001-01-31 起），提供銀行定期存款與貨幣市場共 9 種利率

#### 2027-01-02
* 新增 [期貨標的價與基差 TaiwanFuturesBasis](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesbasis-backersponsor)，資料區間 1999-01-05 ~ now

#### 2027-01-01
* [FinMind 官網](https://finmindtrade.com/)新增[英文版](https://finmindtrade.com/en/)與[日文版](https://finmindtrade.com/ja/)，現提供繁體中文、英文、日文三種語言，可在頁面右上角切換；英文、日文版的方案頁附美金參考價，實際以新台幣收費
* [期貨日成交資訊 TaiwanFuturesDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesdaily)、[選擇權日成交資訊 TaiwanOptionDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiondaily) 新增 2 個欄位：最後最佳買價 `best_bid`、最後最佳賣價 `best_ask`，資料區間：期貨 1999-04-23 ~ now、選擇權 2001-12-24 ~ now
* [期貨日成交資訊 TaiwanFuturesDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesdaily) 補上 2017-10-31 ~ 2017-12-29 的價差合約，曾下載這些日期的使用者可重新取得

#### 2026-12-31
* **資料校正公告**：以下資料集已修正並重新產製（API 與整日下載檔皆已更新），日期區間與內容請見官網[資料維護紀錄](https://finmindtrade.com/analysis/#/data/data_quality/corrections)。**曾下載或查詢過相關日期資料的使用者請重新取得資料**
    * 逐筆與分 K：[TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period)

#### 2026-12-30
* **資料校正公告**：以下資料集已修正並重新產製（API 已更新），日期區間與內容請見官網[資料維護紀錄](https://finmindtrade.com/analysis/#/data/data_quality/corrections)。**曾下載或查詢過相關日期資料的使用者請重新取得資料**
    * 美股：[USStockPrice](https://finmind.github.io/tutor/UnitedStatesMarket/Technical/#usstockprice)（`^VIX`）

#### 2026-12-29
* 新增 [期貨鉅額交易買賣日報表 TaiwanFuturesBlockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesblocktradingdailyreport-backersponsor)、[選擇權鉅額交易買賣日報表 TaiwanOptionBlockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionblocktradingdailyreport-backersponsor)，資料區間 2026-12-24 ~ now，提供各期貨商在每個契約、每個價位的買進與賣出口數
* [台灣股票下市櫃表 TaiwanStockDelisting](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdelisting) 新增 4 個欄位：市場別 `market`、下市原因 `reason`（僅終止上櫃的公司提供）、轉市場日 `transfer_date`、下市日來源 `date_source`

#### 2026-12-28
* 新增 [台灣黃金現貨日成交資訊 TaiwanGoldSpotPrice](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwangoldspotprice)，資料區間 2015-01-05 ~ now，提供 AU9901 臺銀金、AU9902 一銀金每日最高價、最低價、成交均價（元／台錢）、成交量（台錢）與成交筆數
* 補上以下資料集的歷史資料（API 皆可取得），日期區間與內容請見官網[資料維護紀錄](https://finmindtrade.com/analysis/#/data/data_quality/corrections)，曾下載這些日期的使用者可重新取得：
    * [資產負債表 TaiwanStockBalanceSheet](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)：資料區間延伸為 1989-03-31 ~ now（2011 年以前為舊制財報主要科目）
    * [月營收表 TaiwanStockMonthRevenue](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmonthrevenue)：補上 2013 年以後下市公司至下市為止的月營收
    * [個股三大法人買賣表 TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysell)、[個股三大法人買賣表（寬表）TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysellwide)：補上上市股票 2005-01-03 ~ 2012-05-01
    * [期貨最後結算價 TaiwanFuturesFinalSettlementPrice](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesfinalsettlementprice-backersponsor)：補上股票期貨 2010-01 ~ 2013-02、匯率期貨（2015-08-19 起）、利率期貨 CPF、GBF，`futures_type` 新增 `fx`、`interest_rate`
    * [期貨三大法人買賣 TaiwanFuturesInstitutionalInvestors](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesinstitutionalinvestors)、[選擇權三大法人買賣 TaiwanOptionInstitutionalInvestors](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptioninstitutionalinvestors)：資料區間延伸為 2010-11-29 ~ now

#### 2026-12-26
* **資料校正公告**：以下資料集已修正並重新產製（API 與整日下載檔皆已更新），日期區間與內容請見官網[資料維護紀錄](https://finmindtrade.com/analysis/#/data/data_quality/corrections)。**曾下載或查詢過相關日期資料的使用者請重新取得資料**
    * 逐筆與分 K：[TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period)
* 補上 [TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period) 部分個股的 14:30 盤後定價成交（API 與整日下載檔皆可取得），日期區間請見官網[資料維護紀錄](https://finmindtrade.com/analysis/#/data/data_quality/corrections)，曾下載這些日期的使用者可重新取得

#### 2026-12-24
* [商業使用 Q&A](https://finmind.github.io/CommercialUse/) 新增說明：個人使用、沒有收費、沒有盈利，Sponsor 即可；公司使用（即使不收費，例如在公司網站發表研究或回測結果）視為商業用途，請選 Sponsor Pro；個人有變現（付費內容、販售策略或訊號、付費服務、對外販售的產品等）也請升級 Sponsor Pro

#### 2026-12-22
* [資料品質保證](https://finmind.github.io/DataQuality/) 更新 2026-12 檢測報告：涵蓋 106 個資料集，其中 104 個通過檢測，並與官方公開資料或資料來源原始值逐筆比對；另 2 個（[台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor)、每日個股主力集中度 TaiwanStockBrokerDailyConcentration）為資料補上中：部分早期 ETF、受益證券、存託憑證的分點資料陸續補上
* **資料校正公告**：以下資料集已修正並重新產製（API 與整日下載檔皆已更新），各資料集的日期區間與內容請見官網[資料維護紀錄](https://finmindtrade.com/analysis/#/data/data_quality/corrections)。**曾下載或查詢過相關日期資料的使用者請重新取得資料**
    * 股價：[TaiwanStockPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockprice)、[TaiwanStockPriceAdj](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpriceadj-backersponsor)、[TaiwanStockWeekPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockweekprice-backersponsor)、[TaiwanStockMonthPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockmonthprice-backersponsor)、[TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor)、[TaiwanStockPER](https://finmind.github.io/tutor/TaiwanMarket/Technical/#perpbr-taiwanstockper)、[TaiwanStockMarketValue](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmarketvalue-backersponsor)
    * 逐筆與分 K：[TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period)、[TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfutureskbar-period)、[TaiwanOptionTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiontick-backersponsor)
    * 籌碼：[TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysell)、[TaiwanStockGovernmentBankBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockgovernmentbankbuysell-sponsor)、[TaiwanStockMarginPurchaseShortSale](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockmarginpurchaseshortsale)、[TaiwanDailyShortSaleBalances](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwandailyshortsalebalances)、[TaiwanStockMarginMaintenance](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockmarginmaintenance-sponsor)、[TaiwanTotalExchangeMarginMaintenance](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwantotalexchangemarginmaintenance-backersponsor)、[TaiwanStockShareholding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockshareholding)、[TaiwanStockHoldingSharesPer](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockholdingsharesper-backersponsor)、[TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstockwarranttradingdailyreport-sponsor)、[TaiwanStockActiveETFHolding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etf-taiwanstockactiveetfholding-sponsor)、[TaiwanStockIndustryChainMoneyFlow](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockindustrychainmoneyflow-sponsor)
    * 財報與股利：[TaiwanStockFinancialStatements](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements)、[TaiwanStockBalanceSheet](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)、[TaiwanStockCashFlowsStatement](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement) 各季數值更新為該季財報數值；[TaiwanStockDividend](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdividend)
    * 可轉債：[TaiwanStockConvertibleBondDailyOverview](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebonddailyoverview-backersponsor)、[TaiwanStockConvertibleBondInfo](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondinfo-backersponsor)
* 補上以下資料集原本缺少的資料（API 與整日下載檔皆可取得），日期區間與內容請見官網[資料維護紀錄](https://finmindtrade.com/analysis/#/data/data_quality/corrections)，曾下載這些日期的使用者可重新取得：
    * [TaiwanStockPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockprice)、[TaiwanStockPriceAdj](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpriceadj-backersponsor)、[TaiwanStockWeekPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockweekprice-backersponsor)、[TaiwanStockMonthPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockmonthprice-backersponsor)、[TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor)、[TaiwanStockMarketValue](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmarketvalue-backersponsor)、[TaiwanStockMarketValueWeight](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmarketvalueweight-backersponsor)、[TaiwanStock10Year](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstock10year-backersponsor)、[TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period)、[TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor)、[TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor)、[TaiwanStockBrokerDailyConcentration](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockbrokerdailyconcentration-sponsor)、[TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstockwarranttradingdailyreport-sponsor)、[TaiwanStockMarginPurchaseShortSale](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockmarginpurchaseshortsale)、[TaiwanDailyShortSaleBalances](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwandailyshortsalebalances)、[TaiwanStockShareholding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockshareholding)、[TaiwanOptionOpenInterestLargeTraders](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionopeninterestlargetraders-backersponsor)、[TaiwanStockConvertibleBondDailyOverview](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebonddailyoverview-backersponsor)、[TaiwanStockDividend](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdividend)
    * 財報：[TaiwanStockFinancialStatements](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements)、[TaiwanStockBalanceSheet](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)、[TaiwanStockCashFlowsStatement](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement) 補上 2013 年以後下市公司的歷史財報

#### 2026-12-19
* [服務狀態與可用率 ServiceStatus](https://finmind.github.io/ServiceStatus/) 可用率演算法調整：失敗請求除了 HTTP 5xx，也納入在回應送達前連線就中斷的請求（HTTP 499）；狀態頁近 90 天的數字已用新算法重算

#### 2026-12-14
* [台股即時資訊 taiwan_stock_tick_snapshot](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshot-sponsor) 新增權證即時報價：`data_id` 可帶 6 碼權證代號（例 `030001`、`05170T`），可與個股一起查詢，欄位與個股相同；Sponsor 每 10 秒更新，Sponsor Pro 依成交狀況約 1 ~ 10 秒更新（不帶 data_id 取得全部時不含權證）

#### 2026-12-12
* 新增 [上櫃整體市場三大法人買賣表 TaiwanStockTotalInstitutionalInvestorsTPEx](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktotalinstitutionalinvestorstpex)，資料區間 2007-01-02 ~ now
* 新增 [上櫃整體市場融資融券表 TaiwanStockTotalMarginPurchaseShortSaleTPEx](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktotalmarginpurchaseshortsaletpex)，資料區間 2003-08-01 ~ now
* [台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period)、[期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfutureskbar-period) 新增 `period` 參數，可直接取得 5、10、15、30、60 分 K（由 1 分 K 合成，會員等級與計次同 1 分 K；不帶時與原本相同）

#### 2026-12-11
* [主動式ETF每日持股明細 TaiwanStockActiveETFHolding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etf-taiwanstockactiveetfholding-sponsor)、[主動式ETF每日持股異動（買賣）TaiwanStockActiveETFHoldingChange](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etftaiwanstockactiveetfholdingchange-sponsor) 新增 10 檔主動式ETF：00412A 主動安聯亞半導體、00413A 主動玉山關鍵科技、00415A 主動群益核心50、00416A 主動台新臺灣中小、00418A 主動復華台灣新星、00420A 主動野村亞洲科技、00421A 主動摩根日本鑫收、00422A 主動摩根歐洲鑫收、00423A 主動聯博全球高息、00425A 主動聯博未來龍頭，歷史資料已回補至各檔建倉日

#### 2026-12-09
* **資料校正公告**：[台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor)：以下日期已於 2026-10-27 修正並重新產製（API 與整日下載檔皆已更新），補充 2026-10-23 公告；[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor)、[每日個股主力集中度 TaiwanStockBrokerDailyConcentration](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockbrokerdailyconcentration-sponsor) 同步更新（當日券商分點統計表在這次修正中，只有 2024-05-17、2024-07-15、2024-07-16、2024-09-12、2024-11-18 有變動）。**2026-10-27 以前曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **2021-06-28 ~ 2025-01-09**：2026-10-23 公告之外，另有部分股票的分點明細整檔或部分重複收錄（多集中在 2024-04 ~ 2025-01；例：2753 2021-06-28），重複已移除
    * **2024-09-12、2024-11-18**：部分股票混入隔日的分點資料（例：3062 2024-09-12），已移除
* **補充說明**：[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor) 歷次校正受影響的日期為 2021-06-30 ~ 2024-04-03 每個交易日，以及 2024-05-17、2024-07-15、2024-07-16、2024-09-12、2024-11-18。日期較多是因為 118 檔股票（多為創新板，以及由興櫃轉上市、上櫃的股票）的分點明細重複收錄一次（2026-10-23 公告），2021-06-30 起幾乎每個交易日都有；每天只有部分股票受影響（平均約 47 檔），其他股票的資料沒有變動

#### 2026-12-07
* **資料校正公告**：[台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor)：以下日期的上市分點已更新並重新產製（API 與整日下載檔皆已更新）；[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor)、[每日個股主力集中度 TaiwanStockBrokerDailyConcentration](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockbrokerdailyconcentration-sponsor)、[台股八大行庫買賣表 TaiwanStockGovernmentBankBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockgovernmentbankbuysell-sponsor) 同步更新。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **2022-04-20**：部分上市股票的分點明細更新為當日資料（例：2002、1605），並補上少數股票的分點（例：1702）
    * **2022-03-22 ~ 2022-04-21**：補上受益證券、ETN、存託憑證的分點（例：01002T、020020、9105）

#### 2026-12-04
* 新增[董監事持股餘額明細表 TaiwanStockDirectorShareholding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockdirectorshareholding-backersponsor)，資料來源為公開資訊觀測站（MOPS），資料區間 2013-01 ~ now，每月更新。包含每位董監事的選任時持股、目前持股、設質股數與比例、關係人持股與設質資訊（限 backer、sponsor 會員使用）

#### 2026-12-03
* **資料校正公告**：[外幣對台幣資料表 TaiwanExchangeRate](https://finmind.github.io/tutor/ExchangeRate/#taiwanexchangerate)：全期與銀行牌告逐日比對，以下日期已重新取得（API 已更新）。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **2009-03-11 ~ 2019-12-10** 共 56 個交易日：現金、即期買賣價更新為與牌告一致；其中 CNY 2013-01-02 ~ 2013-02-05 即期買賣價更新為 0（當時牌告未提供人民幣即期報價）
    * **ZAR**：補上 2017-03-24 ~ 2019-12-31 原本缺少的交易日，以及 2012-01-02、2021-08-19、2021-09-17、2021-09-23

#### 2026-12-02
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：部分個股收盤時段無成交時，13:30:00 多出一筆與最後一筆盤中成交相同的重複紀錄，已移除並重新產製（API 與整日下載檔皆已更新），分 K 同步重新計算。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **2020-02-27 ~ 2020-07-14** 共 15 個交易日：02-27、03-06、03-09 ~ 03-13、03-16 ~ 03-20、03-25、04-24、07-14
    * **2022-07-20 ~ 2022-10-18** 每個交易日（例：6021 2022-08-22；為 2026-10-04 同期間校正的補充）
    * **2024-08-06**：6534

#### 2026-11-28
* [台股即時資訊 taiwan_stock_tick_snapshot](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshot-sponsor) Sponsor Pro 會員新增上市櫃盤中零股報價（09:00 ~ 13:30）13 個欄位 `odd_lot_*`：零股最近成交時間、開盤／最高／最低／成交價、漲跌、漲跌幅、累計成交量、最佳一檔委買委賣價量、是否為零股試撮（零股量單位為股；興櫃股票為 null）；13:40 後含盤後零股（成交價、時間、最佳一檔委買委賣價為盤後零股，累計成交量為盤中＋盤後合計）

#### 2026-11-27
* [台股即時資訊 taiwan_stock_tick_snapshot](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshot-sponsor) Sponsor Pro 會員更新頻率提升為每秒一次，並新增上市櫃盤前試撮（08:30 ~ 09:00）與 11 個欄位：昨收價 `yesterday_close`、漲跌停價 `limit_up`、`limit_down`、最佳五檔委買委賣價量 `buy_prices`、`buy_volumes`、`sell_prices`、`sell_volumes`、內外盤成交量 `inside_volume`、`outside_volume`、盤後定價交易成交量 `after_hours_volume`、收盤註記 `is_closed`
* [台股即時資訊 taiwan_stock_tick_snapshot](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshot-sponsor)：依臺灣證券交易所規範，自 2027-02-01 起，台股即時報價 snapshot 每次請求最多 50 檔，且不再支援不帶 data_id 一次取得全部股票，請改為分批帶入 data_id（每次最多 50 檔）。

#### 2026-11-16
* [資料品質保證](https://finmind.github.io/DataQuality/) 報告新增期貨分 K、盤後定價交易、每日個股主力集中度、當日券商分點統計 4 個資料集，共 103 個資料集皆通過檢測，並與官方公開資料或資料來源原始值逐筆比對

#### 2026-11-15
* 新增[資料品質保證](https://finmind.github.io/DataQuality/)章節：公開 2026-11 資料品質檢測報告，100 個資料集皆通過檢測，並與官方公開資料或資料來源原始值逐筆比對；每個資料集附檢測方式與可重現的查詢參數，之後每月更新
* [盤後定價交易 TaiwanStockAfterHoursFixedPriceTrading](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockafterhoursfixedpricetrading) 開放免費會員使用（帶 data_id 查詢；一次拿特定日期所有資料仍限 backer、sponsor 會員）

#### 2026-11-08
* [台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor) 補上 2023-03-13 ~ 2024-04-11 部分原本缺少的興櫃股票逐筆與分 K 資料（例：6906 2023-12-26），以及 2024-04 ~ 2026-07 部分 ETF 與股票掛牌初期的逐筆與分 K 資料（例：00400A 2026-04-09）（API 與整日下載檔皆可取得；2026-10-23 公告的興櫃資料區間當時仍缺這段，現已補齊）

#### 2026-11-05
* [主動式ETF每日持股明細 TaiwanStockActiveETFHolding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etf-taiwanstockactiveetfholding-sponsor) 補上 00985D 主動貝萊德優投等的持股資料，資料區間 2026-03-20 ~ now；另補上 00996A 2026-09-22 ~ 2026-11-04、00400A 2026-10-23 ~ 2026-11-04 原本缺少的日期；[主動式ETF每日持股異動（買賣）TaiwanStockActiveETFHoldingChange](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etftaiwanstockactiveetfholdingchange-sponsor) 同步補上

#### 2026-11-04
* [股價日成交資訊 TaiwanStockPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockprice) 補上 2022-11-28 ~ 2023-03-27 上市部分成交量為 0 或成交極少的股日資料（多為權證，也包含少數個股，例：9931 2022-12-05、1583 2022-12-22）；[台灣還原股價 TaiwanStockPriceAdj](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpriceadj-backersponsor)、[每日漲跌停價 TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor) 同步補上（曾下載這些日期的使用者可重新取得）

#### 2026-11-01
* [台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor) 補上 2022-10 ~ 2022-11 上櫃股票分點資料：2022-10-31 ~ 2022-11-03 缺漏的上櫃股票分點（例：3081 2022-10-31；這 4 天上櫃分點的券商代號大小寫也改為與來源一致，例：116b）、數檔新上櫃股票掛牌初期的分點（例：6843 2022-11-21），以及 2022-10-03 ~ 2022-11-28 少數上櫃股票的部分分點明細（例：8069 2022-11-17）（API 與整日下載檔皆可取得，曾下載這些日期的使用者可重新取得）；[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor)、[每日個股主力集中度 TaiwanStockBrokerDailyConcentration](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockbrokerdailyconcentration-sponsor) 同步更新

#### 2026-10-31
* 依臺灣證券交易所規定，使用[台股即時資訊 taiwan_stock_tick_snapshot](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshot-sponsor) 須先於[會員中心](https://finmindtrade.com/analysis/#/account/user)填寫姓名、電話、地址。2027-01-31 前未填寫者仍可使用，API 回應會附 `profile_notice` 提醒；2027-01-31 起未填寫者將無法使用台股即時資料（回傳 HTTP 403）
* [MCP Server](https://finmind.github.io/tutor/ai/Mcp/#tools) 0.1.1 版：新增 `download_financial_report`，可直接讀[台股財報與年報 PDF](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#pdf-taiwanstockfinancialreportfile-sponsorpro)的目錄、指定頁或含關鍵字的頁面（例如附註裡的營收細分、存貨組成），不需自己寫程式下載（限 sponsorpro 會員）。請更新至最新版（`uvx` 會自動取得新版，Claude Desktop 請重新下載 finmind.mcpb）
* [每日漲跌停價 TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor) 資料源改為交易所公布的漲跌停價（上市 2005-12-19 起、上櫃 2007-04-23 起；更早的日期依當時規則計算，2015-06-01 以前為 7%），歷史資料已全部更新，曾下載過的使用者可重新取得
    * 國內成分的槓桿型、反向型 ETF（如 00631L）有漲跌停價；連結國外標的之 ETF（如 00646、00647L）、新上市櫃掛牌首 5 個交易日為 0（無漲跌幅限制）
    * 新增已下櫃上櫃股票的資料（例：1333 2015-01-05）；尚未上市櫃期間（例：2633 2015 年）為 0

#### 2026-10-24
* 新增 [盤後定價交易 TaiwanStockAfterHoursFixedPriceTrading](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockafterhoursfixedpricetrading)，資料區間 2004-12-24 ~ now
* [MCP Server](https://finmind.github.io/tutor/ai/Mcp/#tools) 0.1.0 版：可存取 FinMind 所有公開資料與 endpoint，新增 `query_endpoint`（當日券商分點統計、權證分點、股票／期貨／選擇權即時快照等）與 `download_storage_object`（整日全市場資料下載到本機，限 sponsorpro 會員）；權限不足時會說明所需方案並提供升級連結。請更新至最新版（`uvx` 會自動取得新版，Claude Desktop 請重新下載 finmind.mcpb）
* [台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor) 新增受益證券的分點資料（例：01010T 京城樂富R1，資料區間 2026-08-24 至今；API 與整日下載檔皆可取得）；[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor) 同步新增
* FinMind Python 套件 [2.1.0](https://finmind.github.io/release/)：升級有資安漏洞的相依套件，`ipython` 最低版本改為 8.10.0；呼叫 FinMind 的程式碼**無需修改**。`pip install -U FinMind` 不會自動升級其他已安裝套件，建議一併升級：`pip install -U FinMind certifi aiohttp urllib3 requests pyarrow numpy`（部分套件的修補版已不支援 Python 3.8、3.9，建議改用 Python 3.10 以上）
* [台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor) 補上 2023-01 上櫃股票分點資料：2023-01-11 上櫃股票分點、2023-01-12 部分上櫃股票（例：8933），以及 01-03、01-04、01-06、01-09、01-12、01-16、01-17、01-30 少數上櫃股票的部分分點明細（例：6104 2023-01-03）（API 與整日下載檔皆可取得，曾下載這些日期的使用者可重新取得）；[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor)、[每日個股主力集中度 TaiwanStockBrokerDailyConcentration](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockbrokerdailyconcentration-sponsor) 同步更新

#### 2026-10-23
* **資料校正公告**：[台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor)：2021-06-30 ~ 2025-09-16（集中在 2024-03 以前）部分股票（多為創新板及興櫃轉上市、上櫃的股票，例：6645 2022-02-16）的分點明細重複收錄一次，分點買賣合計為當日成交量的兩倍，重複已移除並重新產製（API 與整日下載檔皆已更新）；[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor)、[每日個股主力集中度 TaiwanStockBrokerDailyConcentration](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockbrokerdailyconcentration-sponsor) 同步更新。**曾下載或查詢過這段期間資料的使用者請重新取得資料**
* [台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor) 補上 2024-03-12 ~ 2025-09-30 原本缺少的興櫃股票逐筆與分 K 資料（API 與整日下載檔皆可取得；2026-10-19 公告時部分交易日尚未更新，現已全部完成）。補齊後，興櫃股票逐筆與分 K 資料區間為 2018-12-07 至今，僅 2019-02-20 ~ 2019-03-15、2019-05-16、2022-09-23、2022-09-26、2026-01-09 因來源無資料而沒有興櫃資料

#### 2026-10-22
* **資料校正公告**：[股利政策表 TaiwanStockDividend](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdividend)：ETF 收益分配原本同一次除息可能有多列（含金額為 0、日期異常的舊列，例：00850 2023-11-16），已改為每次除息只保留一列；尚未公告金額的除息改為公告後才列入。個股股利不受影響。**曾下載或查詢過 ETF 收益分配資料（2009 ~ 2026）的使用者請重新取得資料**
* [個股三大法人買賣表 TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysell)、[個股三大法人買賣表（寬表）TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysellwide) 新增上市權證的三大法人買賣資料，資料區間 2012-05-02 ~ 2017-11-13（2017-11-14 起原本即包含權證）
* [個股三大法人買賣表 TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysell)、[個股三大法人買賣表（寬表）TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysellwide) 新增上櫃權證的三大法人買賣資料，資料區間 2014-12-01 ~ 2020-12-31（2021-01-04 起原本即包含權證）

#### 2026-10-20
* [現股當日沖銷券差借券費率 TaiwanStockDayTradingBorrowingFeeRate](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockdaytradingborrowingfeerate-backersponsor)：新增**上櫃 (TPEX)** 資料，原本僅涵蓋上市 (TWSE)，現已同時收錄上櫃個股的當沖券差借券費率

#### 2026-10-19
* [台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor) 新增 2018-12-07 ~ 2018-12-28 的個股分 K 資料（API 與整日下載檔皆可取得）
* **資料校正公告**：[台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor)：2022-10-31 ~ 2022-11-29 上市股票分點已校正（API 與整日下載檔皆已更新），其中 2022-10-31 ~ 2022-11-03 缺漏的上市股票分點已補齊，上櫃股票分點仍不完整；[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor) 同步更新。**曾下載或查詢過這段期間資料的使用者請重新取得資料**
* **資料校正公告**：[每日漲跌停價 TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor)：2001-12-04 ~ 2026-10-16 期間共 14,804 筆參考價與漲跌停價原為 0 的資料已補上（連續多日無成交，或前一交易日無收盤行情的股票；例：00643K 2022-06-01、4305 2001-12-04）。**已下載的使用者，請將本地 `reference_price` 為 0 的資料依 `stock_id`、`date` 重新取得**（上市首日等沒有前一日收盤價的情況仍為 0）
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：以下問題已修正並重新產製（API 與整日下載檔皆已更新），分 K 同步重新計算。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **興櫃股票逐筆缺漏**：2024-03-12 ~ 2025-09-30 共 366 個交易日，興櫃股票（含之後轉上市、上櫃的股票，如 2646）的逐筆原本未收錄，已補齊
    * **14:30:00 盤後定價交易**：2026-10-17 公告中尚在處理的 2024-03-12 ~ 2024-08-19（95 個交易日）已完成校正，缺漏的盤後定價成交已補上（上市 54,737 筆、上櫃 24,909 筆）
    * **2025-02-17 ~ 2025-09-30、2026-03-19**：已依來源重新取得整日逐筆，部分紀錄的時間、筆數拆分與 TickType 已校正（每日約 0.5% 以內的紀錄，成交量合計幾乎不變）

#### 2026-10-18
* [台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor) 新增已下市股票的逐筆與分 K 資料，資料區間 2018-12-07 ~ 2024-03-29（API 與整日下載檔皆可取得）
* **資料校正公告**：[每日漲跌停價 TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor)：以下問題已修正，歷史資料已全部重新計算。**曾下載或查詢過的使用者請重新取得資料**
    * **前一交易日無成交**：次日參考價改依交易所規則計算（例：3085 2026-10-13）
    * **興櫃轉上市、上櫃的股票**：轉板前興櫃期間的漲跌停價更正為 0（例：1294 2024-07-09）

#### 2026-10-17
* 新增 [台股財報與年報 PDF TaiwanStockFinancialReportFile](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#pdf-taiwanstockfinancialreportfile-sponsorpro)：提供財務報告書與股東會年報的完整 PDF 檔案，透過 storage_objects 逐檔下載；資料區間財務報告書 2013 年第一季 ~ now、股東會年報 2013 年度 ~ now（只限 sponsorpro 會員使用）
* [現金流量表 TaiwanStockCashFlowsStatement](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement) `type` 新增 `EffectOfExchangeRateChangesOnCashAndCashEquivalents`（匯率變動對現金及約當現金之影響），歷史資料已回補至 2013-03-31
* [當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor) 新增 storage_objects 一次取得整日資料的下載方式（只限 sponsorpro 會員）；歷史資料亦可下載
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：以下問題已修正並重新產製（API 與整日下載檔皆已更新），分 K 同步重新計算。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **14:30:00 盤後定價交易**：2020-03-06 ~ 2026-01-13 共 445 個交易日，依交易所公布的盤後定價成交校正，缺漏的已補上、非實際成交的已移除。**2024-03-12 ~ 2024-08-19 尚在處理中，完成後另行公告**
    * **2026-03-19** 09:43:24 ~ 09:44:14：上市股票缺漏的逐筆成交已補齊
    * **分 K 開盤價、收盤價**：同一秒多筆成交時改依實際成交先後取值，歷史分 K 已全部重新計算
* [台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor) 新增已知缺漏時段（上市股票 2022-03 ~ 2026-03 共五段，來源未提供、無法補齊），詳見資料集頁

#### 2026-10-11
* **資料校正公告**：[綜合損益表 TaiwanStockFinancialStatements](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements) 的 `EPS` 已校正：(1) 2026-03-31、2026-06-30 部分金融保險業缺 `EPS`，已補齊；(2) 公開發行公司自 2025-12-31 起缺 `EPS`，已補齊；(3) 只申報半年報的公司 2013 ~ 2025 年各年 12-31 的 `EPS` 由全年數值更正為下半年數值。**曾下載或查詢過上述資料的使用者請重新取得資料**
* **資料校正公告**：[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor) 透過資料 API 查詢時，現在回傳完整交易時段的分 K（含 14:30 盤後定價與興櫃 13:30 之後），與整日下載檔一致。**如有需要請重新取得資料**

#### 2026-10-10
* **資料校正公告**：[台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor)：2023-01-11 上市股票分點已補齊（API 與整日下載檔皆已更新），上櫃股票分點仍缺；原列為缺失的 2023-01-12 ~ 2023-01-17 經核對資料完整，已自缺失日期移除。**曾下載或查詢過 2023-01-11 資料的使用者請重新取得資料**
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：以下問題已修正並重新產製（API 與整日下載檔皆已更新），分 K 同步重新計算。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **2019-10-01 ~ 2020-02-05**：43 檔·日共 44 筆重複紀錄（同一時間、同一價格、成交量不同，並非實際成交）已移除（例：6147 2019-11-26）
* [台股八大行庫買賣表 TaiwanStockGovernmentBankBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockgovernmentbankbuysell-sponsor) `bank_name` 新增 `八大官股`（八家行庫合計），歷史資料已回補至 2021-06-30

#### 2026-10-09
* [台股八大行庫買賣表 TaiwanStockGovernmentBankBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockgovernmentbankbuysell-sponsor) 資料更新時間提早至星期一至五 18:30（原為 23:30）

#### 2026-10-06
* [台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor)、[台股權證分點資料表 TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstockwarranttradingdailyreport-sponsor) 資料更新時間提早至星期一至五 18:00（原為 21:00、權證 23:00 ~ 01:00），[當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor) 提早至 18:30（原為 21:00）

#### 2026-10-05
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：以下問題已修正並重新產製（API 與整日下載檔皆已更新），分 K 同步重新計算。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **2020-03-24 ~ 2023-03-01**：部分股票同一筆成交被重複補進一次（補進的那筆排在該股資料最後、時間早於前面的資料），共 194 個交易日、1,874 檔·日，已移除
    * **2020-03-02 ~ 2020-04-30**：當日沒有盤後定價成交的上市櫃股票（以 ETF 為主）出現 14:30:00 列（為收盤列或最後一筆盤中成交的複本），共 35 個交易日、653 筆，已移除
    * **2020-03-06、2021-07-27**：14 檔股票在完整的當日逐筆之後，又被附加一段非實際成交的資料（第一筆成交量為負數，價格可能超出當日最高／最低價，如 2939 2021-07-27），已移除，各股成交量回到與交易所一致
    * **2020-03-06**：29 檔股票多出一筆非實際成交的紀錄（多為當日最後一筆，如 0052、2429、4555），已移除
    * **2021-11-15**：2303 一筆價格 68.8、高於當日最高價的錯誤紀錄，已移除

#### 2026-10-04
* 新增 [每日個股主力集中度 TaiwanStockBrokerDailyConcentration](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockbrokerdailyconcentration-sponsor)：統計每支股票當日前 15 大買超券商買超股數總和與前 15 大賣超券商賣超股數總和；資料區間 2021-06-30 ~ now（只限 sponsor 會員使用）
* [鉅額交易日成交資訊 TaiwanStockBlockTrade](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockblocktrade-sponsor) 新增上市「股票組合」鉅額交易，歷史資料已回補至 2005-04-04；同一天同一檔股票、同價同量的多筆鉅額成交現在每筆都會列出，內容相同的多列各代表一筆實際成交
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：以下問題已修正並重新產製（API 與整日下載檔皆已更新），分 K 同步重新計算。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **2025-10-01 ~ 2026-07-15**：部分由興櫃轉上市櫃的股票，當日盤中逐筆被收錄兩份（2025-10 ~ 2026-03 整日下載檔約多出 42 萬筆），已只保留一份；同批股票 14:30:00 與 13:30:00 收盤列相同、並非實際盤後定價成交的紀錄一併移除
    * **2020-02-25 ~ 2020-02-27**：同一筆成交因價格的浮點數表示不同（如 3.47 與 3.4699999999999998）多出一筆，已移除
    * **2019-10-01 ~ 2020-03-20**：部分股票同一筆成交被重複收錄一次（重複的那筆排在該股資料最後），已移除
    * **2022-07-20 ~ 2022-10-18**：以上櫃股票為主，每日約 165 檔多出一筆非實際成交的 13:30:00 收盤列（價格為收盤價、量為當日最後一筆盤中成交的複本），另有少數價格為 0 的 13:30:00 列，已移除
    * **13:33:00 延緩收盤撮合**：2020-03 ~ 2020-04、2022-07 ~ 2022-10 等共 99 個交易日，部分股票同一筆延緩收盤成交出現多份，已只保留一筆
* **資料校正公告**：[每 5 秒指數統計 TaiwanStockEvery5SecondsIndex](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockevery5secondsindex-backersponsor)：以下問題已修正。**曾下載或查詢過以下資料的使用者請重新取得資料**
    * 上櫃化學工業類指數：2007-07-02 ~ 2025-09-12 名稱為 `ChemicalEngineering`，其中 2014-10-01 ~ 2025-09-12 與 `Chemical` 兩個名稱並存（數值相同）；現全期間統一為 `Chemical`，**`ChemicalEngineering` 不再提供，請改用 `Chemical`**
    * **2005-01-03 ~ 2006-12-29** 上櫃各指數：移除 13:31 ~ 13:34 的收盤前凍結值，當日最後一點即為 13:30:00 收盤，與 2007 年以後一致
    * **2005-03-01 ~ 2005-12-30** `NonFinanceNonElectronicsSubIndex`（未含金融電子股指數）：原始資料以 100 倍數值發布，已統一除以 100，與前後交易日可正常銜接

#### 2026-10-01
* [MCP Server](https://finmind.github.io/tutor/ai/Mcp/#install) 新增 Claude Desktop 一鍵安裝：下載 finmind.mcpb 點兩下、貼上 Token 即可使用，不需安裝 Python 或編輯設定檔
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：以下問題已修正並重新產製。**曾下載或查詢過以下日期資料的使用者請重新取得資料**
    * **2019 ~ 2026** 興櫃股票：上市櫃收盤撮合、盤後定價的重複紀錄處理誤套用到興櫃，使 13:30:00、14:30:00 同一秒內相同價量的多筆成交只保留一筆。分 K 共 117 個興櫃股分鐘（13:30、14:30）成交量少算，已重新產製；透過資料 API 查詢興櫃逐筆時，這兩秒的多筆成交會少列，已修正（Sponsor Pro 整日下載檔未受影響）
    * **2019-01-02 ~ 2020-02-05**（242 個交易日）：分 K 缺少興櫃股票與部分 ETN 等商品（每日約 80 ~ 150 檔），已補齊
    * **2019-01 ~ 2020-02**（77 個交易日）：部分上市櫃股票的逐筆含重複紀錄，使逐筆成交量高於官方日成交量，已移除並重新產製逐筆與分 K（API 與整日下載檔皆已更新）

#### 2026-09-30
* [主動式ETF每日持股明細 TaiwanStockActiveETFHolding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etf-taiwanstockactiveetfholding-sponsor)、[主動式ETF每日持股異動（買賣）TaiwanStockActiveETFHoldingChange](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etftaiwanstockactiveetfholdingchange-sponsor) 新增 5 檔主動式ETF：00408A 主動第一金優股息、00409A 主動復華全球50、00410A 主動永豐科技趨勢、00411A 主動統一前沿科技、00987D 主動統一美債量化，歷史資料已回補至各檔建倉日；00411A、00987D 的 2026-09-07 資料來源未提供，無法補齊
* **資料校正公告**：[主動式ETF每日持股異動（買賣）TaiwanStockActiveETFHoldingChange](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etftaiwanstockactiveetfholdingchange-sponsor)：2026-07-27 ~ 2026-07-29 部分 ETF、以及 00400A 的 2026-09-07 ~ 2026-09-08，持股明細更新後異動未同步重算，已更正。更正後原本有異動、現已無異動的成份股會出現 `buy`、`sell` 皆為 0 的列，可直接略過。**曾下載或查詢過這幾天資料的使用者請重新取得資料**

#### 2026-09-29
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：**2021-03-05 ~ 2021-04-14**（27 個交易日）興櫃股票的原始逐筆資料中，每 5 分鐘（xx:x0:00、xx:x5:00）重複出現一筆與前一筆相同的非實際成交紀錄，使逐筆與分 K 成交量偏高，並多出 15:00 之後的分 K，已移除並重新計算分 K（API 與整日下載檔皆已更新）。**曾下載或查詢過這段期間興櫃股票逐筆或分 K 的使用者請重新取得資料**

#### 2026-09-28
* **資料校正公告**：[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：移除 **2023-03-13 ~ 2026-01-22** 期間 `stock_id` 為 `001` 的加權指數分 K，大盤分 K 統一以 `TAIEX` 為準（API 與整日下載檔皆已更新）。**曾使用 `001` 的使用者請改用 `TAIEX`**
* **資料校正公告**：[每 5 秒指數統計 TaiwanStockEvery5SecondsIndex](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockevery5secondsindex-backersponsor)：上櫃各指數 13:30:00 的歷史資料已完成全期間（2005-01-03 起）更正，現在皆為官方收盤指數，與上市指數一致。**曾下載或查詢過上櫃指數的使用者請重新取得資料**
    * 2005-01 ~ 2005-03 有 23 個交易日，原始資料公布的收盤值與日收盤指數相差 0.01，屬來源端的尾數差異

#### 2026-09-26
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)：以 `storage_objects` 下載的整日資料，部分日期同一檔股票的列沒有依時間排序（該股資料後面又接了一段較早的成交），依檔案順序取值會取錯。**2018-12-07 起全部交易日的整日資料已重新產製，曾下載過的使用者請重新取得**
    * 修正後整日資料依 `stock_id`、`Time` 排序；同一時間有多筆成交時，依實際成交先後排列
    * 受影響較明顯的日期如 2020-03-02、2020-03-12、2021-08-03（該日原始資料整天為時間倒序），其餘多為少數個股；資料內容與筆數不變，只調整排列順序

#### 2026-09-25
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)、[台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：部分日期有重複或非實際成交的紀錄，已依證交所、櫃買中心公布的日成交量與盤後定價資料逐檔比對後移除，分 K 同步重新計算。**曾下載或查詢過以下日期的使用者請重新取得資料**
    * **2018-12-07 ~ 2019-09-27**（190 個交易日）：同一筆成交多出一筆毫秒為 `.000` 的重複紀錄，共約 19.8 萬筆，已移除
    * **13:30:00 收盤撮合列重複**：部分日期同一檔股票的收盤撮合出現多筆完全相同的紀錄（例如 2022-07-20 ~ 2022-10-18 的上櫃股票），現在每檔每日只保留一筆
    * **2020-01-02 ~ 2020-04-28**：部分個股有重複收錄的成交，或多出非實際成交的 13:30:00 收盤列、14:30:00 盤後定價列，已移除
    * **2025-06-16**：多數股票多出一筆與 13:30:00 收盤列相同的 14:30:00 紀錄（並非實際的盤後定價成交），已移除
    * 分 K：**2020-03-06**、**2021-07-27** 有少數分 K 成交量為負值；**2020-03-23 ~ 2023-07-13** 部分分 K 的開高低收或最低價為 0。均來自原始資料中的非實際成交紀錄，已排除後重新計算
    * 官方日成交量包含零股與鉅額交易，逐筆量合計略低於官方日成交量屬正常現象
* **資料校正公告**：[每 5 秒指數統計 TaiwanStockEvery5SecondsIndex](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockevery5secondsindex-backersponsor)：
    * 上櫃各指數 13:30:00 原本記錄的是收盤集合競價前最後一個揭示值，已全期間更正為官方收盤指數，與上市指數一致
    * **2026-06-02** 多出 7 條舊制名稱的序列（其中 `CompositAveragePrice`、`IndustryAveragePrice` 整天為 0），已移除
    * **2007-07-02 ~ 2014-01-03** 上櫃航運類的名稱前多一個 Tab 字元，已統一為 `ShippingTransportation`
    * **2005-01-03 ~ 2008-09-18** 部分上市指數同時存在新舊兩個名稱（例如 `TSEWeighted` 與 `TAIEX`、`Electron` 與 `Electronic`，數值相同），已只保留現行名稱；**2005-09-16** 原本只有舊名稱，已改為現行名稱，當日 TAIEX 分 K 一併補齊
    * **2017-05-08** 上櫃各指數的原始資料由 09:00:05 開始，沒有 09:00:00 這一點，無法補齊
* **資料校正公告**：[每5秒委託成交統計 TaiwanStockStatisticsOfOrderBookAndTrade](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockstatisticsoforderbookandtrade)：**2023-08-04** 09:00:00 的累積成交誤為前一交易日的收盤累計值，已更正為 0；**2011-01-21** 整日資料誤為其他日期的資料，已更正。另有部分日期同一時間點存有重複資料，已一併清除
* **資料校正公告**：[股價日成交資訊 TaiwanStockPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockprice)、[台灣還原股價 TaiwanStockPriceAdj](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpriceadj-backersponsor)、[台股週 K 資料表 TaiwanStockWeekPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockweekprice-backersponsor)、[台股月 K 資料表 TaiwanStockMonthPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockmonthprice-backersponsor)：
    * 上櫃股票在 **2015-11-23**、**2020-03-09**、**2020-03-10**、**2020-04-24** 的成交股數、成交金額、成交筆數未計入盤後定價與零股交易，已更正為與其他交易日一致的全日口徑；開高低收與漲跌不受影響
    * 還原股價同步更新；上櫃週 K、月 K（2020-03 ~ 2024-12）已依日成交資料重新計算
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)：**2018-12-07 ~ 2023-03-10** 共 **1,028 個交易日**的 `TickType`（內外盤）標記已全面修正。**曾下載或查詢過這段期間資料的使用者請重新取得資料**
    * 問題：2023-03-13 以前，來源無法判定內外盤的成交被一律標記為 1（外盤），使外盤占比明顯偏高，部分日期高達 0.82，修正後回到 0.50 左右
    * 修正後改用與 2023-03-13 之後一致的判定規則。`TickType` 定義：1＝外盤成交（買方主動）、2＝內盤成交（賣方主動）、0＝無法判定
    * **2021-06-22 以前的日期，約 8% ~ 10% 的成交其 `TickType` 為 0（無法判定）**，因為來源資料本身對這些成交沒有內外盤資訊。若以 `TickType` 分類統計，請將 0 單獨處理，不要併入外盤或內盤
    * 另有約 152 萬筆（佔全區間 0.15%、分布於 187 個交易日）因來源已無法再次提供，保留原始資料與原標記，以免遺失成交紀錄
* **資料校正公告**：[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)：**2018-12-10** 整日資料重複，已重新產製。**曾以該日做過統計的使用者請重新計算**
    * 問題：該日絕大多數個股的每一筆成交都存在完全相同的第二筆，使當日成交量約為實際的兩倍；重新產製後已逐股確認與官方日成交量一致
    * 已就 2018-12-07 ~ 2022-09-30 全區間檢查是否有相同情形，確認僅此一日
* [台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)：資料區間更正為 **2018-12-07 ~ now**（原記為 2019-01-01）；已知缺漏日期補列為 **2018-12-22、2019-02-20、2019-02-21、2019-02-22**，另 **2019-05-16** 僅有少數 ETF 的資料

#### 2026-09-24
* **資料校正公告**：[主動式ETF每日持股明細 TaiwanStockActiveETFHolding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etf-taiwanstockactiveetfholding-sponsor)、[主動式ETF每日持股異動（買賣）TaiwanStockActiveETFHoldingChange](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etftaiwanstockactiveetfholdingchange-sponsor)：**2026-02-11**（春節前最後一個交易日）有 11 檔 ETF 缺持股資料，已補齊。**曾下載或查詢過 2026-02-11、2026-02-23 資料的使用者請重新取得資料**
    * 補齊的 ETF：00980A、00981A、00981D、00982A、00983A、00985A、00988A、00990A、00992A、00994A、00995A
    * 問題：春節前最後一個交易日的持股清單在春節後第一個交易日才公告，間隔超過收錄時的檢查上限，當日持股因此漏收；已修正，往後遇到長假也能正常收錄
    * 持股異動同步重算：2026-02-11 補上當日買賣；2026-02-23 原本是與 2026-02-10 相減，改為與 2026-02-11 相減。2026-02-23 部分成份股會出現 `buy`、`sell` 皆為 0 的列，代表該成份股當日無異動，可直接略過
    * 00981D、00983A、00988A、00990A 的 **2026-02-10** 資料來源本身未提供持股，**此日無法補齊**
* [台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：已知缺漏日期補列為 **2019-02-20、2019-02-21、2019-02-22**（這三天僅有加權指數 TAIEX 分 K，無個股資料），另 **2019-05-16** 個股僅有少數 ETF 的資料；與[台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor) 的缺漏日期一致，來源於這些日期未提供逐筆資料，無法補齊

#### 2026-09-20
* **資料校正公告**：[期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#k-taiwanfutureskbar-sponsor)：2018 年部分交易日逐筆資料缺漏，已依交易所原始資料重建。**以下日期已重新產製並驗證，曾下載或查詢過這些日期的使用者請重新取得資料**
    * 影響日期（共 70 個交易日）：2018-03-23、2018-03-26、2018-03-27、2018-04-03、2018-04-09、2018-04-13、2018-04-16、2018-04-23、2018-04-30、2018-05-02、2018-05-07、2018-05-11、2018-05-14、2018-05-21、2018-05-25、2018-05-28、2018-06-01、2018-06-04、2018-06-11、2018-06-19、2018-06-22、2018-06-25、2018-06-29、2018-07-02、2018-07-09、2018-07-16、2018-07-23、2018-07-30、2018-08-03、2018-08-06、2018-08-07、2018-08-10、2018-08-13、2018-08-17、2018-08-20、2018-08-24、2018-08-27、2018-08-28、2018-09-03、2018-09-07、2018-09-10、2018-09-14、2018-09-17、2018-09-25、2018-09-28、2018-10-01、2018-10-05、2018-10-08、2018-10-11、2018-10-15、2018-10-19、2018-10-22、2018-10-26、2018-10-29、2018-11-02、2018-11-05、2018-11-09、2018-11-12、2018-11-16、2018-11-19、2018-11-23、2018-11-26、2018-11-27、2018-11-30、2018-12-03、2018-12-04、2018-12-07、2018-12-10、2018-12-14、2018-12-17
    * 問題：這些日期有部分成交未收錄，主要集中在週一（週末後第一個交易日）日盤開盤後的前幾秒；以臺股期貨 TX 為例，42 個交易日共缺 29,909 筆
    * 已逐日比對筆數與成交量後上線；2018 全年臺股期貨 TX 逐筆資料亦已與交易所原始資料逐列比對，完全一致
* **資料校正公告**：[個股三大法人買賣表 TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysell)、[個股三大法人買賣表（寬表）TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysellwide)：上櫃 **2017-12-18 ~ 2018-01-12**（19 個交易日）的 `Foreign_Dealer_Self`（外資自營商）有誤，已修正。**曾下載或查詢過這段期間上櫃資料的使用者請重新取得資料**
    * 問題：上櫃當時尚未單獨揭露外資自營商（2018-01-15 起才拆分），但此期間約 380 檔上櫃股票的 `Foreign_Dealer_Self` 被誤植為與 `Foreign_Investor` 相同的數值，加總各法人別時外資會被重複計算
    * 修正後此期間上櫃的 `Foreign_Dealer_Self` 買進／賣出皆為 0；另 2018-01-12 有 7 檔上櫃股票的投信買賣股數一併校正為官方數值
    * 已逐日比對官方公告；上市股票及其他期間不受影響
* **資料校正公告**：**颱風全日停市日**出現與**次一交易日盤後時段**完全相同的重複資料，已全數移除。**曾下載或查詢過這些日期的使用者請重新取得資料**
    * 影響日期：**2023-08-03**、**2024-07-24**、**2024-07-25**、**2024-10-02**、**2024-10-03**、**2024-10-31**、**2026-07-10**
    * 影響資料集：[期貨日成交資訊 TaiwanFuturesDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesdaily)、[選擇權日成交資訊 TaiwanOptionDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiondaily)、[期貨各券商每日交易 TaiwanFuturesDealerTradingVolumeDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesdealertradingvolumedaily)、[選擇權各券商每日交易 TaiwanOptionDealerTradingVolumeDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiondealertradingvolumedaily)
    * 問題：颱風全日停市時，當日已完成的盤後交易時段依規則改歸屬於**次一交易日**；停市日當下寫入的那份資料在歸屬更正後成為殘留，形成與次一交易日盤後列完全相同的重複。正式歸屬日為次一交易日，停市日本身不應有資料
    * [期貨夜盤三大法人買賣 TaiwanFuturesInstitutionalInvestorsAfterHours](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesinstitutionalinvestorsafterhours-backersponsor)：**2022-07-24**（週日）有與 2022-07-25 完全相同的重複資料，一併移除
    * [台股交易日 TaiwanStockTradingDate](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstocktradingdate)：**2026-07-10** 先前誤列為交易日，已更正
    * 逐筆與分 K 資料**不受影響，也不應一併剔除**：這類資料集的 `date` 為日曆時間，停市日 00:00～04:59 是前一交易日夜盤的真實成交
* **資料校正公告**：[期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#k-taiwanfutureskbar-sponsor)：**2024-04-26** 少 3 筆成交，已重新產製並驗證。**曾下載或查詢過該日的使用者請重新取得資料**
    * 問題：臺股期貨 TX 202405 於 **15:07:30** 少 3 筆（價格 20163、數量 2），整日由 127,504 筆補回 **127,507 筆**，與交易所原始資料一致
    * 分K 連帶更正：該日 15:07 這一分鐘的成交量由 490 更正為 **496**，TX 202405 整日成交量 389,496
    * 其餘日期已抽驗逐筆與分K 的成交量對帳，無同類問題

#### 2026-09-19
* [現股當日沖銷券差借券費率 TaiwanStockDayTradingBorrowingFeeRate](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockdaytradingborrowingfeerate-backersponsor)：修復相同股票在同一天只有一筆資料的問題（來源資料同一天同一檔股票會有多筆不同借券股數與費率），現已完整保留所有原始資料列，並回補歷史資料
* [期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#k-taiwanfutureskbar-sponsor) 新增 storage_objects 一次取得整日資料的下載方式（只限 sponsorpro 會員）；歷史資料亦可下載
* [期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[選擇權交易明細 TaiwanOptionTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiontick-backersponsor)、[期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#k-taiwanfutureskbar-sponsor) 查詢須帶 `data_id`；一次取得整日資料請使用 storage_objects 下載方式
* **資料校正公告（補充 2026-09-17）**：[期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#k-taiwanfutureskbar-sponsor)：**2018-02-13** 有與 2026-09-17 公告相同的夜盤重複問題，先前未列入該次修正範圍，現已修正。**此日期已重新產製並驗證，曾下載或查詢過的使用者請重新取得資料**
    * 2018-02-13 為春節前休市日（只含夜盤尾段 00:00～05:00），夜盤歸屬春節後第一個交易日 2018-02-21
    * 已重新逐日檢查 2017-05 ~ 2018-03 全部日期，除上述 43 個日曆日與 2018-02-13 之外，沒有其他日期有此問題

#### 2026-09-17
* **資料校正公告**：[期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#k-taiwanfutureskbar-sponsor)：2017-05 ~ 2018-03 部分夜盤資料重複，已修正。**以下日期已重新產製並驗證，曾下載或查詢過這些日期的使用者請重新取得資料**
    * 影響日期（共 43 個日曆日，皆為只含夜盤尾段 00:00～05:00 的週六及休市日）：2017-05-20、2017-05-27、2017-06-10、2017-06-17、2017-06-24、2017-07-01、2017-07-08、2017-07-15、2017-07-22、2017-07-29、2017-08-05、2017-08-12、2017-08-19、2017-08-26、2017-09-02、2017-09-09、2017-09-16、2017-09-23、2017-10-04、2017-10-07、2017-10-14、2017-10-21、2017-10-28、2017-11-04、2017-11-11、2017-11-18、2017-11-25、2017-12-02、2017-12-09、2017-12-16、2017-12-23、2017-12-30、2018-01-06、2018-01-13、2018-01-20、2018-01-27、2018-02-03、2018-02-10、2018-02-24、2018-02-28、2018-03-03、2018-03-10、2018-03-17
    * 問題：這些日期的每一筆逐筆資料都被重複寫入一份，重複的那份成交時間錯位成 00:HH:MM（例如 01:23:45 變成 00:01:23），全部擠在 00:00～00:04，使該段夜盤成交量變成 2 倍；期貨分K 同日期 00:00～00:04 的成交量也因此偏高
    * 夜盤歸屬下一個交易日，所以實際受影響的是**這些日期之後第一個交易日的夜盤**，例如 2018-02-10 的資料屬於 2018-02-12 的夜盤
    * 已移除重複列，逐日比對筆數與成交量後上線；2018-03-24 之後的日期，以及同期間的一般交易日，都沒有這個問題

#### 2026-09-13
* 新增 [期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#k-taiwanfutureskbar-sponsor): 資料區間 2011-01-03 ~ now
* [期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[選擇權交易明細 TaiwanOptionTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiontick-backersponsor)：歷史資料補齊，**以下日期已重新產製並驗證，曾下載或查詢過這些日期的使用者請重新取得資料**
    * TaiwanFuturesTick **2019-04-19 ~ 2019-05-13**（共 20 個日曆日）：補回 16 個匯率、黃金與海外指數期貨商品（`GDF`、`NZF`、`OAF`、`OBF`、`OCF`、`OJF`、`OKF`、`OOF`、`RHF`、`RTF`、`TGF`、`TJF`、`XAF`、`XBF`、`XEF`、`XJF`）整段缺漏的逐筆資料；同區間其他商品不受影響
    * TaiwanFuturesTick **2014-03-19**：整日逐筆資料（235 個商品）已補齊。此日先前公告為無法補齊，現已取得完整資料並完成驗證，**2026-09-02 該則公告同步更正**
    * TaiwanOptionTick **2019-01-15 ~ 2019-06-28**（共 129 個日曆日、105 個交易日）：此區間先前在資料集說明標示為「缺少部分資料，不完整」，現已補齊完整，該但書同步移除
    * 三段皆逐日、逐商品比對筆數與成交量後才上線

#### 2026-09-06
* **資料校正公告**：以下資料集已完成資料校正並上線；**若您先前曾查詢或下載過相關期別／日期的資料，請重新取得**
    * [資產負債表 TaiwanStockBalanceSheet](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)：**2024-06-30（113 年半年報）**單一期別資料缺漏，已完成回補，該期別涵蓋家數由 1,917 家增為 **2,233 家**（補回 316 家）；已逐季檢查 2014 ~ 2025 各期別，未再發現同規模的缺漏
        * 另有 **25 家**在 2024 上半年仍掛牌並完成申報，但公司後續已下市或終止公開發行，原始來源已不再提供其歷史財報頁面，**此部分無法補齊**
        * 同期間的 [綜合損益表 TaiwanStockFinancialStatements](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements) 與 [現金流量表 TaiwanStockCashFlowsStatement](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement) 資料完整，不受本次問題影響
    * [除權除息結果表 TaiwanStockDividendResult](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdividendresult)：**2026-09-02** 上市 (TWSE) 資料當日一度僅有部分公司，已補齊為當日全部 20 家
        * 原因：當日有除權個股的權值加息值超過 1,000、數值帶千分位符號，導致該日整批資料寫入失敗；解析方式已修正，往後不會再發生

#### 2026-09-02
* **資料校正公告**：[期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[選擇權交易明細 TaiwanOptionTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiontick-backersponsor)：夜盤逐筆資料校正，**以下日期已重新產製並驗證，曾下載或查詢過這些日期的使用者請重新取得資料**
    * TaiwanFuturesTick：**2026-08-14**、**2019-04-19、2019-05-17、2019-06-21、2019-07-01、2019-07-03、2019-07-11**（以上皆補回 15:00～24:00 夜盤）、**2020-02-01**（週六檔移除重複列）
    * TaiwanOptionTick：**2026-08-14**（補回 15:00～24:00 夜盤）
    * 2026-08-14 的原因：每個交易日的夜盤（當天 15:00 起至隔天 05:00）依規則歸屬於**下一個交易日**，資料要到下一個交易日才會完整；但當天的整日檔會在當晚先行產出，再由隔天的例行作業補上夜盤。08-14 那個週末因週六檔案提前產出，例行補產被跳過，週五整日檔便停留在沒有夜盤的版本；由於逾 14 天的歷史日改由整日檔提供查詢，此問題於 08-28 起才顯現。這是單一週末的特殊情況——2017-05 夜盤上線以來的其他交易日已逐日全量比對，均無此問題；產檔邏輯已修正，不再依賴隔日例行作業
    * 2019 年 6 天的原因：當年歷史回補漏掉週五夜盤的前半段，本次已補齊並驗證
    * 2011～2018 逐日檢查：僅 **2014-03-19** 整日逐筆資料缺漏（**2026-09-13 更正：該日資料已取得並補齊，詳見上方公告**）

#### 2026-09-01
* **資料校正公告**：以下資料集經稽核後已完成歷史資料校正並上線；若您先前已下載這些資料，建議重新取得
    * [台灣還原股價 TaiwanStockPriceAdj](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpriceadj-backersponsor)：除權息遇休市順延、減資與除權息併存等情況的還原計算已修正，全歷史重算
    * [個股融資融券表 TaiwanStockMarginPurchaseShortSale](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockmarginpurchaseshortsale)：上櫃 (TPEX) 個股融券買進 / 賣出兩欄先前對調，已修正（融券餘額不受影響）
    * [期貨價差行情表 TaiwanFuturesSpreadTrading](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesspreadtrading-backersponsor)：負價差先前被存成正值，已完成全歷史重建
    * [台股產業鏈資金流向 TaiwanStockIndustryChainMoneyFlow](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockindustrychainmoneyflow-sponsor)：市場口徑固定為上市 + 上櫃 + 興櫃，全歷史重建，數值與先前不同
    * [台股分 K TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)：部分交易日成交量因重複計入而偏高，整日檔已重新產製
    * [期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[選擇權交易明細 TaiwanOptionTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiontick-backersponsor)：2019 ~ 2020 整日檔的 `contract_date` 含空白、部分交易日缺漏，已重產並補齊
    * [台灣股票下市櫃表 TaiwanStockDelisting](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdelisting)：補齊上櫃 (TPEX) 終止上櫃資料
    * [股價日成交資訊 TaiwanStockPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockprice) 等日頻資料集（PER、法人買賣、融資融券、當沖、外資持股）與 [每 5 秒指數統計 TaiwanStockEvery5SecondsIndex](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockevery5secondsindex-backersponsor)：補齊週六補行交易日資料與缺漏的指數

#### 2026-08-20
* [台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor) 新增**加權指數分 K**：`data_id` 帶 `TAIEX` 即可查詢，資料區間 **2005-01-03 ~ now**（比個股分 K 的 2019-01-01 更長），每個交易日 271 筆、涵蓋 09:00 ~ 13:30 每分鐘一筆
    * 指數本身沒有成交量，`volume` 固定為 0；`open` / `high` / `low` / `close` 為該分鐘內的指數值

#### 2026-08-09
* [台股選擇權即時資訊 taiwan_options_snapshot](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwan_options_snapshot-sponsor) 增開臺指選擇權**週五到期**契約：`data_id` 新增 `TXU`、`TXV`、`TXX`、`TXY`、`TXZ`（當月第 1 ~ 5 個星期五到期）。原有的 `TXO`（月選）與 `TX1` ~ `TX5`（週三到期）不受影響
    * 部分代碼在特定月份查無資料屬正常現象（契約尚未掛牌，或該月不存在對應週次，例如某月只有 4 個星期五）
* 新增 [個股融資維持率 TaiwanStockMarginMaintenance](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockmarginmaintenance-sponsor)：資料區間 2001-01-05 ~ now（上櫃自 2007-01-04 起）。提供個股每日融資維持率(%)、融資成本線、融資餘額（張）與計算採用的融資成數；本資料集為**估算指標**（公開資訊未揭露個股層級的融資金額），與其他服務的數字不會一致，詳見文件說明

#### 2026-08-08
* 新增 [資產交換固定收益日成交資訊 TaiwanAssetSwapFixedIncomeDaily](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanassetswapfixedincomedaily-backersponsor)：資產交換（Asset Swap）固定收益端的每日成交統計，欄位含名目本金 `notional_amount`、成交筆數 `number_of_transactions`、最低／最高／平均利率 `rate_lowest`／`rate_highest`／`rate_average`、合約年期 `contract_term_years`；資料區間 2011-05-03 ~ now
* 新增 [資產交換選擇權日成交資訊 TaiwanAssetSwapOptionDaily](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanassetswapoptiondaily-backersponsor)：資產交換選擇權端的每日成交統計，欄位含名目本金 `notional_amount`、成交筆數 `number_of_transactions`、最低／最高／平均權利金 `premium_lowest`／`premium_highest`／`premium_average`、合約年期 `contract_term_years`；資料區間 2011-05-03 ~ now
    * :warning: 這兩個資料集的 `data_id`（`stock_id`）為**可轉債代號**（例 `17172`），不是普通股代號；帶普通股代號（例 `2330`）會查不到資料

#### 2026-08-03
* [服務狀態與可用率 ServiceStatus](https://finmind.github.io/ServiceStatus/) 可用率演算法調整：改以**請求數**計算（可用率 % = 成功請求 ÷ 有效請求 × 100），不再以「未中斷的分鐘數佔比」衡量；24 小時、90 天與當月數字皆為該區間內請求數加總後計算，錯誤比例會等比反映在可用率上
    * 狀態分級門檻同步調整為 **Operational ≥ 99.5%**、**Elevated Error Rates 95%～99.5%**、**Partial Outage 80%～95%**、**Major Outage < 80%**（原 Degraded Performance 更名為 Elevated Error Rates）

#### 2026-07-29
* [期貨價差每筆成交資料 TaiwanFuturesSpreadTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesspreadtick-sponsor) 修正資料缺漏問題。2026-06-12 起的資料已完成校正；2026-06-11 以前的資料存在缺漏、無法補齊，建議研究用途以 2026-06-12 起的資料為準

#### 2026-07-23
* 新增 [可轉債賣回權時程 TaiwanStockConvertibleBondPutProvision](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondputprovision-backersponsor)：每檔可轉債的賣回基準日、賣回金額、賣回收益率，含未來已公告場次；資料區間 2011-06-22 ~ now

#### 2026-07-21
* 新增 [台股產業鏈資金流向 TaiwanStockIndustryChainMoneyFlow](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockindustrychainmoneyflow-sponsor)：資料區間 1992-01-04 ~ now

#### 2026-07-13
* 新增 [主動式ETF每日持股明細 TaiwanStockActiveETFHolding](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etf-taiwanstockactiveetfholding-sponsor)：資料區間 2025-05-05 ~ now
* 新增 [主動式ETF每日持股異動（買賣）TaiwanStockActiveETFHoldingChange](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etftaiwanstockactiveetfholdingchange-sponsor)：資料區間 2025-05-05 ~ now
* 新增 [主動式ETF清單 TaiwanStockActiveETFInfo](https://finmind.github.io/tutor/TaiwanMarket/Chip/#etf-taiwanstockactiveetfinfo)：台灣掛牌主動式 ETF（上市 TWSE + 上櫃 TPEX）清單／基本資料，欄位含 `date`、`stock_id`（ETF 代號）、`stock_name`（ETF 名稱）、`category`（ETF 分類：domestic 國內／foreign 跨國）、`type`（市場別：twse 上市／tpex 上櫃）

#### 2026-07-12
* 新增 [免責聲明與資料授權說明](https://finmind.github.io/Disclaimer/) 頁面：說明 FinMind 之資料來源與授權依據（經政府資料開放平臺取得之資料，依《政府資料開放授權條款》使用）、使用者取得之授權範圍（本服務之使用權，不含對外再散布／轉售／鏡像），以及資料僅供參考等免責事項

#### 2026-07-01
* 新增 [臺指選擇權波動率指數 TaiwanOptionVix](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionvix-backersponsor)：資料區間 2026-03-01 ~ now
* 新增 [可轉換公司債月份分析表 TaiwanStockConvertibleBondMonthlyAnalysis](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondmonthlyanalysis-backersponsor)：資料區間 2026-05-01 ~ now

#### 2026-06-15
* [台股權證標的對照表 TaiwanStockInfoWithWarrantSummary](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockinfowithwarrantsummary-sponsor) 新增**上櫃 (TPEX)** 權證的標的（母股）對照涵蓋（原本僅上市 TWSE）；上櫃權證標的對照歷史回溯至 2011-01-03，可用母股代碼反查其對應權證（含已到期、代碼重用的歷史權證）
* [台股權證分點資料表 TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstockwarranttradingdailyreport-sponsor) 新增 storage_objects 一次取得整日資料的下載方式（只限 sponsorpro 會員）；歷史資料亦可下載

#### 2026-06-13
* 新增 [個股三大法人買賣表（寬表）TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysellwide)：與 `TaiwanStockInstitutionalInvestorsBuySell` 相同資料，改為寬表（橫式），每個交易日一列、各法人別買賣攤平成獨立欄位（外資、外資自營商、投信、自營商及其自行買賣／避險），免自行轉置。欄位涵蓋所有歷史法人別分類，尚未存在的年代該欄為 0（自營商於 2014-12-01 由合併拆為自行買賣／避險、外資自營商於 2018-01-15 起提供）；資料區間 2005-01-01 ~ now
* FinMind Python 套件新增支援 **Python 3.12**（持續支援 Python 3.8–3.11）。本版起套件相依升級為 `pandas>=2.0`、`ta>=0.11`（`numpy`、`pydantic` 維持不變）。
    * 呼叫 FinMind 的程式碼**無需修改**：`DataLoader`、策略 (Strategy)、繪圖等對外介面皆不變。
    * :warning: **升級須知**：安裝／升級會一併將環境中的 `pandas` 升至 2.x、`ta` 升至 0.11。若你**其餘自有程式碼**仍使用 pandas 1.x 在 2.0 已移除的寫法，需自行調整，常見如：`df.append()` → `pd.concat([...])`、`df.to_dict("r")` → `df.to_dict("records")`、`df.iteritems()` → `df.items()`。若暫時無法調整，可先固定安裝舊版 FinMind。

#### 2026-06-09
* 新增 [期貨價差每筆成交資料 TaiwanFuturesSpreadTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesspreadtick-sponsor)（只限 sponsor 會員）：提供期貨價差（近月/遠月）每筆成交，含到期月份、成交時間、價差成交價、成交量、近月價格、遠月價格、是否價差對價差成交；單次請求只提供一天資料，資料自 2026-04-27 起逐交易日累積（暫不含更早歷史回補）

#### 2026-06-05
* [台股分 K TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)、[期貨交易明細 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)、[選擇權交易明細 TaiwanOptionTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiontick-backersponsor) 新增 storage_objects 一次取得整日資料下載方式（只限 sponsorpro 會員）；歷史資料亦可下載

#### 2026-06-03
* 新增 [服務狀態與可用率 ServiceStatus](https://finmind.github.io/ServiceStatus/) 頁面：提供公開即時狀態頁 [status.finmindtrade.com](https://status.finmindtrade.com)，說明 API 可用率 (uptime) 的計算方式與狀態分級（Operational / Degraded Performance / Partial Outage / Major Outage），作為企業方案 SLA 的衡量基準

#### 2026-05-23
* 新增 [台股指數代號對照表 IndexCodes](https://finmind.github.io/tutor/TaiwanMarket/IndexCodes/)：[台股即時資訊 taiwan_stock_tick_snapshot](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshot-sponsor) 的 `data_id` 除 4 碼個股代號外，亦支援 91 個 3 碼指數代號（例 `001` 加權指數、`101` 櫃買加權），完整對照分為大盤 / 產業 / 主題 Smart Beta / 槓桿反向 五組

#### 2026-05-22
* [月營收表 TaiwanStockMonthRevenue](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmonthrevenue) 新增**建立時間** `create_time` 欄位（YYYY-MM-DD）；舊歷史資料為空字串

#### 2026-05-19
* 以下資料集新增**興櫃 (Emerging)** 公司涵蓋（以 `stock_id` 區分上市/上櫃/興櫃，可搭配 `TaiwanStockInfo` 查詢市場別）：
    * [月營收表 TaiwanStockMonthRevenue](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmonthrevenue)
    * [綜合損益表 TaiwanStockFinancialStatements](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements)
    * [資產負債表 TaiwanStockBalanceSheet](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)
    * [現金流量表 TaiwanStockCashFlowsStatement](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement)
    * [個股三大法人買賣表 TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockinstitutionalinvestorsbuysell)

#### 2026-05-06
* [台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/) storage_objects 文件補上 FinMind package 範例 (`taiwan_stock_trading_daily_report(use_object=True)`)

#### 2026-05-05
* [台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/) 新增 storage_objects 一次取得整日資料的下載方式（只限 sponsorpro 會員）

#### 2026-05-02
* 新增「[更新 Token](https://finmind.github.io/update_token/)」功能：可在使用者資訊頁面自主重置 Token，舊 Token 立即失效，無需聯繫客服

#### 2026-04-30
* 新增 [借貸款項擔保品餘額表 TaiwanStockLoanCollateralBalance](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockloancollateralbalance-sponsor)

#### 2026-04-28
* 新增 [鉅額交易日成交資訊 TaiwanStockBlockTrade](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockblocktrade-sponsor)

#### 2026-04-19
* 新增 [現股當日沖銷券差借券費率 TaiwanStockDayTradingBorrowingFeeRate](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockdaytradingborrowingfeerate-backersponsor)

#### 2026-04-17
* 新增 [鉅額交易買賣日報表 TaiwanStockBlockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockblocktradingdailyreport-sponsor)

#### 2026-04-12
* [TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor) 文件補充：0 代表無漲跌幅限制

#### 2026-04-03
* 新增 async 批次查詢範例

#### 2026-03-28
* 更新 [TaiwanStockDispositionSecuritiesPeriod](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockdispositionsecuritiesperiod-backersponsor) 文件，補充 ESB、TWSE 資料

#### 2026-03-26
* 修正股權持股分級表資料區間誤植

#### 2026-03-21
* [Agent Skill](https://finmind.github.io/tutor/ai/AgentSkill/) 新增 Claude Code、Cursor、Windsurf、Gemini 多工具安裝說明與範例截圖
* 更新 [聯絡方式](https://finmind.github.io/Contact/)：Gitter 改為 Facebook 社團與粉絲專頁

#### 2026-03-20
* 新增 [Agent Skill](https://finmind.github.io/tutor/ai/AgentSkill/) 文件，可在 Claude Code 等工具中透過 skill 快速查詢 FinMind 資料

#### 2026-03-10
* 新增 [llms.txt](https://finmind.github.io/llms.txt) 與 [llms-full.txt](https://finmind.github.io/llms-full.txt)，讓 AI 工具更快速理解 FinMind 文件
* 新增 TaiwanStockPriceTick object method 文件
* 首頁新增 LLM / AI 整合區塊

#### 2026-03-06
* 新增 [每日漲跌停價 TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor)

#### 2026-02-22
* 更新期貨及選擇權即時資訊文件，補充支援代碼及空值取得全部說明

#### 2026-02-07
* 新增 [期貨價差行情表 TaiwanFuturesSpreadTrading](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesspreadtrading-backersponsor)

#### 2026-02-01
* 新增 [期貨最後結算價 TaiwanFuturesFinalSettlementPrice](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesfinalsettlementprice-backersponsor)
* 新增 [選擇權最後結算價 TaiwanOptionFinalSettlementPrice](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionfinalsettlementprice-backersponsor)

#### 2026-01-31
* [TaiwanStockSuspended](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstocksuspended-backersponsor)、[TaiwanStockDayTradingSuspension](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockdaytradingsuspension-backersponsor) 新增 FinMind package 範例

#### 2026-01-24
* 新增 [台股暫停交易公告 TaiwanStockSuspended](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstocksuspended-backersponsor)
* 新增 [暫停先賣後買當沖預告表 TaiwanStockDayTradingSuspension](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockdaytradingsuspension-backersponsor)

#### 2026-01-23
* 文件新增英文翻譯

#### 2026-01-22
* 更新 taiwan_options_snapshot 文件

#### 2026-01-18
* 移除 API URL query 中的 token 參數，改由 header 傳遞

#### 2026-01-04
* 移除 `login` 函式，登入僅支援 `login_by_token`

#### 2025-12-15
* 強化 tick data async 使用文件

#### 2025-10-06
* 新增 [股利政策表 TaiwanStockDividend](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdividend)

#### 2025-09-21
* [每 5 秒指數統計 TaiwanStockEvery5SecondsIndex](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockevery5secondsindex-backersponsor) 新增 kind 參數

#### 2025-09-11
* FinMind package 新增 async 批次查詢功能

#### 2025-08-31
* 新增 [台灣股票變更面額恢復買賣參考價格 TaiwanStockParValueChange](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockparvaluechange)

#### 2025-08-13
* 新增暫停先賣後買標記、修正期貨、選擇權三大法人文件

#### 2025-07-20
* 新增 [台股權證標的對照表 TaiwanStockInfoWithWarrantSummary](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockinfowithwarrantsummary-sponsor)
* 新增 [台股交易日 TaiwanStockTradingDate](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstocktradingdate)
* 新增 [台股分割後參考價 TaiwanStockSplitPrice](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstocksplitprice)

#### 2025-05-25
* [台股分點資料表 TaiwanStockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstocktradingdailyreport-sponsor) 新增 FinMind package 範例
* [台股權證分點資料表 TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Chip/#query-by-taiwanstockwarranttradingdailyreport-sponsor) 新增 FinMind package 範例

#### 2025-05-11
* 新增 [美國股價分 K 資料表 USStockPriceMinute](https://finmind.github.io/tutor/UnitedStatesMarket/Technical/#k-usstockpriceminute-backersponsor)
* [個體公司所屬產業鏈 TaiwanStockIndustryChain](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwanstockindustrychain-backersponsor) 新增 FinMind package 範例

#### 2025-05-10
* 新增 [每 5 秒指數統計 TaiwanStockEvery5SecondsIndex](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockevery5secondsindex-backersponsor)
* API 驗證方式調整，token 改由 header `Authorization: Bearer <token>` 傳遞

#### 2025-04-06
* 新增 [個體公司所屬產業鏈 TaiwanStockIndustryChain](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwanstockindustrychain-backersponsor)

#### 2025-02-09
* 新增 [公布處置有價證券表 TaiwanStockDispositionSecuritiesPeriod](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockdispositionsecuritiesperiod-backersponsor)

#### 2025-01-05
* TaiwanStockConvertibleBond、CnnFearGreedIndex、Futures/OptionOpenInterestLargeTraders、Futures/OptionInstitutionalInvestorsAfterHours、TaiwanStockHoldingSharesPer 開放 backer 會員使用

#### 2024-12-23
* FinMind package 新增 async 批次查詢功能

#### 2024-12-07
* [TaiwanBusinessIndicator](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwanbusinessindicator-backersponsor)、[CnnFearGreedIndex](https://finmind.github.io/tutor/Others/#cnnfeargreedindex-backersponsor) 補上資料區間說明

#### 2024-12-01
* 新增 [台灣每月景氣對策信號表 TaiwanBusinessIndicator](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwanbusinessindicator-backersponsor)

#### 2024-11-17
* 新增 [台股市值比重表 TaiwanStockMarketValueWeight](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmarketvalueweight-backersponsor)

#### 2024-10-12
* 新增 [期貨大額交易人未沖銷部位 TaiwanFuturesOpenInterestLargeTraders](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesopeninterestlargetraders-backersponsor)
* 新增 [選擇權大額交易人未沖銷部位 TaiwanOptionOpenInterestLargeTraders](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionopeninterestlargetraders-backersponsor)
* 新增 [期貨夜盤三大法人買賣 TaiwanFuturesInstitutionalInvestorsAfterHours](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesinstitutionalinvestorsafterhours-backersponsor)
* 新增 [選擇權夜盤三大法人買賣 TaiwanOptionInstitutionalInvestorsAfterHours](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptioninstitutionalinvestorsafterhours-backersponsor)

#### 2024-09-28
* 新增 [API 使用量查詢](https://finmind.github.io/api_usage_count/)，可透過 package 查看 api_usage、api_usage_limit

#### 2024-09-26
* [TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor) 新增 securities_trader_id、end_date 參數

#### 2024-08-25
* 新增 [當日券商分點統計表 TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocktradingdailyreportsecidagg-sponsor)

#### 2024-07-14
* 新增 [台股週 K 資料表 TaiwanStockWeekPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockweekprice-backersponsor)
* 新增 [台股月 K 資料表 TaiwanStockMonthPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockmonthprice-backersponsor)

#### 2024-05-28
* 新增 [台灣大盤融資維持率 TaiwanTotalExchangeMarginMaintenance](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwantotalexchangemarginmaintenance-backersponsor)

#### 2024-05-19
* 新增 [證券商資訊表 TaiwanSecuritiesTraderInfo](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwansecuritiestraderinfo) FinMind package 範例
* 新增 [減資恢復買賣參考價格 TaiwanStockCapitalReductionReferencePrice](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcapitalreductionreferenceprice) 資料區間說明

#### 2024-05-08
* 移除匯率資料源

#### 2024-04-18
* 新增 [暫停融券賣出表(融券回補日) TaiwanStockMarginShortSaleSuspension](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstockmarginshortsalesuspension)

#### 2024-04-01
* [可轉債](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/) 系列資料集新增 FinMind package 範例

#### 2024-03-24
* 新增可轉債系列資料集：
    * [可轉債總覽 TaiwanStockConvertibleBondInfo](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondinfo-backersponsor)
    * [可轉債日成交資訊 TaiwanStockConvertibleBondDaily](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebonddaily-backersponsor)
    * [可轉債三大法人日交易資訊 TaiwanStockConvertibleBondInstitutionalInvestors](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondinstitutionalinvestors-backersponsor)
    * [可轉債每日總覽資訊 TaiwanStockConvertibleBondDailyOverview](https://finmind.github.io/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebonddailyoverview-backersponsor)

#### 2024-03-19
* 新增 [台灣股票下市櫃表 TaiwanStockDelisting](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdelisting)

#### 2024-01-27
* 全市場資料集補上欄位 schema 說明文件

#### 2021-10-06
* release FinMind package 1.5.3，處理 connect error 問題
* 增加 FinMind package 文件

#### 2021-08-01
* 由於資料源問題，移除即時報價

#### 2021-05-23
* 新增 [信用額度總量管制餘額表 TaiwanDailyShortSaleBalances](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwandailyshortsalebalances)

#### 2021-03-18
* 新增[當日沖銷交易標的及成交量值 TaiwanStockDayTrading](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockdaytrading)。


#### 2021-02-22
* 新增 `streaming_all_data` 參數，可拿取即時資料(tick)，開盤到當下所有 data。

#### 2021-01-26
* 新增[CnnFearGreedIndex 恐懼與貪婪指數](https://finmind.github.io/tutor/Others/#cnnfeargreedindex-backersponsor)
* 註冊會員突破500人。

#### 2021-01-25
* [web](https://finmindtrade.com/) 正式上線，包含策略分析、回測功能，分析全市場股票勝率，降低生存者偏差。
* 開始下一階段 web 開發。


#### 2021-01-18
* 新增[期貨、選擇權三大法人買賣](https://finmind.github.io/tutor/TaiwanMarket/Derivative/)
* 新增[期貨、選擇權各券商日交易資訊](https://finmind.github.io/tutor/TaiwanMarket/Derivative/)
* web 回測、策略分析功能，預計近期上線。可針對特定策略，分析全市場股票勝率，降低生存者偏差。
* api v4 上線，可一次拿取特定日期，所有股價、三大法人、融資券等資訊，方便使用者進行每日更新時，只需要發少量 request。

#### 2020-12-25
* 資料已全部轉移到時間序列資料庫，針對 tick data，回應速度提升 10 倍以上。
* [web data 下載](https://finmindtrade.com/analysis/#/data/document)
* [FinMind 回測 package 說明文件](https://finmind.github.io/tutor/analysis/Backtesting/)，正在優化中。

#### 2020-10-06
* 預計改用時間序列資料庫，增加 api 效率。
* 進行回測功能開發。
* web 開發 data 下載功能，由於大多數人，使用 excel 進行金融分析，因此開發 web 下載 excel data 功能。

#### 2020-05-06
* 新增 [借券成交明細 SecuritiesLending](https://finmind.github.io/tutor/TaiwanMarket/Chip/#taiwanstocksecuritieslending)
* 新增 [每5秒委託成交統計 StockStatisticsOfOrderBookAndTrade](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockstatisticsoforderbookandtrade)


#### 2020-05-01
* 新增 [台股期貨 daily data](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesdaily)
* 新增 [台股選擇權 daily data](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiondaily)

#### 2020-04-24
* 新增 台股即時最佳五檔
* 新增 [台股期貨即時報價](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwanfutopttickinfo)

#### 2020-04-15
* 新增 document
* 新增 [台股即時股價](https://finmind.github.io/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshot-sponsor)
* 新增 [美國債券殖利率](https://finmind.github.io/tutor/Macroeconomy/#governmentbondsyield)
* 新增 [台灣個股PER、PBR資料表 TaiwanStockPER](https://finmind.github.io/tutor/TaiwanMarket/Technical/#perpbr-taiwanstockper)


#### 2019-10-23
* 新增 TotalMarginPurchaseShortSale 當天總體融資融券買賣
* 新增 TaiwanStockNews 台股相關新聞

#### 2019-10-10
* 新增 TaiwanFutures 台股期貨交易明細
* 新增 TaiwanOption 台股選擇權交易明細


#### FinMind 1.0.80 (2019-07-15)
* 重大更新，過去是直接連 DataBase，目前改走 api 方式，未來舊版 package 將會失效，無法直接連 DataBase。請更新到最新版本，或是直接走 api。


#### FinMind 1.0.70 (2019-06-23)
* add [api](https://github.com/linsamtw/FinMind/blob/master/api_demo.py)
* add function `Mind.MoveAverage`, <br>
e.g :

		Mind.MoveAverage(_2330.StockPrice,days = 5,variable = 'close')

* add function `Mind.RSV`, <br>
e.g :

		Mind.RSV(_2330.StockPrice,days = 5)

* add function `Mind.BIAS`, <br>
e.g :

		Mind.BIAS(_2330.StockPrice,days = 5)

  ----------------------
#### FinMind 1.0.60 (2019-05-24)
* New data `TaiwanStockMonthRevenue`

		from FinMind.Data import Load
		TaiwanStockMonthRevenue = Load.FinData(
			dataset = 'TaiwanStockMonthRevenue',
			select = '2330',
			date = '2018-01-01')
* Market index:
	* TSEC weighted index ( Taiwan weighted index ) : stock_id - `^TWII`
	* SP500 : stock_id - `^GSPC`
	* Dow Jones Industrial Average : stock_id - `^DJI`

  ----------------------
#### FinMind 1.0.57 (2019-04-28)
* Change taiwan stock id, delete TWO and TW. ( eg. 2330.TW -> 2330 )

#### FinMind 1.0.54 (2019-04-13)
* Optimize speeds of loading TaiwanStockPrice, USStockPrice
* Add [DataSource](https://github.com/linsamtw/FinMind/blob/master/Data/DataSource.md)

#### FinMind 1.0.53 (2019-04-07)
##### Fix FinMind.Data.Load
* optimize speeds of loading data , ex :

		from FinMind.Data import Load
		import datetime

		TaiwanStockInfo = Load.FinData(dataset = 'TaiwanStockInfo')
		s = datetime.datetime.now()
		TaiwanStockFinancialStatements = Load.FinData(dataset = 'FinancialStatements',select = list(TaiwanStockInfo['stock_id']),date = '2018-12-01')
		t = datetime.datetime.now() - s
		print(t)
		0:00:01.861724

#### FinMind 1.0.52 (2019-04-06)
##### New Data
* `BalanceSheet` ( Taiwan 資產負債表 )
* `TaiwanStockHoldingSharesPer ` ( Taiwan 股權分散表 )
* `Shareholding` ( Taiwan 個股外資持股 )
* `RawMaterialFuturesPrices ` ( 美國原物料期貨 )
#### New Function
* `transpose(data)`
* [demp2.py](https://github.com/linsamtw/FinMind/blob/master/demo2.py)

#### 2018/8/5
1. 央行利率 100% ( 13 Countrys, Contains G8 )

          FED Federal Reserve System 美國
          ECB European Central Bank 歐洲
          BOE Bank of England 英國
          SNB Swiss National Bank 瑞士
          RBA Reserve Bank of Australia 澳洲
          BOC Bank of Canada 加拿大
          RBNZ Reserve Bank of New Zealand 紐西蘭
          BOJ Bank of Japan 日本
          CBR The Central Bank of the Russian Federation 俄羅斯
          RBI Reserve Bank of India 印度
          PBOC People's Bank of China  中國
          BCB Banco Central do Brasil 巴西
2. Gold Price 100%
3. Government bond ->>>  https://data.oecd.org/interest/long-term-interest-rates.htm
4. 期貨 ->>> https://www.investing.com/commodities/energies
5. S&P 500指數，並爬取該 500 家股票股價 ->>>

#### 2018/7/5
1. 國際油價 讀取範例 Load data example. (100%)
3. 各國匯率  ( 53 Countrys, Contains G8 )  (100%)

#### 2018/7/2 未來爬蟲順序
2. 央行利率 from https://tradingeconomics.com/search.aspx?q=Interest%20Rate
4. Inflation (通貨膨脹) monthly from https://tradingeconomics.com/russia/inflation-cpi
5. Consumer Price Index (CPI) monthly from https://tradingeconomics.com/russia/consumer-price-index-cpi
6. Output Gap monthly from https://tradingeconomics.com/russia/gdp-deflator
8. S&P 500 from yahoo finance
9. 黃金價格 from https://www.gold.org/data/gold-price




