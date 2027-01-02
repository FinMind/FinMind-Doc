#### 2027-01-03
* Added [Taiwan Interest Rate TaiwanInterestRate](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#taiwan-interest-rate-taiwaninterestrate), data range 1987-05-31 ~ now (time deposits from 2001-01-31), covering 9 types of bank time deposit and money market rates

#### 2027-01-02
* Added [Futures Underlying Price and Basis TaiwanFuturesBasis](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-underlying-price-and-basis-taiwanfuturesbasis-available-only-to-backer-sponsor-members), data range 1999-01-05 ~ now

#### 2027-01-01
* The [FinMind website](https://finmindtrade.com/en/) is now available in three languages: Traditional Chinese, English and [Japanese](https://finmindtrade.com/ja/). You can switch languages at the top right of the page. The English and Japanese pricing pages also show approximate US dollar prices; payments are charged in New Taiwan Dollars (NT$)
* [Futures Daily Trading Information TaiwanFuturesDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-daily-trading-information-taiwanfuturesdaily) and [Options Daily Trading Information TaiwanOptionDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-daily-trading-information-taiwanoptiondaily) now have 2 new columns: last best bid price `best_bid` and last best ask price `best_ask`, data range: futures 1999-04-23 ~ now, options 2001-12-24 ~ now
* [Futures Daily Trading Information TaiwanFuturesDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-daily-trading-information-taiwanfuturesdaily) now includes spread contracts for 2017-10-31 ~ 2017-12-29; if you downloaded these dates, you can fetch them again

#### 2026-12-31
* **Data correction notice**: the datasets below have been fixed and regenerated (both the API and whole-day download files are updated); see the [data maintenance log](https://finmindtrade.com/analysis/#/data/data_quality/corrections) on the FinMind website for the date ranges and details. **If you downloaded or queried data for the affected dates, please fetch it again**
    * Tick and minute K: [TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period)

#### 2026-12-30
* **Data correction notice**: the datasets below have been fixed and regenerated (the API has been updated); see the [data maintenance log](https://finmindtrade.com/analysis/#/data/data_quality/corrections) on the FinMind website for the date ranges and details. **If you downloaded or queried data for the affected dates, please fetch it again**
    * US stocks: [USStockPrice](https://finmind.github.io/en/tutor/UnitedStatesMarket/Technical/#us-stock-price-table-usstockprice) (`^VIX`)

#### 2026-12-29
* Added [Futures Block Trading Daily Report TaiwanFuturesBlockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-block-trading-daily-report-taiwanfuturesblocktradingdailyreport-available-only-to-backer-sponsor-members) and [Options Block Trading Daily Report TaiwanOptionBlockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-block-trading-daily-report-taiwanoptionblocktradingdailyreport-available-only-to-backer-sponsor-members), data range 2026-12-24 ~ now, with buy and sell volume by futures dealer for each contract and price
* [Taiwan Stock Delisting Table TaiwanStockDelisting](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-delisting-table-taiwanstockdelisting) now has 4 new columns: market `market`, delisting reason `reason` (TPEx delistings only), transfer date `transfer_date`, and delisting date source `date_source`

#### 2026-12-28
* Added [Taiwan Gold Spot Daily Price TaiwanGoldSpotPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#taiwan-gold-spot-daily-price-taiwangoldspotprice), data range 2015-01-05 ~ now, with daily highest, lowest and average prices (TWD per mace), trading volume (mace) and number of trades for AU9901 (Bank of Taiwan gold) and AU9902 (First Bank gold)
* Historical data has been added for the datasets below (available via the API); see the [data maintenance log](https://finmindtrade.com/analysis/#/data/data_quality/corrections) on the FinMind website for the date ranges and details. If you downloaded these dates before, you can fetch them again:
    * [Balance Sheet TaiwanStockBalanceSheet](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#balance-sheet-taiwanstockbalancesheet): data range extended to 1989-03-31 ~ now (main items of the pre-IFRS statements for 2011 and earlier)
    * [Monthly Revenue Table TaiwanStockMonthRevenue](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#monthly-revenue-table-taiwanstockmonthrevenue): monthly revenue of companies delisted since 2013 added up to their delisting
    * [Institutional Investors Buy/Sell TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-taiwanstockinstitutionalinvestorsbuysell), [Institutional Investors Buy/Sell (Wide) TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-wide-taiwanstockinstitutionalinvestorsbuysellwide): TWSE-listed stocks 2005-01-03 ~ 2012-05-01 added
    * [Futures Final Settlement Price TaiwanFuturesFinalSettlementPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-final-settlement-price-taiwanfuturesfinalsettlementprice-available-only-to-backer-sponsor-members): single stock futures 2010-01 ~ 2013-02, currency futures (from 2015-08-19) and interest rate futures CPF and GBF added; `futures_type` adds the values `fx` and `interest_rate`
    * [Futures Top Three Institutional Investors Trading TaiwanFuturesInstitutionalInvestors](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-top-three-institutional-investors-trading-taiwanfuturesinstitutionalinvestors), [Options Top Three Institutional Investors Trading TaiwanOptionInstitutionalInvestors](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-top-three-institutional-investors-trading-taiwanoptioninstitutionalinvestors): data range extended to 2010-11-29 ~ now

#### 2026-12-26
* **Data correction notice**: the datasets below have been fixed and regenerated (both the API and whole-day download files are updated); see the [data maintenance log](https://finmindtrade.com/analysis/#/data/data_quality/corrections) on the FinMind website for the date ranges and details. **If you downloaded or queried data for the affected dates, please fetch it again**
    * Tick and minute K: [TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period)
* 14:30 after-hours fixed-price trades for some stocks have been filled in for [TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members) and [TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period) (available via both the API and whole-day download files); see the [data maintenance log](https://finmindtrade.com/analysis/#/data/data_quality/corrections) on the FinMind website for the date ranges. If you downloaded these dates before, you can fetch them again

#### 2026-12-24
* [Commercial Use Q&A](https://finmind.github.io/en/CommercialUse/) adds a new question: personal use with no fees and no profit only needs Sponsor; use by a company counts as commercial use and requires Sponsor Pro, even without fees (e.g. publishing research or backtest results on a company website); individuals who monetize (paid content, selling strategies or signals, paid services, products sold to others, etc.) also need to upgrade to Sponsor Pro

#### 2026-12-22
* The [Data Quality Assurance](https://finmind.github.io/en/DataQuality/) report is updated for 2026-12: it covers 106 datasets, 104 of which passed the checks and were compared record by record with official public data or original source values. The other 2 (the broker branch trading report TaiwanStockTradingDailyReport and the daily stock broker concentration TaiwanStockBrokerDailyConcentration) are marked as data being added: early broker branch data for some ETFs, beneficiary securities and depositary receipts is being added
* **Data correction notice**: the datasets below have been fixed and regenerated (both the API and whole-day download files are updated); see the [data maintenance log](https://finmindtrade.com/analysis/#/data/data_quality/corrections) on the FinMind website for the date ranges and details of each dataset. **If you downloaded or queried data for the affected dates, please fetch it again**
    * Stock prices: [TaiwanStockPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-stock-price-information-taiwanstockprice), [TaiwanStockPriceAdj](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-adjusted-stock-price-table-taiwanstockpriceadj-available-only-to-backer-sponsor-members), [TaiwanStockWeekPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-weekly-k-table-taiwanstockweekprice-available-only-to-backer-sponsor-members), [TaiwanStockMonthPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-monthly-k-table-taiwanstockmonthprice-available-only-to-backer-sponsor-members), [TaiwanStockPriceLimit](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-price-limit-taiwanstockpricelimit-available-only-to-backer-sponsor-members), [TaiwanStockPER](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#individual-stock-per-pbr-table-taiwanstockper), [TaiwanStockMarketValue](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-market-value-table-taiwanstockmarketvalue-available-only-to-backer-sponsor-members)
    * Tick and minute K: [TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period), [TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#taiwanfutureskbar-period), [TaiwanOptionTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-trading-detail-table-taiwanoptiontick-available-only-to-backer-sponsor-members)
    * Chips: [TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-taiwanstockinstitutionalinvestorsbuysell), [TaiwanStockGovernmentBankBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-government-bank-buysell-taiwanstockgovernmentbankbuysell-only-available-for-sponsor-members), [TaiwanStockMarginPurchaseShortSale](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#individual-stock-margin-purchase-short-sale-taiwanstockmarginpurchaseshortsale), [TaiwanDailyShortSaleBalances](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#credit-limit-daily-short-sale-balances-taiwandailyshortsalebalances), [TaiwanStockMarginMaintenance](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#individual-stock-margin-maintenance-taiwanstockmarginmaintenance-only-available-for-sponsor-members), [TaiwanTotalExchangeMarginMaintenance](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-total-exchange-margin-maintenance-taiwantotalexchangemarginmaintenance-only-available-for-backer-sponsor-members), [TaiwanStockShareholding](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#foreign-investor-shareholding-taiwanstockshareholding), [TaiwanStockHoldingSharesPer](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#shareholders-holding-shares-distribution-taiwanstockholdingsharesper-only-available-for-backer-sponsor-members), [TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-warrant-trading-daily-report-by-branch-query-by-stock_id-taiwanstockwarranttradingdailyreport-only-available-for-sponsor-members), [TaiwanStockActiveETFHolding](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-taiwanstockactiveetfholding-only-available-for-sponsor-members), [TaiwanStockIndustryChainMoneyFlow](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#industry-chain-money-flow-taiwanstockindustrychainmoneyflow-only-available-for-sponsor-members)
    * Financial statements and dividends: [TaiwanStockFinancialStatements](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#income-statement-taiwanstockfinancialstatements), [TaiwanStockBalanceSheet](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#balance-sheet-taiwanstockbalancesheet), [TaiwanStockCashFlowsStatement](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#cash-flows-statement-taiwanstockcashflowsstatement) now match each quarter's own financial report; [TaiwanStockDividend](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#dividend-policy-table-taiwanstockdividend)
    * Convertible bonds: [TaiwanStockConvertibleBondDailyOverview](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-daily-overview-taiwanstockconvertiblebonddailyoverview-only-available-to-backersponsor-members), [TaiwanStockConvertibleBondInfo](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-overview-taiwanstockconvertiblebondinfo-only-available-to-backersponsor-members)
* Previously missing data has been filled in for the datasets below (available via both the API and whole-day download files); see the [data maintenance log](https://finmindtrade.com/analysis/#/data/data_quality/corrections) on the FinMind website for the date ranges and details. If you downloaded these dates before, you can fetch them again:
    * [TaiwanStockPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-stock-price-information-taiwanstockprice), [TaiwanStockPriceAdj](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-adjusted-stock-price-table-taiwanstockpriceadj-available-only-to-backer-sponsor-members), [TaiwanStockWeekPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-weekly-k-table-taiwanstockweekprice-available-only-to-backer-sponsor-members), [TaiwanStockMonthPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-monthly-k-table-taiwanstockmonthprice-available-only-to-backer-sponsor-members), [TaiwanStockPriceLimit](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-price-limit-taiwanstockpricelimit-available-only-to-backer-sponsor-members), [TaiwanStockMarketValue](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-market-value-table-taiwanstockmarketvalue-available-only-to-backer-sponsor-members), [TaiwanStockMarketValueWeight](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-market-value-weight-table-taiwanstockmarketvalueweight-available-only-to-backer-sponsor-members), [TaiwanStock10Year](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-individual-stock-10-year-line-table-taiwanstock10year-available-only-to-backer-sponsor-members), [TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period), [TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members), [TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members), [TaiwanStockBrokerDailyConcentration](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-stock-broker-concentration-taiwanstockbrokerdailyconcentration-only-available-for-sponsor-members), [TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-warrant-trading-daily-report-by-branch-query-by-stock_id-taiwanstockwarranttradingdailyreport-only-available-for-sponsor-members), [TaiwanStockMarginPurchaseShortSale](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#individual-stock-margin-purchase-short-sale-taiwanstockmarginpurchaseshortsale), [TaiwanDailyShortSaleBalances](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#credit-limit-daily-short-sale-balances-taiwandailyshortsalebalances), [TaiwanStockShareholding](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#foreign-investor-shareholding-taiwanstockshareholding), [TaiwanOptionOpenInterestLargeTraders](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-open-interest-of-large-traders-taiwanoptionopeninterestlargetraders-available-only-to-backer-sponsor-members), [TaiwanStockConvertibleBondDailyOverview](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-daily-overview-taiwanstockconvertiblebonddailyoverview-only-available-to-backersponsor-members), [TaiwanStockDividend](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#dividend-policy-table-taiwanstockdividend)
    * Financial statements: [TaiwanStockFinancialStatements](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#income-statement-taiwanstockfinancialstatements), [TaiwanStockBalanceSheet](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#balance-sheet-taiwanstockbalancesheet), [TaiwanStockCashFlowsStatement](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#cash-flows-statement-taiwanstockcashflowsstatement) now include historical financial reports of companies delisted since 2013

#### 2026-12-19
* [Service Status & Uptime](https://finmind.github.io/en/ServiceStatus/) uptime calculation updated: in addition to HTTP 5xx responses, connections closed before a response was delivered (HTTP 499) now count as failed requests. The past 90 days on the status page have been recalculated

#### 2026-12-14
* [Taiwan Stock Real-Time Information taiwan_stock_tick_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members) now supports warrants: `data_id` accepts 6-character warrant codes (e.g. `030001`, `05170T`) and can be mixed with stocks in one request, with the same fields as stocks; updated every 10 seconds for Sponsor, and about every 1 ~ 10 seconds depending on trading activity for Sponsor Pro (requests without data_id return all stocks, excluding warrants)

#### 2026-12-12
* Added [TPEx Total Market Institutional Investors Buy/Sell TaiwanStockTotalInstitutionalInvestorsTPEx](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#tpex-total-market-institutional-investors-buysell-taiwanstocktotalinstitutionalinvestorstpex): data range 2007-01-02 ~ now
* Added [Taiwan OTC (TPEx) Total Market Margin Purchase / Short Sale TaiwanStockTotalMarginPurchaseShortSaleTPEx](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-otc-tpex-total-market-margin-purchase-short-sale-taiwanstocktotalmarginpurchaseshortsaletpex), data range 2003-08-01 ~ now
* [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwanstockkbar-period), [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#taiwanfutureskbar-period) now support the `period` parameter for 5, 10, 15, 30 and 60-minute K bars (built from the 1-minute K, with the same membership tier and request counting as the 1-minute K; unchanged when omitted)

#### 2026-12-11
* [Active ETF Daily Holding TaiwanStockActiveETFHolding](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-taiwanstockactiveetfholding-only-available-for-sponsor-members), [Active ETF Daily Holding Change TaiwanStockActiveETFHoldingChange](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-change-taiwanstockactiveetfholdingchange-only-available-for-sponsor-members) now cover 10 more active ETFs: 00412A, 00413A, 00415A, 00416A, 00418A, 00420A, 00421A, 00422A, 00423A and 00425A, with historical data backfilled from each ETF's inception

#### 2026-12-09
* **Data correction notice**: [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members): the dates below were fixed and regenerated on 2026-10-27 (both the API and whole-day download files are updated), supplementing the 2026-10-23 notice; [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) and [Daily Stock Broker Concentration TaiwanStockBrokerDailyConcentration](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-stock-broker-concentration-taiwanstockbrokerdailyconcentration-only-available-for-sponsor-members) are updated accordingly (in this correction, Daily Securities Trader Branch Aggregate Statistics changed only on 2024-05-17, 2024-07-15, 2024-07-16, 2024-09-12 and 2024-11-18). **If you downloaded or queried data for the dates below before 2026-10-27, please fetch it again**
    * **2021-06-28 ~ 2025-01-09**: beyond the 2026-10-23 notice, the branch records of some other stocks were recorded twice, in full or in part (mostly 2024-04 ~ 2025-01; e.g. 2753 on 2021-06-28); duplicates have been removed
    * **2024-09-12, 2024-11-18**: some stocks contained branch records from the next trading day (e.g. 3062 on 2024-09-12); these have been removed
* **Supplementary note**: for [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members), the dates affected by the corrections so far are every trading day from 2021-06-30 to 2024-04-03, plus 2024-05-17, 2024-07-15, 2024-07-16, 2024-09-12 and 2024-11-18. The range is long because the branch records of 118 stocks (mostly Taiwan Innovation Board stocks and stocks moved from the emerging market to TWSE or TPEx) were recorded twice (see the 2026-10-23 notice), on almost every trading day from 2021-06-30; on each day only some stocks are affected (about 47 on average), and data for all other stocks is unchanged

#### 2026-12-07
* **Data correction notice**: [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members): TWSE-listed branch data for the dates below has been updated and regenerated (both the API and whole-day download files are updated). [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members), [Daily Stock Broker Concentration TaiwanStockBrokerDailyConcentration](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-stock-broker-concentration-taiwanstockbrokerdailyconcentration-only-available-for-sponsor-members) and [Taiwan Stock Government Bank Buy/Sell TaiwanStockGovernmentBankBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-government-bank-buysell-taiwanstockgovernmentbankbuysell-only-available-for-sponsor-members) are updated accordingly. **If you downloaded or queried data for the dates below, please fetch it again**
    * **2022-04-20**: branch records of some TWSE-listed stocks now show that day's data (e.g. 2002, 1605), and branch data for a few stocks has been filled in (e.g. 1702)
    * **2022-03-22 ~ 2022-04-21**: fills in branch data for REITs (beneficiary securities), ETNs and depositary receipts (e.g. 01002T, 020020, 9105)

#### 2026-12-03
* **Data correction notice**: [Foreign Currency to TWD Exchange Rate Table TaiwanExchangeRate](https://finmind.github.io/en/tutor/ExchangeRate/#foreign-currency-to-twd-exchange-rate-table-taiwanexchangerate): after a day-by-day comparison of the full history against the bank's posted rates, the dates below have been re-fetched (the API is updated). **If you downloaded or queried data for the dates below, please fetch it again**
    * **2009-03-11 ~ 2019-12-10**, 56 trading days: cash and spot buy/sell rates now match the posted rates; for CNY on 2013-01-02 ~ 2013-02-05 the spot buy/sell rates are now 0 (no CNY spot rate was posted at the time)
    * **ZAR**: fills in previously missing trading days for 2017-03-24 ~ 2019-12-31, plus 2012-01-02, 2021-08-19, 2021-09-17 and 2021-09-23

#### 2026-12-02
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): when some stocks had no trade in the closing session, an extra 13:30:00 record duplicating the last intraday trade appeared; it has been removed and the data regenerated (both the API and whole-day download files are updated), and the minute K was recalculated. **If you downloaded or queried data for the dates below, please fetch it again**
    * **2020-02-27 ~ 2020-07-14**, 15 trading days: 02-27, 03-06, 03-09 ~ 03-13, 03-16 ~ 03-20, 03-25, 04-24, 07-14
    * **2022-07-20 ~ 2022-10-18**, every trading day (e.g. 6021 on 2022-08-22; supplements the correction for the same period announced on 2026-10-04)
    * **2024-08-06**: 6534

#### 2026-11-28
* [Taiwan Stock Real-Time Information taiwan_stock_tick_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members): Sponsor Pro members now receive intraday odd-lot quotes for TWSE / TPEx stocks (09:00 ~ 13:30) in 13 `odd_lot_*` fields: odd-lot last trade time, open / high / low / last price, price change, price change (%), cumulative volume, best bid / ask price and volume, and odd-lot trial matching flag (odd-lot volumes are in shares; null for emerging-market stocks); from 13:40 the values include after-hours odd-lot trading (last price, time and best bid/ask become after-hours values; total volume is intraday + after-hours)

#### 2026-11-27
* [Taiwan Stock Real-Time Information taiwan_stock_tick_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members): for Sponsor Pro members, updates now arrive every second, with pre-market trial matching for TWSE / TPEx stocks (08:30 ~ 09:00) and 11 additional fields: previous close `yesterday_close`, limit-up / limit-down prices `limit_up`, `limit_down`, best 5 bid / ask prices and volumes `buy_prices`, `buy_volumes`, `sell_prices`, `sell_volumes`, inside / outside volume `inside_volume`, `outside_volume`, after-hours fixed-price trading volume `after_hours_volume`, and market close flag `is_closed`
* [Taiwan Stock Real-Time Information taiwan_stock_tick_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members): In accordance with Taiwan Stock Exchange (TWSE) regulations, starting 2027-02-01, the Taiwan stock real-time snapshot accepts at most 50 stocks per request, and fetching all stocks at once without data_id will no longer be supported. Please pass data_id in batches of up to 50.

#### 2026-11-16
* The [Data Quality Assurance](https://finmind.github.io/en/DataQuality/) report adds 4 datasets: futures minute K bars, after-hours fixed-price trading, daily stock broker concentration, and daily securities trader branch aggregate statistics. All 103 datasets passed the checks and were compared record by record with official public data or original source values.

#### 2026-11-15
* New [Data Quality Assurance](https://finmind.github.io/en/DataQuality/) section: the 2026-11 data quality report is now public. All 100 datasets passed the checks and were compared record by record with official public data or original source values; each dataset lists the checks performed and reproducible query parameters. The report will be updated monthly.
* [Taiwan Stock After-Hours Fixed-Price Trading TaiwanStockAfterHoursFixedPriceTrading](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-after-hours-fixed-price-trading-taiwanstockafterhoursfixedpricetrading) is now available to free members (query with data_id; fetching all stocks for a specific date remains limited to backer and sponsor members).

#### 2026-11-08
* [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members) fill in some previously missing tick and minute K data for emerging-market stocks for 2023-03-13 ~ 2024-04-11 (e.g. 6906 on 2023-12-26), as well as tick and minute K data for the first trading days of some newly listed ETFs and stocks for 2024-04 ~ 2026-07 (e.g. 00400A on 2026-04-09) (available via both the API and whole-day download files; this period was still incomplete when the emerging-market data range was announced on 2026-10-23, and is now complete)

#### 2026-11-05
* [Active ETF Daily Holding TaiwanStockActiveETFHolding](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-taiwanstockactiveetfholding-only-available-for-sponsor-members) adds holdings for 00985D, data range 2026-03-20 ~ now, and fills previously missing dates for 00996A (2026-09-22 ~ 2026-11-04) and 00400A (2026-10-23 ~ 2026-11-04). [Active ETF Daily Holding Change TaiwanStockActiveETFHoldingChange](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-change-taiwanstockactiveetfholdingchange-only-available-for-sponsor-members) is updated accordingly

#### 2026-11-04
* [Daily Stock Price TaiwanStockPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-stock-price-information-taiwanstockprice) adds TWSE-listed stock-day records with zero or very low trading volume for 2022-11-28 ~ 2023-03-27 (mostly warrants, plus a few stocks, e.g. 9931 on 2022-12-05, 1583 on 2022-12-22). [Taiwan Adjusted Stock Price TaiwanStockPriceAdj](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-adjusted-stock-price-table-taiwanstockpriceadj-available-only-to-backer-sponsor-members) and [Daily Price Limit TaiwanStockPriceLimit](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-price-limit-taiwanstockpricelimit-available-only-to-backer-sponsor-members) are updated accordingly (if you downloaded these dates before, you can fetch them again)

#### 2026-11-01
* [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members) adds TPEx-listed branch data for 2022-10 ~ 2022-11: TPEx-listed branch data missing on 2022-10-31 ~ 2022-11-03 (e.g. 3081 on 2022-10-31; on these 4 days, the letter case of TPEx-listed branch IDs now matches the source, e.g. 116b), branch data for the first trading days of a few newly listed TPEx stocks (e.g. 6843 on 2022-11-21), and some branch records for a few TPEx-listed stocks between 2022-10-03 and 2022-11-28 (e.g. 8069 on 2022-11-17) (available via both the API and whole-day download files; if you downloaded these dates before, you can fetch them again). [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) and [Daily Stock Broker Concentration TaiwanStockBrokerDailyConcentration](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-stock-broker-concentration-taiwanstockbrokerdailyconcentration-only-available-for-sponsor-members) are updated accordingly

#### 2026-10-31
* Under Taiwan Stock Exchange regulations, using [Taiwan Stock Real-Time Information taiwan_stock_tick_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members) now requires filling in your name, phone number, and address in the [Member Center](https://finmindtrade.com/analysis/#/account/user). Before 2027-01-31, users who have not filled it in can still use the data, with a `profile_notice` reminder in API responses; from 2027-01-31, they will no longer be able to use Taiwan stock real-time data (HTTP 403)
* [MCP Server](https://finmind.github.io/en/tutor/ai/Mcp/#tools) version 0.1.1: new tool `download_financial_report` reads the table of contents, specific pages, or pages containing a keyword in [Taiwan stock financial report and annual report PDFs](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-financial-report-and-annual-report-pdf-taiwanstockfinancialreportfile-available-only-to-sponsorpro-members) (e.g. revenue breakdowns or inventory composition in the notes), with no download code needed (sponsorpro members only). Please update to the latest version (`uvx` picks it up automatically; Claude Desktop users should download finmind.mcpb again)
* [Daily Price Limit TaiwanStockPriceLimit](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-price-limit-taiwanstockpricelimit-available-only-to-backer-sponsor-members) now uses the price limits published by the exchanges as its data source (TWSE from 2005-12-19, TPEx from 2007-04-23; earlier dates are calculated using the rules in effect at the time, 7% before 2015-06-01). All historical data has been updated; if you downloaded this data before, you can fetch it again
    * Leveraged and inverse ETFs tracking domestic underlyings (e.g. 00631L) have price limits; ETFs tracking foreign underlyings (e.g. 00646, 00647L) and newly listed stocks during their first 5 trading days are 0 (no price limit)
    * Added data for delisted TPEx stocks (e.g. 1333 on 2015-01-05); periods before listing (e.g. 2633 in 2015) are 0

#### 2026-10-24
* Added [Taiwan Stock After-Hours Fixed-Price Trading TaiwanStockAfterHoursFixedPriceTrading](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-after-hours-fixed-price-trading-taiwanstockafterhoursfixedpricetrading): data range 2004-12-24 ~ now
* [MCP Server](https://finmind.github.io/en/tutor/ai/Mcp/#tools) version 0.1.0: access to all public FinMind data and endpoints, with new tools `query_endpoint` (daily branch aggregate statistics, warrant branch reports, real-time stock / futures / options snapshots, etc.) and `download_storage_object` (whole-day, market-wide data downloaded to your machine, sponsorpro members only); when a query exceeds your plan, the tool explains which plan is required and links to the upgrade page. Please update to the latest version (`uvx` picks it up automatically; Claude Desktop users should download finmind.mcpb again)
* [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members) adds branch data for REITs (beneficiary securities; e.g. 01010T 京城樂富R1, covering 2026-08-24 to present; available via both the API and whole-day download files); [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) is updated accordingly
* FinMind Python package [2.1.0](https://finmind.github.io/en/release/): upgrades dependencies with known security vulnerabilities, and the minimum `ipython` version is now 8.10.0; code that calls FinMind **needs no changes**. `pip install -U FinMind` does not upgrade other packages already installed, so upgrade them together: `pip install -U FinMind certifi aiohttp urllib3 requests pyarrow numpy` (patched releases of some packages no longer support Python 3.8 / 3.9; Python 3.10 or later is recommended)
* [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members) adds TPEx-listed branch data for 2023-01: TPEx-listed stocks on 2023-01-11, some TPEx-listed stocks on 2023-01-12 (e.g. 8933), and some branch records for a few TPEx-listed stocks on 01-03, 01-04, 01-06, 01-09, 01-12, 01-16, 01-17 and 01-30 (e.g. 6104 on 2023-01-03) (available via both the API and whole-day download files; if you downloaded these dates before, you can fetch them again). [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) and [Daily Stock Broker Concentration TaiwanStockBrokerDailyConcentration](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-stock-broker-concentration-taiwanstockbrokerdailyconcentration-only-available-for-sponsor-members) are updated accordingly

#### 2026-10-23
* **Data correction notice**: [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members): from 2021-06-30 to 2025-09-16 (mostly before 2024-03), the branch records of some stocks (mainly Innovation Board stocks and stocks transferred from the Emerging market, e.g. 6645 on 2022-02-16) were recorded twice, so branch buy/sell totals were double the daily volume; duplicates have been removed and the data regenerated (API and daily download files are both updated). [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) and [Daily Stock Broker Concentration TaiwanStockBrokerDailyConcentration](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-stock-broker-concentration-taiwanstockbrokerdailyconcentration-only-available-for-sponsor-members) are updated accordingly. **If you downloaded or queried data for this period, please fetch it again**
* [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members) fill in the previously missing tick and minute K data for emerging-market stocks for 2024-03-12 ~ 2025-09-30 (available via both the API and whole-day download files; some trading days were not yet updated at the time of the 2026-10-19 notice, and all are now complete). Emerging-market stock tick and minute K data now cover 2018-12-07 to the present, except 2019-02-20 ~ 2019-03-15, 2019-05-16, 2022-09-23, 2022-09-26 and 2026-01-09, for which the source has no emerging-market data

#### 2026-10-22
* **Data correction notice**: [Dividend Policy Table TaiwanStockDividend](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#dividend-policy-table-taiwanstockdividend): ETF income distributions could previously have several records for the same ex-dividend date (including stale records with a 0 amount or invalid dates, e.g. 00850 on 2023-11-16); each distribution now has exactly one record, and distributions whose amount has not yet been announced are listed only after the announcement. Individual stock dividends are not affected. **If you downloaded or queried ETF income distribution data (2009 ~ 2026), please fetch it again**
* [Institutional Investors Buy/Sell TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-taiwanstockinstitutionalinvestorsbuysell), [Institutional Investors Buy/Sell (Wide) TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-wide-taiwanstockinstitutionalinvestorsbuysellwide) add institutional investors' buy/sell data for TWSE-listed warrants, data range 2012-05-02 ~ 2017-11-13 (warrants were already included from 2017-11-14)
* [Institutional Investors Buy/Sell TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-taiwanstockinstitutionalinvestorsbuysell), [Institutional Investors Buy/Sell (Wide) TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-wide-taiwanstockinstitutionalinvestorsbuysellwide) add institutional investors' buy/sell data for TPEx-listed warrants, data range 2014-12-01 ~ 2020-12-31 (warrants were already included from 2021-01-04)

#### 2026-10-20
* [Day Trading Short-Selling Borrowing Fee Rate TaiwanStockDayTradingBorrowingFeeRate](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwanstockdaytradingborrowingfeerate-backersponsor): added **OTC (TPEX)** data — previously only TWSE-listed stocks were covered; OTC stocks' day-trading borrowing fee rates are now included as well

#### 2026-10-19
* [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members) adds individual-stock minute K data for 2018-12-07 ~ 2018-12-28 (available via both the API and whole-day download files)
* **Data correction notice**: [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members): branch data for TWSE-listed stocks from 2022-10-31 to 2022-11-29 has been corrected (both the API and whole-day download files are updated); missing TWSE-listed branch data on 2022-10-31 ~ 2022-11-03 has been filled in, while TPEx-listed branch data on those days is still incomplete. [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) has been updated accordingly. **If you downloaded or queried data for this period, please fetch it again**
* **Data correction notice**: [Daily Price Limit TaiwanStockPriceLimit](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-price-limit-taiwanstockpricelimit-available-only-to-backer-sponsor-members): 14,804 records between 2001-12-04 and 2026-10-16 whose reference price and price limits were 0 have been filled in (stocks with no trades for several consecutive days, or with no closing quote on the previous trading day; e.g. 00643K on 2022-06-01, 4305 on 2001-12-04). **If you have downloaded this data, please fetch again the local records whose `reference_price` is 0, by `stock_id` and `date`** (days with no previous close, such as a listing day, remain 0)
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): the following issues have been corrected and the data regenerated (both the API and whole-day download files are updated); the minute K has been recalculated accordingly. **If you downloaded or queried data for the dates below, please fetch it again**
    * **Missing ticks of emerging-market stocks**: on 366 trading days from 2024-03-12 to 2025-09-30, ticks of emerging-market stocks (including stocks that later moved to TWSE or TPEx, e.g. 2646) were not included; they have been filled in
    * **14:30:00 after-hours fixed-price trades**: 2024-03-12 ~ 2024-08-19 (95 trading days), noted as still being processed in the 2026-10-17 notice, has been corrected; missing after-hours fixed-price trades have been added (54,737 TWSE and 24,909 TPEx records)
    * **2025-02-17 ~ 2025-09-30, 2026-03-19**: whole-day ticks have been fetched again from the source; the time, the split into records and the TickType of some records have been corrected (under about 0.5% of records per day; daily total volume is almost unchanged)

#### 2026-10-18
* [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members) add tick and minute K data of delisted stocks, covering 2018-12-07 ~ 2024-03-29 (available via both the API and whole-day download files)
* **Data correction notice**: [Daily Price Limit TaiwanStockPriceLimit](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-price-limit-taiwanstockpricelimit-available-only-to-backer-sponsor-members): the following issues have been corrected and all historical data has been recalculated. **If you downloaded or queried this data before, please fetch it again**
    * **No trade on the previous trading day**: the next day's reference price is now calculated per the exchange rule (e.g. 3085 on 2026-10-13)
    * **Stocks that moved from the emerging market to TWSE/TPEx**: price limits during the emerging-market period before the transfer have been corrected to 0 (e.g. 1294 on 2024-07-09)

#### 2026-10-17
* Added [Taiwan Stock Financial Report and Annual Report PDF TaiwanStockFinancialReportFile](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-financial-report-and-annual-report-pdf-taiwanstockfinancialreportfile-available-only-to-sponsorpro-members): full PDF files of financial reports and annual shareholders' meeting reports, downloaded one file at a time via storage_objects; data range: financial reports from 2013 Q1 ~ now, annual reports from fiscal year 2013 ~ now (sponsorpro members only)
* [Cash Flows Statement TaiwanStockCashFlowsStatement](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#cash-flows-statement-taiwanstockcashflowsstatement) `type` adds `EffectOfExchangeRateChangesOnCashAndCashEquivalents` (effect of exchange rate changes on cash and cash equivalents); historical data has been backfilled to 2013-03-31
* [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) now supports storage_objects whole-day bulk download (sponsorpro members only); historical data is also available for download
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): the following issues have been corrected and the data regenerated (both the API and whole-day download files are updated); the minute K has been recalculated accordingly. **If you downloaded or queried data for the dates below, please fetch it again**
    * **14:30:00 after-hours fixed-price trades**: 445 trading days from 2020-03-06 to 2026-01-13 have been corrected against the after-hours fixed-price trades published by the exchanges; missing trades have been added and records that were not actual trades removed. **2024-03-12 ~ 2024-08-19 is still being processed and will be announced separately when completed**
    * **2026-03-19** 09:43:24 ~ 09:44:14: missing ticks of TWSE-listed stocks have been filled in
    * **Minute K open and close**: when several trades share the same second, they are now taken in actual trade order; all historical minute K have been recalculated
* [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members) add known gap periods (five periods of TWSE-listed stocks in 2022-03 ~ 2026-03, not available from the source and cannot be filled in); see the dataset page

#### 2026-10-11
* **Data correction notice**: `EPS` in [Income Statement TaiwanStockFinancialStatements](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#income-statement-taiwanstockfinancialstatements) has been corrected: (1) missing `EPS` of some financial and insurance companies for 2026-03-31 and 2026-06-30 has been filled in; (2) missing `EPS` of public companies from 2025-12-31 onward has been filled in; (3) for companies that file only semiannual reports, `EPS` for 12-31 of each year from 2013 to 2025 has been corrected from the full-year figure to the second-half figure. **If you downloaded or queried the data above before, please fetch it again**
* **Data correction notice**: [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members) queried through the data API now returns minute K for the full trading session (including the 14:30 after-hours bar and emerging-market bars after 13:30), consistent with the whole-day download files. **If needed, please fetch the data again**

#### 2026-10-10
* **Data correction notice**: [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members): branch data for TWSE-listed stocks on 2023-01-11 has been filled in (both the API and whole-day download files are updated); data for TPEx-listed stocks on that day is still missing. 2023-01-12 ~ 2023-01-17, previously listed as missing, have been verified as complete and removed from the missing dates. **If you downloaded or queried data for 2023-01-11, please fetch it again**
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): the following issue has been corrected and the data regenerated (both the API and whole-day download files are updated); the minute K has been recalculated accordingly. **If you downloaded or queried data for the dates below, please fetch it again**
    * **2019-10-01 ~ 2020-02-05**: 44 duplicate records on 43 stock-days (same time and price, different volume, not actual trades) have been removed (e.g. 6147 on 2019-11-26)
* [Taiwan Stock Government Bank Buy/Sell TaiwanStockGovernmentBankBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-government-bank-buysell-taiwanstockgovernmentbankbuysell-only-available-for-sponsor-members): `bank_name` adds `八大官股` (total of the eight banks); historical data has been backfilled to 2021-06-30

#### 2026-10-09
* [Taiwan Stock Government Bank Buy/Sell TaiwanStockGovernmentBankBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-government-bank-buysell-taiwanstockgovernmentbankbuysell-only-available-for-sponsor-members): data update time moved earlier to Monday to Friday 18:30 (previously 23:30)

#### 2026-10-06
* [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members) and [Taiwan Stock Warrant Trading Daily Report by Branch TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-warrant-trading-daily-report-by-branch-query-by-stock_id-taiwanstockwarranttradingdailyreport-only-available-for-sponsor-members): data update time moved earlier to Monday to Friday 18:00 (previously 21:00, warrants 23:00 ~ 01:00); [Daily Securities Trader Branch Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) moved earlier to 18:30 (previously 21:00)

#### 2026-10-05
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): the following issues have been corrected and the data regenerated (both the API and whole-day download files are updated); the minute K has been recalculated accordingly. **If you downloaded or queried data for the dates below, please fetch it again**
    * **2020-03-24 ~ 2023-03-01**: some trades were inserted a second time (the inserted copy placed at the end of the stock's rows, with a time earlier than the preceding rows), on 194 trading days and 1,874 stock-days; removed
    * **2020-03-02 ~ 2020-04-30**: TWSE/TPEx stocks (mostly ETFs) with no after-hours fixed-price trade on the day had a 14:30:00 record (a copy of the closing row or the last intraday trade), 653 records on 35 trading days; removed
    * **2020-03-06, 2021-07-27**: for 14 stocks, a block of non-trade records was appended after the complete intraday ticks (the first one with a negative volume, prices possibly outside the day's high/low, e.g. 2939 on 2021-07-27); removed, and the volume of each stock now matches the exchange
    * **2020-03-06**: 29 stocks had one extra non-trade record (mostly the last record of the day, e.g. 0052, 2429, 4555); removed
    * **2021-11-15**: an erroneous 2303 record with price 68.8, above the day's high; removed

#### 2026-10-04
* Added [Daily Stock Broker Concentration TaiwanStockBrokerDailyConcentration](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-stock-broker-concentration-taiwanstockbrokerdailyconcentration-only-available-for-sponsor-members): for each stock and each day, the total net buy volume of the top 15 net-buying brokers and the total net sell volume of the top 15 net-selling brokers; data range 2021-06-30 ~ now (only available for sponsor members)
* [Block Trade Daily Transactions TaiwanStockBlockTrade](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#block-trade-daily-transactions-taiwanstockblocktrade-only-available-for-sponsor-members) now includes TWSE "stock portfolio" block trades, with historical data backfilled to 2005-04-04; multiple block trades of the same stock on the same day with the same price and volume are now each listed, so identical rows each represent an actual trade
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): the following issues have been corrected and the data regenerated (both the API and whole-day download files are updated); the minute K has been recalculated accordingly. **If you downloaded or queried data for the dates below, please fetch it again**
    * **2025-10-01 ~ 2026-07-15**: for some stocks that moved from the emerging market to TWSE/TPEx, the intraday ticks of a day were recorded twice (about 420,000 extra records in the 2025-10 ~ 2026-03 whole-day files); only one copy is now kept. 14:30:00 records of the same stocks that duplicated the 13:30:00 closing row (not actual after-hours fixed-price trades) were removed as well
    * **2020-02-25 ~ 2020-02-27**: the same trade appeared twice because of different floating-point representations of the price (e.g. 3.47 and 3.4699999999999998); removed
    * **2019-10-01 ~ 2020-03-20**: some trades were recorded twice (the duplicate placed at the end of the stock's rows); removed
    * **2022-07-20 ~ 2022-10-18**: mainly TPEx stocks, about 165 per day had an extra non-trade 13:30:00 closing row (price equal to the close, volume copied from the last intraday trade), plus a few 13:30:00 rows with price 0; removed
    * **13:33:00 delayed-close trades**: on 99 trading days, including 2020-03 ~ 2020-04 and 2022-07 ~ 2022-10, the same delayed-close trade of some stocks appeared multiple times; only one is now kept
* **Data correction notice**: [Index Statistics Every 5 Seconds TaiwanStockEvery5SecondsIndex](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#index-statistics-every-5-seconds-taiwanstockevery5secondsindex-available-only-to-backer-sponsor-members): the following issues have been corrected. **If you downloaded or queried the data below, please fetch it again**
    * TPEx chemical industry index: named `ChemicalEngineering` from 2007-07-02 to 2025-09-12, and from 2014-10-01 to 2025-09-12 it coexisted with `Chemical` (identical values). It is now `Chemical` for the full history; **`ChemicalEngineering` is no longer provided, please use `Chemical`**
    * **2005-01-03 ~ 2006-12-29** TPEx indices: the frozen pre-close values at 13:31 ~ 13:34 were removed, so the last point of each day is the 13:30:00 close, consistent with 2007 onwards
    * **2005-03-01 ~ 2005-12-30** `NonFinanceNonElectronicsSubIndex`: the raw data was published at 100 times the value; divided by 100 so it connects with adjacent trading days

#### 2026-10-01
* [MCP Server](https://finmind.github.io/en/tutor/ai/Mcp/#install) now supports one-click install for Claude Desktop: download finmind.mcpb, double-click it and paste your token, with no Python installation or config file editing needed.
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): the following issues have been corrected and the data regenerated. **If you downloaded or queried data for the dates below, please fetch it again**
    * **2019 ~ 2026**, emerging-market stocks: the duplicate-record handling for TWSE/TPEx closing auction and after-hours fixed-price trades was mistakenly applied to emerging-market stocks, so multiple trades with the same price and volume within the 13:30:00 and 14:30:00 seconds were kept as only one. In the minute K, 117 emerging-stock minutes (13:30, 14:30) had understated volume and have been regenerated; when querying emerging-stock ticks through the data API, some of the trades in these two seconds were missing, which has been fixed (Sponsor Pro whole-day download files were not affected)
    * **2019-01-02 ~ 2020-02-05** (242 trading days): the minute K was missing emerging-market stocks and some products such as ETNs (about 80 ~ 150 per day); these have been filled in
    * **2019-01 ~ 2020-02** (77 trading days): the tick data of some TWSE/TPEx stocks contained duplicate records, making tick volume higher than the official daily volume; these have been removed and the tick data and minute K regenerated (both the API and whole-day download files are updated)

#### 2026-09-30
* [Active ETF Daily Holding TaiwanStockActiveETFHolding](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-taiwanstockactiveetfholding-only-available-for-sponsor-members), [Active ETF Daily Holding Change TaiwanStockActiveETFHoldingChange](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-change-taiwanstockactiveetfholdingchange-only-available-for-sponsor-members) now cover 5 more active ETFs: 00408A, 00409A, 00410A, 00411A and 00987D, with historical data backfilled from each ETF's inception; the data source does not provide 2026-09-07 for 00411A and 00987D, so that date cannot be filled in
* **Data correction notice**: [Active ETF Daily Holding Change TaiwanStockActiveETFHoldingChange](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-change-taiwanstockactiveetfholdingchange-only-available-for-sponsor-members): for some ETFs on 2026-07-27 ~ 2026-07-29, and for 00400A on 2026-09-07 ~ 2026-09-08, the holding changes were not recalculated after the daily holdings were updated; this has been corrected. Constituents that previously showed a change but no longer do now appear with both `buy` and `sell` equal to 0 and can be ignored. **If you downloaded or queried data for these dates before, please fetch it again**

#### 2026-09-29
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): from **2021-03-05 to 2021-04-14** (27 trading days), the raw tick data of emerging-market stocks contained a non-trade record repeating the previous trade every 5 minutes (xx:x0:00, xx:x5:00), which inflated tick and minute-K volumes and produced minute bars after 15:00. These records have been removed and the minute K bars recalculated (both the API and whole-day download files are updated). **If you downloaded or queried tick or minute-K data of emerging-market stocks for this period, please fetch it again**

#### 2026-09-28
* **Data correction notice**: [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): the TAIEX minute bars with `stock_id` `001` from **2023-03-13 to 2026-01-22** have been removed; market-index minute bars are now provided only as `TAIEX` (both the API and whole-day download files are updated). **If you used `001`, please switch to `TAIEX`**
* **Data correction notice**: [Index Statistics Every 5 Seconds TaiwanStockEvery5SecondsIndex](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#index-statistics-every-5-seconds-taiwanstockevery5secondsindex-available-only-to-backer-sponsor-members): the 13:30:00 values of TPEx indices have been corrected for the full history (from 2005-01-03) and are now the official closing index, consistent with TWSE indices. **If you downloaded or queried TPEx index data before, please fetch it again**
    * On 23 trading days from 2005-01 to 2005-03, the closing value published in the raw data differs from the daily closing index by 0.01; this is a rounding difference at the source

#### 2026-09-26
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members): in the whole-day files downloaded via `storage_objects`, on some dates the rows of a stock were not in time order (an earlier block of trades was appended after the stock's later rows), so reading values in file order could give wrong results. **The whole-day files for all trading days since 2018-12-07 have been regenerated; if you downloaded them before, please fetch them again**
    * The whole-day files are now sorted by `stock_id` and `Time`; when several trades share the same time, they are ordered by actual execution sequence
    * The most affected dates include 2020-03-02, 2020-03-12 and 2021-08-03 (the raw data for that day was entirely in reverse time order); other dates mostly affected only a few stocks. The data content and row counts are unchanged; only the row order was adjusted

#### 2026-09-25
* **Data correction notice**: [Taiwan Stock Historical Tick Data Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members), [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): some dates contained duplicated or non-trade records. They were removed after checking each stock against the daily volume and after-hours fixed-price trades published by TWSE and TPEx, and the minute K was recalculated. **If you downloaded or queried data for the dates below, please fetch it again**
    * **2018-12-07 ~ 2019-09-27** (190 trading days): the same trade also appeared as a duplicate record with `.000` milliseconds, about 198,000 records in total; removed
    * **Duplicated 13:30:00 closing-auction rows**: on some dates the closing-auction trade of a stock appeared several times with identical values (e.g. TPEx stocks from 2022-07-20 to 2022-10-18); now only one row per stock per day is kept
    * **2020-01-02 ~ 2020-04-28**: some stocks had trades recorded twice, or extra non-trade 13:30:00 closing rows / 14:30:00 after-hours rows; removed
    * **2025-06-16**: most stocks had an extra 14:30:00 record identical to the 13:30:00 closing row (not an actual after-hours fixed-price trade); removed
    * Minute K: a few bars on **2020-03-06** and **2021-07-27** had negative volume, and some bars from **2020-03-23 ~ 2023-07-13** had OHLC or low price equal to 0. Both came from non-trade records in the raw data; they are now excluded and the bars recalculated
    * The official daily volume includes odd-lot and block trades, so the tick volume total being slightly lower than the official daily volume is expected
* **Data correction notice**: [Index Statistics Every 5 Seconds TaiwanStockEvery5SecondsIndex](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#index-statistics-every-5-seconds-taiwanstockevery5secondsindex-available-only-to-backer-sponsor-members):
    * The 13:30:00 value of TPEx indices previously recorded the last value published before the closing auction; it has been corrected to the official closing index for the full history, consistent with TWSE indices
    * **2026-06-02** had 7 extra series with legacy names (`CompositAveragePrice` and `IndustryAveragePrice` were 0 all day); removed
    * **2007-07-02 ~ 2014-01-03**: the TPEx shipping index name had a leading Tab character; unified to `ShippingTransportation`
    * **2005-01-03 ~ 2008-09-18**: some TWSE indices existed under both a legacy and the current name (e.g. `TSEWeighted` and `TAIEX`, `Electron` and `Electronic`, with identical values); only the current name is kept. **2005-09-16** only had the legacy names and has been renamed to the current names; the TAIEX minute K for that day has been filled in as well
    * **2017-05-08**: the raw TPEx index data starts at 09:00:05 with no 09:00:00 point, so it cannot be filled
* **Data correction notice**: [Order and Trade Statistics Every 5 Seconds TaiwanStockStatisticsOfOrderBookAndTrade](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#order-and-trade-statistics-every-5-seconds-taiwanstockstatisticsoforderbookandtrade): on **2023-08-04** the cumulative trade values at 09:00:00 were wrongly the previous trading day's closing totals and have been corrected to 0; on **2011-01-21** the whole day contained another date's data and has been corrected. Duplicated rows at the same time on some dates have also been removed
* **Data correction notice**: [Daily Stock Price TaiwanStockPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-stock-price-information-taiwanstockprice), [Taiwan Adjusted Stock Price TaiwanStockPriceAdj](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-adjusted-stock-price-table-taiwanstockpriceadj-available-only-to-backer-sponsor-members), [Taiwan Stock Weekly K Table TaiwanStockWeekPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-weekly-k-table-taiwanstockweekprice-available-only-to-backer-sponsor-members), [Taiwan Stock Monthly K Table TaiwanStockMonthPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-monthly-k-table-taiwanstockmonthprice-available-only-to-backer-sponsor-members):
    * For TPEx stocks on **2015-11-23**, **2020-03-09**, **2020-03-10** and **2020-04-24**, trading volume, value and number of trades did not include after-hours fixed-price and odd-lot trades; they have been corrected to the full-day scope used on all other trading days. OHLC and price change are not affected
    * Adjusted prices were updated accordingly; TPEx weekly and monthly K (2020-03 ~ 2024-12) were recalculated from the daily data
* **Data correction notice**: [Taiwan Historical Tick-Level Stock Price Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members): the `TickType` (buy/sell side) labelling has been corrected across **1,028 trading days** from **2018-12-07 to 2023-03-10**. **If you downloaded or queried data in this period before, please fetch it again**
    * Issue: before 2023-03-13, trades whose side the source could not determine were all labelled 1 (buyer-initiated), which made the buyer-initiated share noticeably too high — up to 0.82 on some dates, returning to around 0.50 after the fix
    * The corrected data uses the same rule applied from 2023-03-13 onward. `TickType`: 1 = buyer-initiated (trade at ask), 2 = seller-initiated (trade at bid), 0 = undetermined
    * **For dates before 2021-06-22, about 8% ~ 10% of trades have `TickType` 0 (undetermined)**, because the source data itself carries no side information for them. If you group statistics by `TickType`, treat 0 separately rather than merging it into either side
    * About 1.52 million rows (0.15% of the period, spread over 187 trading days) could not be retrieved from the source again; the original rows and their original labels were kept so that no trade record is lost
* **Data correction notice**: [Taiwan Historical Tick-Level Stock Price Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members): **2018-12-10** contained a full duplicate of the whole day and has been regenerated. **If you ran any analysis on that date, please recompute it**
    * Issue: almost every trade that day had an identical second copy, making the day's traded volume about twice the actual figure; after regeneration, per-stock volume was verified against the official daily volume
    * The whole range 2018-12-07 to 2022-09-30 was checked for the same pattern; this is the only affected day
* [Taiwan Historical Tick-Level Stock Price Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members): data range corrected to **2018-12-07 ~ now** (previously listed as 2019-01-01); the known missing dates are now listed as **2018-12-22, 2019-02-20, 2019-02-21, 2019-02-22**, and **2019-05-16** only has data for a small number of ETFs

#### 2026-09-24
* **Data correction notice**: [Active ETF Daily Holding TaiwanStockActiveETFHolding](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-taiwanstockactiveetfholding-only-available-for-sponsor-members), [Active ETF Daily Holding Change TaiwanStockActiveETFHoldingChange](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-change-taiwanstockactiveetfholdingchange-only-available-for-sponsor-members): holdings for 11 ETFs were missing on **2026-02-11** (the last trading day before the Lunar New Year holiday) and have been filled in. **If you downloaded or queried data for 2026-02-11 or 2026-02-23 before, please fetch it again**
    * ETFs filled in: 00980A, 00981A, 00981D, 00982A, 00983A, 00985A, 00988A, 00990A, 00992A, 00994A, 00995A
    * Issue: the holdings for the last trading day before the Lunar New Year holiday are only published on the first trading day after the holiday; the gap exceeded a check limit used when collecting the data, so that day was skipped. This has been fixed, and long holidays are now handled correctly
    * Holding changes recalculated accordingly: 2026-02-11 now has that day's buys and sells; 2026-02-23 was previously computed against 2026-02-10 and is now computed against 2026-02-11. On 2026-02-23 some components show rows with both `buy` and `sell` equal to 0, meaning no change on that day; these rows can be ignored
    * For 00981D, 00983A, 00988A and 00990A, the data source does not provide holdings for **2026-02-10**, so **that date cannot be filled in**
* [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): the known missing dates are now listed as **2019-02-20, 2019-02-21, 2019-02-22** (only the TAIEX index minute K is available on these days; there is no individual-stock data), and on **2019-05-16** only a small number of ETFs have individual-stock data. These match the missing dates of [Taiwan Historical Tick-Level Stock Price Table TaiwanStockPriceTick](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-historical-tick-data-table-taiwanstockpricetick-available-only-to-backer-sponsor-members); the source did not provide tick data for these dates, so they cannot be filled

#### 2026-09-20
* **Data correction notice**: [Futures tick TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-minute-kbar-taiwanfutureskbar-available-only-to-sponsor-members): some 2018 trading days were missing part of their tick data and have been rebuilt from the exchange's original data. **The dates below were regenerated and verified; if you downloaded or queried them before, please fetch the data again**
    * Affected dates (70 trading days): 2018-03-23, 2018-03-26, 2018-03-27, 2018-04-03, 2018-04-09, 2018-04-13, 2018-04-16, 2018-04-23, 2018-04-30, 2018-05-02, 2018-05-07, 2018-05-11, 2018-05-14, 2018-05-21, 2018-05-25, 2018-05-28, 2018-06-01, 2018-06-04, 2018-06-11, 2018-06-19, 2018-06-22, 2018-06-25, 2018-06-29, 2018-07-02, 2018-07-09, 2018-07-16, 2018-07-23, 2018-07-30, 2018-08-03, 2018-08-06, 2018-08-07, 2018-08-10, 2018-08-13, 2018-08-17, 2018-08-20, 2018-08-24, 2018-08-27, 2018-08-28, 2018-09-03, 2018-09-07, 2018-09-10, 2018-09-14, 2018-09-17, 2018-09-25, 2018-09-28, 2018-10-01, 2018-10-05, 2018-10-08, 2018-10-11, 2018-10-15, 2018-10-19, 2018-10-22, 2018-10-26, 2018-10-29, 2018-11-02, 2018-11-05, 2018-11-09, 2018-11-12, 2018-11-16, 2018-11-19, 2018-11-23, 2018-11-26, 2018-11-27, 2018-11-30, 2018-12-03, 2018-12-04, 2018-12-07, 2018-12-10, 2018-12-14, 2018-12-17
    * Issue: some trades on these dates were not recorded, mostly in the first few seconds after the day session opened on Mondays (the first trading day after a weekend). For TAIEX Futures (TX), 42 trading days were missing 29,909 rows in total
    * Every date was verified on both row counts and traded volume before going live; the full-year 2018 TX tick data has also been compared row by row against the exchange's original data and matches exactly
* **Data correction notice**: [Institutional Investors Buy/Sell TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-taiwanstockinstitutionalinvestorsbuysell), [Institutional Investors Buy/Sell (Wide) TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-wide-taiwanstockinstitutionalinvestorsbuysellwide): `Foreign_Dealer_Self` (foreign dealer self) for TPEx stocks between **2017-12-18 and 2018-01-12** (19 trading days) was wrong and has been fixed. **If you downloaded or queried TPEx data for this period before, please fetch it again**
    * Issue: TPEx did not report foreign dealer self separately at the time (it was split out from 2018-01-15), but for about 380 TPEx stocks in this period `Foreign_Dealer_Self` had been filled with the same values as `Foreign_Investor`, so summing all categories double-counted foreign investors
    * After the fix, `Foreign_Dealer_Self` buy/sell for TPEx stocks in this period are 0; in addition, the investment trust buy/sell shares of 7 TPEx stocks on 2018-01-12 were corrected to the official figures
    * Verified day by day against the official data; TWSE stocks and other periods are not affected
* **Data correction notice**: on **days when the market was closed all day for a typhoon**, rows identical to the **next trading day's after-hours session** were present and have now been removed. **If you downloaded or queried any of these dates, please fetch the data again**
    * Affected dates: **2023-08-03**, **2024-07-24**, **2024-07-25**, **2024-10-02**, **2024-10-03**, **2024-10-31**, **2026-07-10**
    * Affected datasets: [Futures Daily Trading Information TaiwanFuturesDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-daily-trading-information-taiwanfuturesdaily), [Options Daily Trading Information TaiwanOptionDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-daily-trading-information-taiwanoptiondaily), [Futures Daily Trading Volume by Dealer TaiwanFuturesDealerTradingVolumeDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-daily-trading-volume-by-dealer-taiwanfuturesdealertradingvolumedaily), [Options Daily Trading Volume by Dealer TaiwanOptionDealerTradingVolumeDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-daily-trading-volume-by-dealer-taiwanoptiondealertradingvolumedaily)
    * Issue: when the market is closed all day for a typhoon, the after-hours session that had already completed is reassigned by rule to the **next trading day**; the copy written on the closed day itself was left behind after that reassignment, producing rows identical to the next trading day's after-hours rows. The next trading day is the official attribution date, and the closed day itself should carry no data
    * [Futures After-Hours Top Three Institutional Investors Trading TaiwanFuturesInstitutionalInvestorsAfterHours](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-after-hours-top-three-institutional-investors-trading-taiwanfuturesinstitutionalinvestorsafterhours-available-only-to-backer-sponsor-members): **2022-07-24** (a Sunday) carried rows identical to 2022-07-25; removed as well
    * [Taiwan Stock Trading Date TaiwanStockTradingDate](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-trading-date-taiwanstocktradingdate): **2026-07-10** was previously listed as a trading day; corrected
    * Tick and K-bar datasets are **not affected and should not be filtered out**: their `date` is a calendar timestamp, so 00:00-04:59 on a closed day are genuine trades from the previous trading day's after-hours session
* **Data correction notice**: [Futures Trading Detail TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-minute-kbar-taiwanfutureskbar-available-only-to-sponsor-members): 3 trades were missing on **2024-04-26**; regenerated and verified. **If you downloaded or queried that date, please fetch the data again**
    * Issue: TX 202405 was missing 3 trades at **15:07:30** (price 20163, volume 2); the whole day went from 127,504 back to **127,507** rows, matching the exchange's raw data
    * Minute K-bar corrected accordingly: volume for the 15:07 minute went from 490 to **496**; TX 202405 whole-day volume is 389,496
    * Other dates were spot-checked by reconciling tick volume against minute K-bar volume; no similar issue found

#### 2026-09-19
* [Day Trading Short-Selling Borrowing Fee Rate TaiwanStockDayTradingBorrowingFeeRate](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#day-trading-borrowing-fee-rate-taiwanstockdaytradingborrowingfeerate-only-available-for-backer-sponsor-members): fixed an issue where each stock only had one row per day (the source data can have multiple rows per stock per day with different borrowed share counts and fee rates); all original rows are now preserved, and historical data has been backfilled
* [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-minute-kbar-taiwanfutureskbar-available-only-to-sponsor-members) now supports storage_objects whole-day bulk download (sponsorpro members only); historical data is also available for download
* [Futures tick TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [Options tick TaiwanOptionTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-trading-detail-table-taiwanoptiontick-available-only-to-backer-sponsor-members) and [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-minute-kbar-taiwanfutureskbar-available-only-to-sponsor-members) require `data_id`; to fetch a whole day's data at once, use storage_objects bulk download
* **Data correction notice (supplement to 2026-09-17)**: [Futures tick TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-minute-kbar-taiwanfutureskbar-available-only-to-sponsor-members): **2018-02-13** had the same duplicated after-hours data as described in the 2026-09-17 notice but was not included in that fix; it has now been fixed. **This date was regenerated and verified; if you downloaded or queried it before, please fetch the data again**
    * 2018-02-13 was a market holiday before the Lunar New Year (containing only the tail of the after-hours session, 00:00-05:00); the session belongs to the first trading day after the holiday, 2018-02-21
    * All dates from 2017-05 to 2018-03 were re-checked; apart from the 43 calendar days listed on 2026-09-17 and 2018-02-13, no other date has this issue

#### 2026-09-17
* **Data correction notice**: [Futures tick TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-minute-kbar-taiwanfutureskbar-available-only-to-sponsor-members): duplicated after-hours data between 2017-05 and 2018-03 has been fixed. **The dates below were regenerated and verified; if you downloaded or queried them before, please fetch the data again**
    * Affected dates (43 calendar days, all Saturdays or market holidays that contain only the tail of the after-hours session, 00:00-05:00): 2017-05-20, 2017-05-27, 2017-06-10, 2017-06-17, 2017-06-24, 2017-07-01, 2017-07-08, 2017-07-15, 2017-07-22, 2017-07-29, 2017-08-05, 2017-08-12, 2017-08-19, 2017-08-26, 2017-09-02, 2017-09-09, 2017-09-16, 2017-09-23, 2017-10-04, 2017-10-07, 2017-10-14, 2017-10-21, 2017-10-28, 2017-11-04, 2017-11-11, 2017-11-18, 2017-11-25, 2017-12-02, 2017-12-09, 2017-12-16, 2017-12-23, 2017-12-30, 2018-01-06, 2018-01-13, 2018-01-20, 2018-01-27, 2018-02-03, 2018-02-10, 2018-02-24, 2018-02-28, 2018-03-03, 2018-03-10, 2018-03-17
    * Issue: every tick row on these dates had been written twice. In the duplicate copy the trade time was shifted to 00:HH:MM (e.g. 01:23:45 became 00:01:23), so all duplicates piled up in 00:00-00:04 and the volume of that after-hours segment was doubled. The TaiwanFuturesKBar volume for 00:00-00:04 on the same dates was inflated as a result
    * The after-hours session belongs to the next trading day, so what is actually affected is **the after-hours session of the first trading day after each date**; for example, the 2018-02-10 data belongs to the after-hours session of 2018-02-12
    * The duplicate rows have been removed and every date was verified on both row counts and traded volume before going live. Dates from 2018-03-24 onward, and regular trading days in the same period, are not affected

#### 2026-09-13
* Added [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-minute-kbar-taiwanfutureskbar-available-only-to-sponsor-members): Data range 2011-01-03 ~ now
* [Futures tick TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [Options tick TaiwanOptionTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-trading-detail-table-taiwanoptiontick-available-only-to-backer-sponsor-members): historical gaps have been backfilled. **The dates below were regenerated and verified; if you downloaded or queried them before, please fetch the data again**
    * TaiwanFuturesTick **2019-04-19 ~ 2019-05-13** (20 calendar days): restored the entire missing tick history for 16 FX, gold and overseas-index futures products (`GDF`, `NZF`, `OAF`, `OBF`, `OCF`, `OJF`, `OKF`, `OOF`, `RHF`, `RTF`, `TGF`, `TJF`, `XAF`, `XBF`, `XEF`, `XJF`). Other products in the same period are unaffected
    * TaiwanFuturesTick **2014-03-19**: the whole day of tick data (235 products) has been backfilled. This day was previously announced as impossible to backfill; complete data has since been obtained and verified, and **the 2026-09-02 announcement is corrected accordingly**
    * TaiwanOptionTick **2019-01-15 ~ 2019-06-28** (129 calendar days, 105 trading days): this period was previously flagged in the dataset documentation as incomplete; it is now complete and the caveat has been removed
    * All three were verified day by day and product by product on both row counts and traded volume before going live

#### 2026-09-06
* **Data correction notice**: the datasets below have been corrected and are live. **If you previously queried or downloaded the affected periods / dates, please fetch them again**
    * [Balance Sheet TaiwanStockBalanceSheet](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#balance-sheet-taiwanstockbalancesheet): data for the single period **2024-06-30 (2024 half-year report)** was missing and has now been backfilled; coverage for that period grew from 1,917 to **2,233 companies** (316 restored). Every period from 2014 to 2025 has been checked quarter by quarter and no gap of comparable size was found
        * A further **25 companies** were listed and did file for the first half of 2024, but have since delisted or ceased public offering, and the original source no longer serves their historical statements. **This part cannot be backfilled**
        * The [Income Statement TaiwanStockFinancialStatements](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#income-statement-taiwanstockfinancialstatements) and [Cash Flows Statement TaiwanStockCashFlowsStatement](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#cash-flows-statement-taiwanstockcashflowsstatement) for the same period are complete and were not affected
    * [Ex-Dividend/Ex-Right Result Table TaiwanStockDividendResult](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#ex-dividendex-right-result-table-taiwanstockdividendresult): data for **2026-09-02** briefly contained only part of the TWSE companies for that day; it has been completed to all 20
        * Cause: one stock going ex-rights that day had a combined rights-plus-dividend value above 1,000, formatted with a thousands separator, which made the whole day's batch fail to load. The parser has been fixed so this will not recur

#### 2026-09-02
* **Data correction notice**: [Futures Trading Detail TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [Options Trading Detail TaiwanOptionTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-trading-detail-table-taiwanoptiontick-available-only-to-backer-sponsor-members): after-hours tick data corrected. **The dates below have been regenerated and verified — if you downloaded or queried any of them, please fetch the data again**
    * TaiwanFuturesTick: **2026-08-14**, **2019-04-19, 2019-05-17, 2019-06-21, 2019-07-01, 2019-07-03, 2019-07-11** (15:00–24:00 after-hours session restored on all of these), **2020-02-01** (duplicate rows removed from the Saturday file)
    * TaiwanOptionTick: **2026-08-14** (15:00–24:00 after-hours session restored)
    * Cause for 2026-08-14: each trading day's after-hours session (15:00 that day until 05:00 the next morning) belongs to the **next trading day** by rule and only becomes complete then, but that day's whole-day file is generated the same evening and then completed by the next day's routine run. On the weekend of 08-14 the Saturday file was generated early, that routine run was skipped, and the Friday file stayed at the version without the after-hours session; because historical dates older than 14 days are served from whole-day files, the issue only became visible from 08-28. This was a one-off situation for that single weekend — every other trading day since the after-hours session launched in 2017-05 has been checked day by day and is unaffected; the generation logic has been fixed so it no longer depends on the next day's routine run
    * Cause for the 6 days in 2019: the historical backfill that year skipped the first half of Friday night sessions; now backfilled and verified
    * Day-by-day check of 2011–2018: only **2014-03-19** is missing the whole day of tick data (**corrected on 2026-09-13: that day has since been obtained and backfilled, see the announcement above**)

#### 2026-09-01
* **Data correction notice**: the datasets below have been audited and their historical data corrected; if you downloaded them before, we recommend fetching them again
    * [Taiwan Adjusted Stock Price TaiwanStockPriceAdj](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-adjusted-stock-price-table-taiwanstockpriceadj-available-only-to-backer-sponsor-members): adjustment for ex-dividend dates postponed by market closures and for capital reductions combined with dividends has been fixed; full history recomputed
    * [Individual Stock Margin Purchase / Short Sale TaiwanStockMarginPurchaseShortSale](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#individual-stock-margin-purchase-short-sale-taiwanstockmarginpurchaseshortsale): the short-sale buy / sell columns of TPEX stocks were previously swapped; corrected (balances unaffected)
    * [Futures Spread Trading Quote Table TaiwanFuturesSpreadTrading](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-spread-trading-quote-table-taiwanfuturesspreadtrading-available-only-to-backer-sponsor-members): negative spreads were previously stored as positive; full history rebuilt
    * [Industry Chain Money Flow TaiwanStockIndustryChainMoneyFlow](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#industry-chain-money-flow-taiwanstockindustrychainmoneyflow-only-available-for-sponsor-members): market scope fixed to TWSE + TPEX + Emerging; full history rebuilt, values differ from before
    * [Taiwan Stock Minute K TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members): volume on some trading days was inflated by double counting; whole-day files regenerated
    * [Futures Trading Detail TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), [Options Trading Detail TaiwanOptionTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-trading-detail-table-taiwanoptiontick-available-only-to-backer-sponsor-members): 2019 ~ 2020 whole-day files had whitespace in `contract_date` and some trading days were missing; regenerated and backfilled
    * [Taiwan Stock Delisting Table TaiwanStockDelisting](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-delisting-table-taiwanstockdelisting): TPEX delisting records backfilled
    * [Daily Stock Price TaiwanStockPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-stock-price-information-taiwanstockprice) and other daily datasets (PER, institutional investors, margin trading, day trading, foreign shareholding) plus [Index Statistics Every 5 Seconds TaiwanStockEvery5SecondsIndex](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#index-statistics-every-5-seconds-taiwanstockevery5secondsindex-available-only-to-backer-sponsor-members): Saturday make-up trading days and missing indices backfilled

#### 2026-08-20
* [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members) now provides the **TAIEX index minute K**: pass `TAIEX` as `data_id`. Range **2005-01-03 ~ now** (longer than the 2019-01-01 start for individual stocks), 271 rows per trading day covering 09:00 ~ 13:30, one row per minute
    * An index has no trading volume, so `volume` is always 0; `open` / `high` / `low` / `close` are index values within that minute

#### 2026-08-09
* [Taiwan Options Real-Time Information taiwan_options_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-options-real-time-information-taiwan_options_snapshot-only-available-to-sponsor-members) now covers the **Friday-expiry** TAIEX option contracts: `data_id` accepts `TXU`, `TXV`, `TXX`, `TXY` and `TXZ` (expiring on the 1st ~ 5th Friday of the month). The existing `TXO` (monthly) and `TX1` ~ `TX5` (Wednesday-expiry) are unaffected
    * A code returning no data in a given month is expected: the contract may not be listed yet, or that week does not exist in that month (e.g. a month with only 4 Fridays)
* Added [Individual Stock Margin Maintenance TaiwanStockMarginMaintenance](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#individual-stock-margin-maintenance-taiwanstockmarginmaintenance-only-available-for-sponsor-members): data range 2001-01-05 ~ now (TPEx stocks from 2007-01-04). Provides the daily margin maintenance ratio (%), margin cost line, margin purchase balance (lots) and the margin purchase ratio applied, per stock. This dataset is an **estimated indicator** (public disclosure does not provide the margin purchase amount at the individual-stock level), so the numbers will not match other services — see the documentation for details

#### 2026-08-08
* Added [Asset Swap Fixed Income Daily Trading Information TaiwanAssetSwapFixedIncomeDaily](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#asset-swap-fixed-income-daily-trading-information-taiwanassetswapfixedincomedaily-available-only-to-backer-sponsor-members): daily trading statistics for the fixed income leg of asset swaps, with columns `notional_amount`, `number_of_transactions`, `rate_lowest` / `rate_highest` / `rate_average`, and `contract_term_years`; data range 2011-05-03 ~ now
* Added [Asset Swap Option Daily Trading Information TaiwanAssetSwapOptionDaily](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#asset-swap-option-daily-trading-information-taiwanassetswapoptiondaily-available-only-to-backer-sponsor-members): daily trading statistics for the asset swap option leg, with columns `notional_amount`, `number_of_transactions`, `premium_lowest` / `premium_highest` / `premium_average`, and `contract_term_years`; data range 2011-05-03 ~ now
    * :warning: For both datasets, `data_id` (`stock_id`) is the **convertible bond code** (e.g. `17172`), not the common stock code; querying with a common stock code (e.g. `2330`) returns no data

#### 2026-08-03
* [Service Status & Uptime](https://finmind.github.io/en/ServiceStatus/) now measures uptime **request by request** (uptime % = successful requests ÷ valid requests × 100) instead of by the share of minutes not counted as down. The 24-hour, 90-day and month-to-date figures each sum the requests in that window, so an error rate is reflected proportionally in uptime
    * Status tiers were adjusted accordingly: **Operational ≥ 99.5%**, **Elevated Error Rates 95%–99.5%**, **Partial Outage 80%–95%**, **Major Outage < 80%** (the former Degraded Performance tier is now named Elevated Error Rates)

#### 2026-07-29
* [Futures Spread Tick Table TaiwanFuturesSpreadTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-spread-tick-table-taiwanfuturesspreadtick-available-only-to-sponsor-members): fixed a missing-data issue. Data from 2026-06-12 onward has been corrected; data before 2026-06-11 has gaps that cannot be backfilled. For research purposes we recommend using data from 2026-06-12 onward

#### 2026-07-23
* Added [Convertible Bond Put Provision Schedule TaiwanStockConvertibleBondPutProvision](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-put-provision-schedule-taiwanstockconvertiblebondputprovision-only-available-to-backersponsor-members): each convertible bond's put record date, put price, and put yield rate, including announced future put dates; data range 2011-06-22 ~ now

#### 2026-07-21
* Added [Industry Chain Money Flow TaiwanStockIndustryChainMoneyFlow](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#industry-chain-money-flow-taiwanstockindustrychainmoneyflow-only-available-for-sponsor-members): data range 1992-01-04 ~ now

#### 2026-07-13
* Added [Active ETF Daily Holding TaiwanStockActiveETFHolding](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-taiwanstockactiveetfholding-only-available-for-sponsor-members): data range 2025-05-05 ~ now
* Added [Active ETF Daily Holding Change TaiwanStockActiveETFHoldingChange](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#active-etf-daily-holding-change-taiwanstockactiveetfholdingchange-only-available-for-sponsor-members): data range 2025-05-05 ~ now
* Added [Taiwan Active ETF List TaiwanStockActiveETFInfo](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-active-etf-list-taiwanstockactiveetfinfo): a list / basic-info table of Taiwan-listed active ETFs (TWSE-listed + TPEx OTC), with columns `date`, `stock_id` (ETF code), `stock_name` (ETF name), `category` (ETF category: domestic / foreign), and `type` (market type: twse / tpex)

#### 2026-07-12
* Added [Disclaimer & Data Licensing](https://finmind.github.io/en/Disclaimer/): explains FinMind's data sources and licensing basis (data obtained via government open data platforms is used under the Open Government Data License of Taiwan), the scope of the license granted to users (the right to use this service, excluding redistribution / resale / mirroring), and disclaimers such as all data being for reference only

#### 2026-07-01
* Added [Taiwan Option VIX TaiwanOptionVix](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#taiex-options-volatility-index-taiwanoptionvix-available-only-to-backer-sponsor-members): data range 2026-03-01 ~ now
* Added [Convertible Bond Monthly Analysis TaiwanStockConvertibleBondMonthlyAnalysis](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-monthly-analysis-taiwanstockconvertiblebondmonthlyanalysis-only-available-to-backersponsor-members): data range 2026-05-01 ~ now

#### 2026-06-15
* [Taiwan Warrant Underlying Reference Table TaiwanStockInfoWithWarrantSummary](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-warrant-underlying-reference-table-taiwanstockinfowithwarrantsummary-available-only-to-sponsor-members) now covers **OTC (TPEX)** warrants' underlying (mother stock) reference in addition to listed (TWSE); OTC warrant underlying history goes back to 2011-01-03, so you can look up the warrants of a given underlying (including expired and code-reused historical warrants)
* [Taiwan Stock Warrant Trading Daily Report TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-warrant-trading-daily-report-by-branch-query-by-stock_id-taiwanstockwarranttradingdailyreport-only-available-for-sponsor-members) now supports storage_objects whole-day bulk download (sponsorpro members only); historical data is also available for download

#### 2026-06-13
* Added [Institutional Investors Buy/Sell (Wide) TaiwanStockInstitutionalInvestorsBuySellWide](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-wide-taiwanstockinstitutionalinvestorsbuysellwide): same data as `TaiwanStockInstitutionalInvestorsBuySell` but in wide format — one row per trading day with each institutional investor's buy/sell as its own column, no manual pivot needed. Columns cover all historical investor categories; a category is 0 in eras where it did not exist (dealer split into proprietary/hedging from 2014-12-01; foreign dealer self from 2018-01-15). Data range 2005-01-01 ~ now
* The FinMind Python package now supports **Python 3.12** (Python 3.8–3.11 remain supported). Starting from this release, dependencies are upgraded to `pandas>=2.0` and `ta>=0.11` (`numpy` and `pydantic` unchanged).
    * **No code changes are required** to call FinMind: the public `DataLoader`, strategy, and plotting interfaces are unchanged.
    * :warning: **Upgrade note**: installing/upgrading also bumps `pandas` to 2.x and `ta` to 0.11 in your environment. If your **own surrounding code** still uses pandas 1.x APIs removed in 2.0, you will need to adjust it — common examples: `df.append()` → `pd.concat([...])`, `df.to_dict("r")` → `df.to_dict("records")`, `df.iteritems()` → `df.items()`. If you cannot adjust yet, pin an older FinMind version for now.

#### 2026-06-09
* Added [Futures Spread Tick Table TaiwanFuturesSpreadTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-spread-tick-table-taiwanfuturesspreadtick-available-only-to-sponsor-members) (sponsor members only): per-trade futures spread (near/far month) data, including contract months, deal time, spread deal price, volume, near month price, far month price, and spread-to-spread deal flag. Only one day of data is provided per request; data accumulates daily since 2026-04-27 (earlier historical backfill not yet included).

#### 2026-06-05
* [Taiwan Stock Minute K Table TaiwanStockKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-minute-k-table-taiwanstockkbar-available-only-to-sponsor-members), [Futures Trading Detail TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members), and [Options Trading Detail TaiwanOptionTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-trading-detail-table-taiwanoptiontick-available-only-to-backer-sponsor-members) now support storage_objects bulk download to fetch a whole day's data at once (sponsorpro members only). Historical data is also available for download.

#### 2026-06-03
* Added [Service Status & Uptime](https://finmind.github.io/en/ServiceStatus/): a public, real-time status page at [status.finmindtrade.com](https://status.finmindtrade.com), explaining how API uptime is calculated and the status tiers (Operational / Degraded Performance / Partial Outage / Major Outage), which serve as the basis for the enterprise-plan SLA.

#### 2026-05-23
* Added [Taiwan Stock Index Codes](https://finmind.github.io/en/tutor/TaiwanMarket/IndexCodes/): [taiwan_stock_tick_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members) `data_id` also accepts 91 three-digit index codes in addition to 4-digit stock IDs (e.g. `001` = TAIEX, `101` = OTC weighted), grouped into broad market / sector / themed (Smart Beta) / leverage & inverse categories.

#### 2026-05-22
* [Monthly Revenue Table TaiwanStockMonthRevenue](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#monthly-revenue-table-taiwanstockmonthrevenue) added a **creation time** `create_time` column (YYYY-MM-DD); empty string for older historical rows.

#### 2026-05-19
* The following datasets now cover **emerging market companies** in addition to TWSE-listed and TPEx OTC companies (distinguished by `stock_id`; use `TaiwanStockInfo` to look up market type):
    * [Monthly Revenue Table TaiwanStockMonthRevenue](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#monthly-revenue-table-taiwanstockmonthrevenue)
    * [Income Statement TaiwanStockFinancialStatements](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#income-statement-taiwanstockfinancialstatements)
    * [Balance Sheet TaiwanStockBalanceSheet](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#balance-sheet-taiwanstockbalancesheet)
    * [Cash Flows Statement TaiwanStockCashFlowsStatement](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#cash-flows-statement-taiwanstockcashflowsstatement)
    * [Institutional Investors Buy/Sell TaiwanStockInstitutionalInvestorsBuySell](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#institutional-investors-buysell-taiwanstockinstitutionalinvestorsbuysell)

#### 2026-05-06
* [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/) storage_objects docs: added a FinMind package example (`taiwan_stock_trading_daily_report(use_object=True)`).

#### 2026-05-05
* [Taiwan Stock Trading Daily Report by Branch TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/) added a storage_objects download path to fetch a whole day's data at once (sponsorpro members only).

#### 2026-05-02
* Added the "[Update Token](https://finmind.github.io/en/update_token/)" feature: users can reset their token themselves on the user info page. The old token becomes invalid immediately, with no need to contact support.

#### 2026-04-30
* Added [Loan Collateral Balance TaiwanStockLoanCollateralBalance](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#loan-collateral-balance-taiwanstockloancollateralbalance-only-available-for-sponsor-members)

#### 2026-04-28
* Added [Block Trade Daily Transaction Information TaiwanStockBlockTrade](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#block-trade-daily-transactions-taiwanstockblocktrade-only-available-for-sponsor-members)

#### 2026-04-19
* Added [Day Trading Securities Borrowing Fee Rate TaiwanStockDayTradingBorrowingFeeRate](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#day-trading-borrowing-fee-rate-taiwanstockdaytradingborrowingfeerate-only-available-for-backer-sponsor-members)

#### 2026-04-17
* Added [Block Trade Daily Report TaiwanStockBlockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#block-trading-daily-report-taiwanstockblocktradingdailyreport-only-available-for-sponsor-members)

#### 2026-04-12
* [TaiwanStockPriceLimit](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-price-limit-taiwanstockpricelimit-available-only-to-backer-sponsor-members) documentation update: 0 means no price limit.

#### 2026-04-03
* Added async batch query example.

#### 2026-03-28
* Updated [TaiwanStockDispositionSecuritiesPeriod](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#disposition-securities-period-taiwanstockdispositionsecuritiesperiod-only-available-for-backer-sponsor-members) documentation with ESB and TWSE data.

#### 2026-03-26
* Fixed mistakenly entered data range for the shareholding distribution table.

#### 2026-03-21
* [Agent Skill](https://finmind.github.io/en/tutor/ai/AgentSkill/) added installation instructions and example screenshots for Claude Code, Cursor, Windsurf, and Gemini.
* Updated [Contact](https://finmind.github.io/en/Contact/): replaced Gitter with the Facebook group and fan page.

#### 2026-03-20
* Added [Agent Skill](https://finmind.github.io/en/tutor/ai/AgentSkill/) documentation, allowing tools such as Claude Code to query FinMind data quickly via skill.

#### 2026-03-10
* Added [llms.txt](https://finmind.github.io/llms.txt) and [llms-full.txt](https://finmind.github.io/llms-full.txt), helping AI tools understand FinMind documentation more quickly.
* Added TaiwanStockPriceTick object method documentation.
* Added an LLM / AI integration section to the homepage.

#### 2026-03-06
* Added [Daily Price Limit TaiwanStockPriceLimit](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#daily-price-limit-taiwanstockpricelimit-available-only-to-backer-sponsor-members)

#### 2026-02-22
* Updated futures and options real-time information documentation, adding supported codes and an explanation that an empty value retrieves all data.

#### 2026-02-07
* Added [Futures Spread Trading TaiwanFuturesSpreadTrading](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-spread-trading-quote-table-taiwanfuturesspreadtrading-available-only-to-backer-sponsor-members)

#### 2026-02-01
* Added [Futures Final Settlement Price TaiwanFuturesFinalSettlementPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-final-settlement-price-taiwanfuturesfinalsettlementprice-available-only-to-backer-sponsor-members)
* Added [Option Final Settlement Price TaiwanOptionFinalSettlementPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-final-settlement-price-taiwanoptionfinalsettlementprice-available-only-to-backer-sponsor-members)

#### 2026-01-31
* [TaiwanStockSuspended](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-suspension-announcement-taiwanstocksuspended-available-only-to-backer-sponsor-members) and [TaiwanStockDayTradingSuspension](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#day-trading-sell-first-then-buy-suspension-notice-taiwanstockdaytradingsuspension-available-only-to-backer-sponsor-members) added FinMind package examples.

#### 2026-01-24
* Added [Taiwan Stock Suspended Trading Announcement TaiwanStockSuspended](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-suspension-announcement-taiwanstocksuspended-available-only-to-backer-sponsor-members)
* Added [Day Trading Sell-Then-Buy Suspension Notice TaiwanStockDayTradingSuspension](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#day-trading-sell-first-then-buy-suspension-notice-taiwanstockdaytradingsuspension-available-only-to-backer-sponsor-members)

#### 2026-01-23
* Added English translations to the documentation.

#### 2026-01-22
* Updated taiwan_options_snapshot documentation.

#### 2026-01-18
* Removed the token parameter from the API URL query; tokens are now passed via the header.

#### 2026-01-04
* Removed the `login` function; login is only supported via `login_by_token`.

#### 2025-12-15
* Enhanced the tick data async usage documentation.

#### 2025-10-06
* Added [Dividend Policy Table TaiwanStockDividend](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#dividend-policy-table-taiwanstockdividend)

#### 2025-09-21
* Added the kind parameter to [Index Statistics Every 5 Seconds TaiwanStockEvery5SecondsIndex](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#index-statistics-every-5-seconds-taiwanstockevery5secondsindex-available-only-to-backer-sponsor-members).

#### 2025-09-11
* FinMind package added async batch query functionality.

#### 2025-08-31
* Added [Taiwan Stock Par Value Change Reference Price TaiwanStockParValueChange](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-par-value-change-resumption-reference-price-taiwanstockparvaluechange)

#### 2025-08-13
* Added the suspension marker for sell-then-buy trades, and corrected the documentation for futures and options institutional investors.

#### 2025-07-20
* Added [Taiwan Stock Warrant Underlying Mapping Table TaiwanStockInfoWithWarrantSummary](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-warrant-underlying-reference-table-taiwanstockinfowithwarrantsummary-available-only-to-sponsor-members)
* Added [Taiwan Stock Trading Date TaiwanStockTradingDate](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-trading-date-taiwanstocktradingdate)
* Added [Taiwan Stock Post-Split Reference Price TaiwanStockSplitPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-post-split-reference-price-taiwanstocksplitprice)

#### 2025-05-25
* [Taiwan Stock Tick by Securities Trader TaiwanStockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-trading-daily-report-by-branch-query-by-stock_id-taiwanstocktradingdailyreport-only-available-for-sponsor-members) added FinMind package example.
* [Taiwan Stock Warrant Tick by Securities Trader TaiwanStockWarrantTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-stock-warrant-trading-daily-report-by-branch-query-by-stock_id-taiwanstockwarranttradingdailyreport-only-available-for-sponsor-members) added FinMind package example.

#### 2025-05-11
* Added [US Stock Minute Price USStockPriceMinute](https://finmind.github.io/en/tutor/UnitedStatesMarket/Technical/#us-stock-minute-k-price-table-usstockpriceminute-available-only-to-backer-sponsor-members)
* [Company Industry Chain TaiwanStockIndustryChain](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#per-company-industry-chain-taiwanstockindustrychain-only-available-to-backersponsor-members) added FinMind package example.

#### 2025-05-10
* Added [Index Statistics Every 5 Seconds TaiwanStockEvery5SecondsIndex](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#index-statistics-every-5-seconds-taiwanstockevery5secondsindex-available-only-to-backer-sponsor-members)
* API authentication updated; tokens are now passed via the header `Authorization: Bearer <token>`.

#### 2025-04-06
* Added [Company Industry Chain TaiwanStockIndustryChain](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#per-company-industry-chain-taiwanstockindustrychain-only-available-to-backersponsor-members)

#### 2025-02-09
* Added [Disposition Securities Period TaiwanStockDispositionSecuritiesPeriod](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#disposition-securities-period-taiwanstockdispositionsecuritiesperiod-only-available-for-backer-sponsor-members)

#### 2025-01-05
* TaiwanStockConvertibleBond, CnnFearGreedIndex, Futures/OptionOpenInterestLargeTraders, Futures/OptionInstitutionalInvestorsAfterHours, and TaiwanStockHoldingSharesPer are now available to backer-tier members.

#### 2024-12-23
* FinMind package added async batch query functionality.

#### 2024-12-07
* Added data range descriptions for [TaiwanBusinessIndicator](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#taiwan-monthly-business-indicator-table-taiwanbusinessindicator-only-available-to-backersponsor-members) and [CnnFearGreedIndex](https://finmind.github.io/en/tutor/Others/#cnnfeargreedindex-available-only-to-backer-sponsor-members).

#### 2024-12-01
* Added [Taiwan Monthly Business Indicator TaiwanBusinessIndicator](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#taiwan-monthly-business-indicator-table-taiwanbusinessindicator-only-available-to-backersponsor-members)

#### 2024-11-17
* Added [Taiwan Stock Market Value Weight TaiwanStockMarketValueWeight](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-market-value-weight-table-taiwanstockmarketvalueweight-available-only-to-backer-sponsor-members)

#### 2024-10-12
* Added [Futures Open Interest Large Traders TaiwanFuturesOpenInterestLargeTraders](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-open-interest-of-large-traders-taiwanfuturesopeninterestlargetraders-available-only-to-backer-sponsor-members)
* Added [Option Open Interest Large Traders TaiwanOptionOpenInterestLargeTraders](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-open-interest-of-large-traders-taiwanoptionopeninterestlargetraders-available-only-to-backer-sponsor-members)
* Added [Futures After-Hours Institutional Investors TaiwanFuturesInstitutionalInvestorsAfterHours](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-after-hours-top-three-institutional-investors-trading-taiwanfuturesinstitutionalinvestorsafterhours-available-only-to-backer-sponsor-members)
* Added [Option After-Hours Institutional Investors TaiwanOptionInstitutionalInvestorsAfterHours](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-after-hours-top-three-institutional-investors-trading-taiwanoptioninstitutionalinvestorsafterhours-available-only-to-backer-sponsor-members)

#### 2024-09-28
* Added [API usage query](https://finmind.github.io/en/api_usage_count/), allowing users to check api_usage and api_usage_limit through the package.

#### 2024-09-26
* [TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members) added securities_trader_id and end_date parameters.

#### 2024-08-25
* Added [Daily Securities Trader Aggregate Statistics TaiwanStockTradingDailyReportSecIdAgg](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#daily-securities-trader-branch-aggregate-statistics-taiwanstocktradingdailyreportsecidagg-only-available-for-sponsor-members)

#### 2024-07-14
* Added [Taiwan Stock Weekly K-line TaiwanStockWeekPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-weekly-k-table-taiwanstockweekprice-available-only-to-backer-sponsor-members)
* Added [Taiwan Stock Monthly K-line TaiwanStockMonthPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#taiwan-stock-monthly-k-table-taiwanstockmonthprice-available-only-to-backer-sponsor-members)

#### 2024-05-28
* Added [Taiwan Total Exchange Margin Maintenance TaiwanTotalExchangeMarginMaintenance](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#taiwan-total-exchange-margin-maintenance-taiwantotalexchangemarginmaintenance-only-available-for-backer-sponsor-members)

#### 2024-05-19
* Added FinMind package example for [Securities Trader Info TaiwanSecuritiesTraderInfo](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#securities-trader-information-taiwansecuritiestraderinfo).
* Added data range description for [Capital Reduction Reference Price TaiwanStockCapitalReductionReferencePrice](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#capital-reduction-resumption-reference-price-taiwanstockcapitalreductionreferenceprice).

#### 2024-05-08
* Removed the exchange rate data source.

#### 2024-04-18
* Added [Margin Short Sale Suspension (Short Covering Date) TaiwanStockMarginShortSaleSuspension](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#margin-short-sale-suspension-short-sale-covering-date-taiwanstockmarginshortsalesuspension)

#### 2024-04-01
* Added FinMind package examples to the [Convertible Bond](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/) series of datasets.

#### 2024-03-24
* Added the convertible bond series of datasets:
    * [Convertible Bond Overview TaiwanStockConvertibleBondInfo](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-overview-taiwanstockconvertiblebondinfo-only-available-to-backersponsor-members)
    * [Convertible Bond Daily Transaction Info TaiwanStockConvertibleBondDaily](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-daily-trading-information-taiwanstockconvertiblebonddaily-only-available-to-backersponsor-members)
    * [Convertible Bond Institutional Investors Daily Trading Info TaiwanStockConvertibleBondInstitutionalInvestors](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-institutional-investors-daily-trading-taiwanstockconvertiblebondinstitutionalinvestors-only-available-to-backersponsor-members)
    * [Convertible Bond Daily Overview TaiwanStockConvertibleBondDailyOverview](https://finmind.github.io/en/tutor/TaiwanMarket/ConvertibleBond/#convertible-bond-daily-overview-taiwanstockconvertiblebonddailyoverview-only-available-to-backersponsor-members)

#### 2024-03-19
* Added [Taiwan Stock Delisting Table TaiwanStockDelisting](https://finmind.github.io/en/tutor/TaiwanMarket/Fundamental/#taiwan-stock-delisting-table-taiwanstockdelisting)

#### 2024-01-27
* Added column schema documentation for all market datasets.

#### 2021-10-06
* Released FinMind package 1.5.3, addressing the connect error issue.
* Added FinMind package documentation.

#### 2021-08-01
* Removed real-time quotes due to data source issues.

#### 2021-05-23
* Added [Total Short Sale Balance Limit Table TaiwanDailyShortSaleBalances](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#credit-limit-daily-short-sale-balances-taiwandailyshortsalebalances)

#### 2021-03-18
* Added [Day Trading Securities and Trading Volume TaiwanStockDayTrading](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#day-trading-targets-and-volumevalue-taiwanstockdaytrading).


#### 2021-02-22
* Added the `streaming_all_data` parameter to retrieve real-time data (tick), covering all data from market open to the current moment.

#### 2021-01-26
* Added [CnnFearGreedIndex Fear and Greed Index](https://finmind.github.io/en/tutor/Others/#cnnfeargreedindex-available-only-to-backer-sponsor-members)
* Registered users surpassed 500.

#### 2021-01-25
* [web](https://finmindtrade.com/) officially launched, including strategy analysis and backtesting features that analyze the win rate of stocks across the entire market to reduce survivorship bias.
* Began the next phase of web development.


#### 2021-01-18
* Added [Futures and Options Institutional Investors Trading](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/)
* Added [Futures and Options Daily Trading Information by Securities Trader](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/)
* The web backtesting and strategy analysis features are scheduled to launch soon. They can analyze the win rate of all market stocks for a specific strategy to reduce survivorship bias.
* api v4 is live, allowing users to retrieve all stock prices, institutional investor data, and margin trading information for a specific date in a single call. This makes daily updates more convenient by sending only a small number of requests.

#### 2020-12-25
* All data has been migrated to a time series database. For tick data, response speeds have improved by more than 10 times.
* [web data download](https://finmindtrade.com/analysis/#/data/document)
* [FinMind backtesting package documentation](https://finmind.github.io/en/tutor/analysis/Backtesting/) is being optimized.

#### 2020-10-06
* Plan to switch to a time series database to improve API efficiency.
* Working on backtesting feature development.
* Web development of the data download feature: since most users use Excel for financial analysis, we are developing the web Excel data download function.

#### 2020-05-06
* Added [Securities Lending Transaction Detail SecuritiesLending](https://finmind.github.io/en/tutor/TaiwanMarket/Chip/#securities-lending-transaction-details-taiwanstocksecuritieslending)
* Added [Order Book and Trade Statistics Every 5 Seconds StockStatisticsOfOrderBookAndTrade](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#order-and-trade-statistics-every-5-seconds-taiwanstockstatisticsoforderbookandtrade)


#### 2020-05-01
* Added [Taiwan Futures daily data](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-daily-trading-information-taiwanfuturesdaily)
* Added [Taiwan Options daily data](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-daily-trading-information-taiwanoptiondaily)

#### 2020-04-24
* Added Taiwan Stock real-time best five bid/ask.
* Added [Taiwan Futures real-time quotes](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#futures-and-options-real-time-quote-overview-taiwanfutopttickinfo)

#### 2020-04-15
* Added documentation.
* Added [Taiwan Stock real-time price](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members)
* Added [US Treasury Bond Yield](https://finmind.github.io/en/tutor/Macroeconomy/#governmentbondsyield)
* Added [Taiwan Stock PER and PBR Table TaiwanStockPER](https://finmind.github.io/en/tutor/TaiwanMarket/Technical/#individual-stock-per-pbr-table-taiwanstockper)


#### 2019-10-23
* Added TotalMarginPurchaseShortSale: total daily margin purchase and short sale.
* Added TaiwanStockNews: Taiwan stock-related news.

#### 2019-10-10
* Added TaiwanFutures: Taiwan futures trading detail.
* Added TaiwanOption: Taiwan options trading detail.


#### FinMind 1.0.80 (2019-07-15)
* Major update. Previously the package connected directly to the database; now it uses the API. Older versions of the package will stop working in the future and will not be able to connect directly to the database. Please upgrade to the latest version, or use the API directly.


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
* `BalanceSheet` ( Taiwan Balance Sheet )
* `TaiwanStockHoldingSharesPer ` ( Taiwan Shareholding Distribution Table )
* `Shareholding` ( Taiwan Foreign Shareholding by Stock )
* `RawMaterialFuturesPrices ` ( US Raw Material Futures )
#### New Function
* `transpose(data)`
* [demp2.py](https://github.com/linsamtw/FinMind/blob/master/demo2.py)

#### 2018/8/5
1. Central bank interest rates 100% ( 13 Countrys, Contains G8 )

          FED Federal Reserve System (USA)
          ECB European Central Bank (Europe)
          BOE Bank of England (UK)
          SNB Swiss National Bank (Switzerland)
          RBA Reserve Bank of Australia (Australia)
          BOC Bank of Canada (Canada)
          RBNZ Reserve Bank of New Zealand (New Zealand)
          BOJ Bank of Japan (Japan)
          CBR The Central Bank of the Russian Federation (Russia)
          RBI Reserve Bank of India (India)
          PBOC People's Bank of China  (China)
          BCB Banco Central do Brasil (Brazil)
2. Gold Price 100%
3. Government bond ->>>  https://data.oecd.org/interest/long-term-interest-rates.htm
4. Futures ->>> https://www.investing.com/commodities/energies
5. S&P 500 index, plus crawled prices of all 500 constituent stocks ->>>

#### 2018/7/5
1. International oil prices: Load data example. (100%)
3. Foreign exchange rates  ( 53 Countrys, Contains G8 )  (100%)

#### 2018/7/2 Future crawler order
2. Central bank interest rates from https://tradingeconomics.com/search.aspx?q=Interest%20Rate
4. Inflation monthly from https://tradingeconomics.com/russia/inflation-cpi
5. Consumer Price Index (CPI) monthly from https://tradingeconomics.com/russia/consumer-price-index-cpi
6. Output Gap monthly from https://tradingeconomics.com/russia/gdp-deflator
8. S&P 500 from yahoo finance
9. Gold price from https://www.gold.org/data/gold-price




