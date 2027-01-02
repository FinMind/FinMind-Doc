
在台股基本面，我們擁有 13 種資料集，如下:

- [綜合損益表 TaiwanStockFinancialStatements](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements)
- [資產負債表 TaiwanStockBalanceSheet](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)
- [現金流量表 TaiwanStockCashFlowsStatement](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement)
- [股利政策表 TaiwanStockDividend](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdividend)
- [除權除息結果表 TaiwanStockDividendResult](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdividendresult)
- [月營收表 TaiwanStockMonthRevenue](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmonthrevenue)
- [減資恢復買賣參考價格 TaiwanStockCapitalReductionReferencePrice](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcapitalreductionreferenceprice)
- [台灣股價市值表 TaiwanStockMarketValue](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmarketvalue-backersponsor)
- [台灣股票下市櫃表 TaiwanStockDelisting](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockdelisting)
- [台股市值比重表 TaiwanStockMarketValueWeight](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockmarketvalueweight-backersponsor)
- [台股分割後參考價 TaiwanStockSplitPrice](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstocksplitprice)
- [台灣股票變更面額恢復買賣參考價格 TaiwanStockParValueChange](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockparvaluechange)
- [台股財報與年報 PDF TaiwanStockFinancialReportFile](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#pdf-taiwanstockfinancialreportfile-sponsorpro)

----------------------------------
#### 綜合損益表 TaiwanStockFinancialStatements

- 資料區間：1990-03-01 ~ now
- 資料涵蓋：上市、上櫃、興櫃公司，以 `stock_id` 區分（可搭配 `TaiwanStockInfo` 查詢市場別）
- 資料維護紀錄：[查看 TaiwanStockFinancialStatements 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockFinancialStatements)

??? note "金額單位、幣別與單季計算方式"
    - **幣別**：所有公司一律以**新台幣**列示，含 KY 外國公司，沒有其他幣別。
    - **單位**：`value` 為**元**。財報原始單位為新台幣千元，本表已乘以 1000 換算成元；`EPS` 為每股元，不做換算。
    - **單季值**：`date` 為季末日，金額科目都是**單季**數字。財報公布的是年初至該季的累計數，本表在同一年度內逐季相減：Q1 = Q1 累計、Q2 = 上半年累計 − Q1 累計、Q3 = 前三季累計 − 上半年累計、Q4 = 全年 − 前三季累計，因此四季相加即為全年數字。以 2330 為例，2024 年四季 `Revenue` 為 5,926 / 6,735 / 7,597 / 8,685 億元，與各季三個月的 `TaiwanStockMonthRevenue` 合計一致。
    - **只公告半年報、年報的公司**（大多為興櫃公司）：該年度只有 06-30、12-31 兩筆，06-30 為上半年合計、12-31 為下半年合計（全年 − 上半年）。可用該年度是否有 03-31／09-30 兩筆判斷。
    - **該年度僅公告年度財務報告的公司**：該年度只有 12-31 一筆，12-31 各科目與 `EPS` 皆為全年數值，`origin_name` 標示「（全年）」，例如 `基本每股盈餘（全年）`。其他公司 12-31 為第四季單季數值。
    - **金融業**：銀行、金控、證券、保險的損益表科目與一般產業不同，例如金控的 `Revenue` 對應「淨收益」。請以 `origin_name` 欄位確認每一列對應的原始科目名稱。
    - **收錄範圍**：臺灣存託憑證（TDR，代號 91 開頭，例如 9105）不在本資料集收錄範圍，查詢會回傳空資料。可用 `TaiwanStockInfo` 的 `industry_category`（TDR 為「存託憑證」）先確認標的類型。

??? note "EPS 為單季值，遇配股／分割會被追溯調整，跨季相加會對不上累計 EPS"
    本表的 `EPS`（基本每股盈餘）是**單季**數字，且各季存放的是**該季財報公布當下的原始值**。

    依 IAS 33，無償配股（股票股利）、股票分割這類不涉及對價的股數變動，必須**追溯調整所有列報期間的加權平均股數**。因此某一季發生配股後，該季財報會把先前各季的 EPS 一併往下調整，但本表不會回頭改寫已公布的舊值。結果是**同一年度內各季 EPS 的股數基準不一致，直接相加會與財報的累計 EPS 對不上**。

    以 3081（聯亞）2026 年為例，該公司 2026-07-15 除權，配發股票股利 1 元（每千股配 100 股，即無償配股 10%）。本表 2026 Q1 的 `EPS` 為 **3.44**（Q1 財報原始值，配股前股數）、2026 Q2 為 **4.62**（Q2 財報值，已是追溯調整後股數），相加為 8.06；但財報上半年累計 EPS 是 **7.75**。差異來自 Q1 的 3.44 在 Q2 財報中已被追溯調整為 `3.44 ÷ 1.1 = 3.13`，`3.13 + 4.62 = 7.75`。

    **建議做法**：需要跨季合計時，不要直接相加 `EPS`，改以 `IncomeAfterTaxes`（本期淨利）相加，再除以同一個加權平均股數。以上例計算：`(317,515,000 + 468,487,000) 元 ÷ 約 101,420,000 股 = 7.75`。

    要判斷查詢區間內是否發生過配股，可搭配 `TaiwanStockDividend` 的 `StockEarningsDistribution`（股票股利）欄位；上例該欄位值為 1.0。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_financial_statement(
            stock_id="2330",
            start_date='2019-01-01',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockFinancialStatements",
            "data_id": "2330",
            "start_date": "2019-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockFinancialStatements",
                data_id="2330",
                start_date= "2019-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_stock_financial_statement(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       |   stock_id | type                               |       value | origin_name                  |
        |---:|:-----------|-----------:|:-----------------------------------|------------:|:-----------------------------|
        |  0 | 2019-03-31 |       2330 | CostOfGoodsSold                    | 1.28352e+11 | 營業成本                     |
        |  1 | 2019-03-31 |       2330 | EPS                                | 2.37        | 基本每股盈餘（元）           |
        |  2 | 2019-03-31 |       2330 | EquityAttributableToOwnersOfParent | 6.60098e+10 | 綜合損益總額歸屬於母公司業主 |
        |  3 | 2019-03-31 |       2330 | GrossProfit                        | 9.03576e+10 | 營業毛利（毛損）淨額         |
        |  4 | 2019-03-31 |       2330 | IncomeAfterTaxes                   | 6.13873e+10 | 本期淨利（淨損）             |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            type: str, # 類別
            value: float64, # 數值
            origin_name: str # 原始名稱
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_financial_statement(
            start_date='2019-03-31',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockFinancialStatements",
            "start_date": "2019-03-31",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data)

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockFinancialStatements",
                start_date= "2019-03-31"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id | type                               |       value | origin_name                  |
        |---:|:-----------|-----------:|:-----------------------------------|------------:|:-----------------------------|
        |  0 | 2019-03-31 |     000116 | EPS                                | 0.24        | 基本每股盈餘（元）           |
        |  1 | 2019-03-31 |     000116 | EquityAttributableToOwnersOfParent | 4.65569e+08 | 綜合損益總額歸屬於母公司業主 |
        |  2 | 2019-03-31 |     000116 | Expense                            | 8.95498e+08 | 支出及費用                   |
        |  3 | 2019-03-31 |     000116 | Income                             | 1.07791e+09 | 收益                         |
        |  4 | 2019-03-31 |     000116 | IncomeAfterTaxes                   | 2.74322e+08 | 本期淨利（淨損）             |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            type: str, # 類別
            value: float64, # 數值
            origin_name: str # 原始名稱
        }
        ```

----------------------------------
#### 資產負債表 TaiwanStockBalanceSheet

- 資料區間：1989-03-31 ~ now
- 資料涵蓋：上市、上櫃、興櫃、公開發行公司，以 `stock_id` 區分（可搭配 `TaiwanStockInfo` 查詢市場別）
- 資料維護紀錄：[查看 TaiwanStockBalanceSheet 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockBalanceSheet)

??? note "金額單位、幣別與 `_per` 欄位"
    - **幣別／單位**：所有公司一律以**新台幣**列示（含 KY 外國公司），`value` 為**元**（財報原始單位新台幣千元，本表已乘以 1000）。
    - **時點值**：資產負債表為各季末當日的餘額，沒有單季／累計之分。
    - **各季數值**：與公開資訊觀測站該季財報相同，不採用隔年財報比較欄的重編數字。
    - **`_per` 結尾的 `type`**（例如 `TotalAssets_per`）：該科目占資產總額的百分比，單位為 %，不是金額；`TotalAssets_per` 即為 100。

??? note "2011 年以前（舊制財報）的科目"
    - **報表別**：2011 年（含）以前各季為個別報表，2012 年起為 IFRS 合併報表（少數 2011 年已採用 IFRS 的公司，依其該季財報格式列示）。
    - **科目**：1989 ~ 2011 各季提供舊制財報的主要科目，共 13 個 `type`：`CashAndCashEquivalents`、`CurrentAssets`、`PropertyPlantAndEquipment`、`IntangibleAssets`、`TotalAssets`、`CurrentLiabilities`、`BondsPayable`、`Liabilities`、`CapitalStock`、`CapitalSurplus`、`RetainedEarnings`、`NoncontrollingInterests`、`Equity`；個別公司只列出該季財報有揭露的科目。
    - **`origin_name`**：為舊制財報的科目名稱（例如「固定資產」「股東權益總計」）。
    - **沒有 `_per` 欄位**：舊制財報期間不提供 `_per` 結尾的百分比 `type`。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_balance_sheet(
            stock_id="2330",
            start_date='2019-03-31',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockBalanceSheet",
            "data_id": "2330",
            "start_date": "2019-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockBalanceSheet",
                data_id="2330",
                start_date= "2019-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_stock_balance_sheet(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id | type                                       |       value | origin_name          |
        |---:|:-----------|-----------:|:-------------------------------------------|------------:|:---------------------|
        |  0 | 2019-03-31 |       2330 | AccountsPayable                            | 2.71009e+10 | 應付帳款             |
        |  1 | 2019-03-31 |       2330 | AccountsPayable_per                        | 1.24        | 應付帳款             |
        |  2 | 2019-03-31 |       2330 | AccountsPayableToRelatedParties            | 5.60941e+08 | 應付帳款－關係人     |
        |  3 | 2019-03-31 |       2330 | AccountsPayableToRelatedParties_per        | 0.03        | 應付帳款－關係人     |
        |  4 | 2019-03-31 |       2330 | AccountsReceivableDuefromRelatedPartiesNet | 3.09821e+08 | 應收帳款－關係人淨額 |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            type: str, # 類別
            value: float64, # 數值
            origin_name: str # 原始名稱
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_balance_sheet(
            start_date='2019-03-31',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockBalanceSheet",
            "start_date": "2019-03-31",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockBalanceSheet",
                start_date= "2019-03-31"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id | type                                           |       value | origin_name          |
        |---:|:-----------|-----------:|:-----------------------------------------------|------------:|:---------------------|
        |  0 | 2019-03-31 |       1101 | AccountsPayable                                | 7.84411e+09 | 應付帳款             |
        |  1 | 2019-03-31 |       1101 | AccountsPayable_per                            | 2.15        | 應付帳款             |
        |  2 | 2019-03-31 |       1101 | AccountsReceivableDuefromRelatedPartiesNet     | 2.64638e+08 | 應收帳款－關係人淨額 |
        |  3 | 2019-03-31 |       1101 | AccountsReceivableDuefromRelatedPartiesNet_per | 0.07        | 應收帳款－關係人淨額 |
        |  4 | 2019-03-31 |       1101 | AccountsReceivableNet                          | 8.3396e+09  | 應收帳款淨額         |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            type: str, # 類別
            value: float64, # 數值
            origin_name: str # 原始名稱
        }
        ```

----------------------------------
#### 現金流量表 TaiwanStockCashFlowsStatement

- 資料區間：2008-06-01 ~ now
- 資料涵蓋：上市、上櫃、興櫃公司，以 `stock_id` 區分（可搭配 `TaiwanStockInfo` 查詢市場別）
- 資料維護紀錄：[查看 TaiwanStockCashFlowsStatement 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockCashFlowsStatement)

??? note "金額單位、幣別與年初至今累計值"
    - **幣別／單位**：所有公司一律以**新台幣**列示（含 KY 外國公司），`value` 為**元**（財報原始單位新台幣千元，本表已乘以 1000）。
    - **年初至今累計**：與綜合損益表不同，本表**沒有**換算成單季，各季存放的是財報上**年初至該季的累計數**；12-31 即為全年數字。以 2330 2024 年 `CashFlowsFromOperatingActivities` 為例，四季依序為 4,363 / 8,140 / 12,060 / 18,262 億元。需要單季值時，請將同一年度相鄰兩季相減（Q1 不需相減）。
    - **各季數值**：與公開資訊觀測站該季財報相同，不採用隔年財報比較欄的重編數字。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_cash_flows_statement(
            stock_id="2330",
            start_date='2019-03-31',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockCashFlowsStatement",
            "data_id": "2330",
            "start_date": "2019-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockCashFlowsStatement",
                data_id="2330",
                start_date= "2019-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_stock_cash_flows_statement(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       |   stock_id | type                              |        value | origin_name                      |
        |---:|:-----------|-----------:|:----------------------------------|-------------:|:---------------------------------|
        |  0 | 2019-03-31 |       2330 | HedgingFinancialLiabilities       | -2.27383e+08 | 除列避險之金融負債               |
        |  1 | 2019-03-31 |       2330 | CashFlowsFromOperatingActivities  |  1.5267e+11  | 營業活動之淨現金流入（流出）     |
        |  2 | 2019-03-31 |       2330 | CashProvidedByInvestingActivities | -6.41885e+10 | 投資活動之淨現金流入(流出)       |
        |  3 | 2019-03-31 |       2330 | CashBalancesIncrease              |  6.78559e+10 | 本期現金及約當現金增加（減少）數 |
        |  4 | 2019-03-31 |       2330 | NetIncomeBeforeTax                |  6.81817e+10 | 本期稅前淨利（淨損）             |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            type: str, # 類別
            value: float64, # 數值
            origin_name: str # 原始名稱
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_cash_flows_statement(
            start_date='2019-03-31',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockCashFlowsStatement",
            "start_date": "2019-03-31",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockCashFlowsStatement",
                start_date= "2019-03-31"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id | type                              |        value | origin_name                |
        |---:|:-----------|-----------:|:----------------------------------|-------------:|:---------------------------|
        |  0 | 2019-03-31 |       1101 | DecreaseInShortTermLoans          |  7.59053e+09 | 短期借款減少               |
        |  1 | 2019-03-31 |       1101 | ReceivableIncrease                | -1.15069e+08 | 應收帳款(增加)減少         |
        |  2 | 2019-03-31 |       1101 | PropertyAndPlantAndEquipment      | -1.48367e+09 | 取得不動產、廠房及設備     |
        |  3 | 2019-03-31 |       1101 | NetIncomeBeforeTax                |  5.6035e+09  | 本期稅前淨利（淨損）       |
        |  4 | 2019-03-31 |       1101 | CashProvidedByInvestingActivities | -4.31058e+09 | 投資活動之淨現金流入(流出) |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            type: str, # 類別
            value: float64, # 數值
            origin_name: str # 原始名稱
        }
        ```

----------------------------------
#### 股利政策表 TaiwanStockDividend

- 資料區間：2005-05-01 ~ now
- 資料維護紀錄：[查看 TaiwanStockDividend 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDividend)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_dividend(
            stock_id="2330",
            start_date='2019-03-31',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockDividend",
            "data_id": "2330",
            "start_date": "2019-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockStockDividend",
                data_id="2330",
                start_date= "2019-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_stock_dividend(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       |   stock_id | year       |   StockEarningsDistribution |   StockStatutorySurplus | StockExDividendTradingDate   |   TotalEmployeeStockDividend |   TotalEmployeeStockDividendAmount |   RatioOfEmployeeStockDividendOfTotal |   RatioOfEmployeeStockDividend |   CashEarningsDistribution |   CashStatutorySurplus | CashExDividendTradingDate   | CashDividendPaymentDate   |   TotalEmployeeCashDividend |   TotalNumberOfCashCapitalIncrease |   CashIncreaseSubscriptionRate |   CashIncreaseSubscriptionpRrice |   RemunerationOfDirectorsAndSupervisors |   ParticipateDistributionOfTotalShares | AnnouncementDate   | AnnouncementTime   |
        |---:|:-----------|-----------:|:-----------|----------------------------:|------------------------:|:-----------------------------|-----------------------------:|-----------------------------------:|--------------------------------------:|-------------------------------:|---------------------------:|-----------------------:|:----------------------------|:--------------------------|----------------------------:|-----------------------------------:|-------------------------------:|---------------------------------:|----------------------------------------:|---------------------------------------:|:-------------------|:-------------------|
        |  0 | 2019-06-30 |       2330 | 107年      |                           0 |                       0 |                              |                            0 |                                  0 |                                     0 |                              0 |                        8   |                      0 | 2019-06-24                  | 2019-07-18                |                           0 |                                  0 |                              0 |                                0 |                                       0 |                            2.59304e+10 | 2019-06-06         | 15:47:30           |
        |  1 | 2019-09-25 |       2330 | 108年第1季 |                           0 |                       0 |                              |                            0 |                                  0 |                                     0 |                              0 |                        2   |                      0 | 2019-09-19                  | 2019-10-17                |                           0 |                                  0 |                              0 |                                0 |                                       0 |                            2.59304e+10 | 2019-07-09         | 18:33:02           |
        |  2 | 2019-12-25 |       2330 | 108年第2季 |                           0 |                       0 |                              |                            0 |                                  0 |                                     0 |                              0 |                        2.5 |                      0 | 2019-12-19                  | 2020-01-16                |                           0 |                                  0 |                              0 |                                0 |                                       0 |                            2.59304e+10 | 2019-08-14         | 15:27:02           |
        |  3 | 2020-03-25 |       2330 | 108年第3季 |                           0 |                       0 |                              |                            0 |                                  0 |                                     0 |                              0 |                        2.5 |                      0 | 2020-03-19                  | 2020-04-16                |                           0 |                                  0 |                              0 |                                0 |                                       0 |                            2.59304e+10 | 2019-11-14         | 17:01:07           |
        |  4 | 2020-06-24 |       2330 | 108年第4季 |                           0 |                       0 |                              |                            0 |                                  0 |                                     0 |                              0 |                        2.5 |                      0 | 2020-06-18                  | 2020-07-16                |                           0 |                                  0 |                              0 |                                0 |                                       0 |                            2.59304e+10 | 2020-02-14         | 15:10:50           |
    === "Schema"
        ```
        {
            date: str, # 權利分派基準日
            stock_id: str, # 股票代碼
            year: str, # 股利所屬年度
            StockEarningsDistribution: float64, # 股票股利:盈餘轉增資配股
            StockStatutorySurplus: float64, # 股票股利:法定盈餘公積資本公積轉增資配股
            StockExDividendTradingDate: str, # 除權交易日
            TotalEmployeeStockDividend: float64, # 員工配股
            TotalEmployeeStockDividendAmount: float64, # 員工配股金額
            RatioOfEmployeeStockDividendOfTotal: float64, # 配股總股數佔盈餘配股總股數之比例
            RatioOfEmployeeStockDividend: float64, # 員工紅利配股率
            CashEarningsDistribution: float64, # 現金股利:盈餘轉增資配股
            CashStatutorySurplus: float64, # 現金股利:法定盈餘公積資本公積轉增資配股
            CashExDividendTradingDate: str, # 除息交易日
            CashDividendPaymentDate: str, # 現金股利發放日
            TotalEmployeeCashDividend: float64, # 員工紅利總金額
            TotalNumberOfCashCapitalIncrease: float64, # 現金增資總股數
            CashIncreaseSubscriptionRate: float64, # 現金增資認股比率
            CashIncreaseSubscriptionpRrice: float64, # 現金增資認購價
            RemunerationOfDirectorsAndSupervisors: float64, # 董監酬勞
            ParticipateDistributionOfTotalShares: float64, # 參加分派總股數
            AnnouncementDate: str, # 公告日期
            AnnouncementTime: str # 公告時間
        }
        ```



#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_dividend(
            start_date='2025-10-06',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockDividend",
            "start_date": "2025-10-06",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockStockDividend",
                start_date= "2025-10-06"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id | year   |   StockEarningsDistribution |   StockStatutorySurplus | StockExDividendTradingDate   |   TotalEmployeeStockDividend |   TotalEmployeeStockDividendAmount |   RatioOfEmployeeStockDividendOfTotal |   RatioOfEmployeeStockDividend |   CashEarningsDistribution |   CashStatutorySurplus | CashExDividendTradingDate   | CashDividendPaymentDate   |   TotalEmployeeCashDividend |   TotalNumberOfCashCapitalIncrease |   CashIncreaseSubscriptionRate |   CashIncreaseSubscriptionpRrice |   RemunerationOfDirectorsAndSupervisors |   ParticipateDistributionOfTotalShares | AnnouncementDate   | AnnouncementTime   |
        |---:|:-----------|-----------:|:-------|----------------------------:|------------------------:|:-----------------------------|-----------------------------:|-----------------------------------:|--------------------------------------:|-------------------------------:|---------------------------:|-----------------------:|:----------------------------|:--------------------------|----------------------------:|-----------------------------------:|-------------------------------:|---------------------------------:|----------------------------------------:|---------------------------------------:|:-------------------|:-------------------|
        |  0 | 2025-10-06 |       2540 | 113年  |                           3 |                0.999999 | 2025-09-30                   |                            0 |                                  0 |                                     0 |                              0 |                        0.4 |                    0.6 | 2025-09-30                  | 2025-10-31                |                           0 |                              0     |                           0    |                              0   |                                       0 |                            6.7491e+08  | 2025-09-12         | 17:35:32           |
        |  1 | 2025-10-06 |       3312 | 不適用 |                           0 |                0        | 2025-09-30                   |                            0 |                                  0 |                                     0 |                              0 |                        0   |                    0   |                             |                           |                           0 |                              2e+07 |                           9.84 |                             39.8 |                                       0 |                            1.62627e+08 | 2025-09-22         | 16:52:52           |
    === "Schema"
        ```
        {
            date: str, # 權利分派基準日
            stock_id: str, # 股票代碼
            year: str, # 股利所屬年度
            StockEarningsDistribution: float64, # 股票股利:盈餘轉增資配股
            StockStatutorySurplus: float64, # 股票股利:法定盈餘公積資本公積轉增資配股
            StockExDividendTradingDate: str, # 除權交易日
            TotalEmployeeStockDividend: float64, # 員工配股
            TotalEmployeeStockDividendAmount: float64, # 員工配股金額
            RatioOfEmployeeStockDividendOfTotal: float64, # 配股總股數佔盈餘配股總股數之比例
            RatioOfEmployeeStockDividend: float64, # 員工紅利配股率
            CashEarningsDistribution: float64, # 現金股利:盈餘轉增資配股
            CashStatutorySurplus: float64, # 現金股利:法定盈餘公積資本公積轉增資配股
            CashExDividendTradingDate: str, # 除息交易日
            CashDividendPaymentDate: str, # 現金股利發放日
            TotalEmployeeCashDividend: float64, # 員工紅利總金額
            TotalNumberOfCashCapitalIncrease: float64, # 現金增資總股數
            CashIncreaseSubscriptionRate: float64, # 現金增資認股比率
            CashIncreaseSubscriptionpRrice: float64, # 現金增資認購價
            RemunerationOfDirectorsAndSupervisors: float64, # 董監酬勞
            ParticipateDistributionOfTotalShares: float64, # 參加分派總股數
            AnnouncementDate: str, # 公告日期
            AnnouncementTime: str # 公告時間
        }
        ```

----------------------------------
#### 除權除息結果表 TaiwanStockDividendResult

- 資料區間：2003-05-01 ~ now
- 資料維護紀錄：[查看 TaiwanStockDividendResult 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDividendResult)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_dividend_result(
            stock_id="2330",
            start_date='2019-03-31',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockDividendResult",
            "data_id": "2330",
            "start_date": "2019-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockDividendResult",
                data_id="2330",
                start_date= "2019-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_stock_dividend_result(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       |   stock_id |   before_price |   after_price |   stock_and_cache_dividend | stock_or_cache_dividend   |   max_price |   min_price |   open_price |   reference_price |
        |---:|:-----------|-----------:|---------------:|--------------:|---------------------------:|:--------------------------|------------:|------------:|-------------:|------------------:|
        |  0 | 2019-06-24 |       2330 |          248.5 |         240.5 |                        8   | 息                        |       264.5 |       216.5 |        240.5 |             240.5 |
        |  1 | 2019-09-19 |       2330 |          267   |         265   |                        2   | 息                        |       291.5 |       238.5 |        265   |             265   |
        |  2 | 2019-12-19 |       2330 |          344.5 |         342   |                        2.5 | 息                        |       376   |       308   |        342   |             342   |
        |  3 | 2020-03-19 |       2330 |          260   |         257.5 |                        2.5 | 息                        |       283   |       232   |        257.5 |             257.5 |
        |  4 | 2020-06-18 |       2330 |          315   |         312.5 |                        2.5 | 息                        |       343.5 |       281.5 |        312.5 |             312.5 |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            before_price: float32, # 除權息前收盤價
            after_price: float32, # 除權息參考價（交易所公布值，非實際成交價）
            stock_and_cache_dividend: float32, # 權息值
            stock_or_cache_dividend: str, # 權/息（上市：權、息、權息；上櫃：除權、除息、除權息）
            max_price: float32, # 漲停價格
            min_price: float32, # 跌停價格
            open_price: float32, # 開盤競價基準（交易所公布值，非實際開盤價）
            reference_price: float32 # 減除股利參考價
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_dividend_result(
            start_date='2019-06-24',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockDividendResult",
            "start_date": "2019-06-24",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockDividendResult",
                start_date= "2019-06-24"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```
!!! output
    === "DataFrame"
        |    | date       | stock_id   |   before_price |   after_price |   stock_and_cache_dividend | stock_or_cache_dividend   |   max_price |   min_price |   open_price |   reference_price |
        |---:|:-----------|:-----------|---------------:|--------------:|---------------------------:|:--------------------------|------------:|------------:|-------------:|------------------:|
        |  0 | 2019-06-24 | 00697B     |          42.48 |         42.21 |                       0.27 | 除息                      |     9999.95 |        0.01 |        42.21 |             42.21 |
        |  1 | 2019-06-24 | 00751B     |          46.05 |         45.46 |                       0.59 | 除息                      |     9999.95 |        0.01 |        45.46 |             45.46 |
        |  2 | 2019-06-24 | 1707       |         220    |        213.5  |                       6.5  | 息                        |      234.5  |      192.5  |       213.5  |            213.5  |
        |  3 | 2019-06-24 | 1711       |          17    |         16.5  |                       0.5  | 息                        |       18.15 |       14.85 |        16.5  |             16.5  |
        |  4 | 2019-06-24 | 1906       |          13.55 |         13.05 |                       0.5  | 息                        |       14.35 |       11.75 |        13.05 |             13.05 |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            before_price: float32, # 除權息前收盤價
            after_price: float32, # 除權息參考價（交易所公布值，非實際成交價）
            stock_and_cache_dividend: float32, # 權息值
            stock_or_cache_dividend: str, # 權/息（上市：權、息、權息；上櫃：除權、除息、除權息）
            max_price: float32, # 漲停價格
            min_price: float32, # 跌停價格
            open_price: float32, # 開盤競價基準（交易所公布值，非實際開盤價）
            reference_price: float32 # 減除股利參考價
        }
        ```

----------------------------------
#### 月營收表 TaiwanStockMonthRevenue

- 資料區間：2002-02-01 ~ now
- 資料涵蓋：上市、上櫃、興櫃公司，以 `stock_id` 區分（可搭配 `TaiwanStockInfo` 查詢市場別）
- 已下市公司：2013 年以後下市的公司收錄至下市為止（例：2311、2325 至 2018-05）
- 資料維護紀錄：[查看 TaiwanStockMonthRevenue 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockMonthRevenue)

??? note "`create_time` 自 2026-04-21 起才有值，且代表進入 FinMind 資料庫的時間"
    `create_time` 是**該筆月營收進入 FinMind 資料庫的日期**（YYYY-MM-DD），自 **2026-04-21** 起才開始記錄，在此之前的歷史資料**沒有** `create_time`，該欄位為空字串。

    因此它**不等於公司在公開資訊觀測站的正式公告時間**，僅能視為 FinMind 觀察到該筆資料的時間。不過 FinMind 一天內會多次收集月營收資料，理論上與公告時間不會有明顯差距，仍可作為「這筆營收大約何時公布」的近似參考。

    另外，2026-04-21（欄位啟用當天）寫入的列，`create_time` 一律為 2026-04-21，是欄位啟用時的初始值，不代表那幾筆營收是在該日公告。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_month_revenue(
            stock_id="2330",
            start_date='2019-03-31',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockMonthRevenue",
            "data_id": "2330",
            "start_date": "2019-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockMonthRevenue",
                data_id="2330",
                start_date= "2019-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_stock_month_revenue(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       |   stock_id | country   |     revenue |   revenue_month |   revenue_year | create_time |
        |---:|:-----------|-----------:|:----------|------------:|----------------:|---------------:|:------------|
        |  0 | 2019-04-01 |       2330 | Taiwan    | 79721587000 |               3 |           2019 |             |
        |  1 | 2019-05-01 |       2330 | Taiwan    | 74693615000 |               4 |           2019 |             |
        |  2 | 2019-06-01 |       2330 | Taiwan    | 80436931000 |               5 |           2019 |             |
        |  3 | 2019-07-01 |       2330 | Taiwan    | 85867929000 |               6 |           2019 |             |
        |  4 | 2019-08-01 |       2330 | Taiwan    | 84757724000 |               7 |           2019 |             |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            country: str, # 國家
            revenue: int64, # 營收
            revenue_month: int64, # 營收月份
            revenue_year: int64, # 營收年份
            create_time: str # 建立時間 (YYYY-MM-DD)，2026-04-21 起才記錄，舊歷史資料為空字串
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_month_revenue(
            start_date='2019-04-01',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockMonthRevenue",
            "start_date": "2019-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockMonthRevenue",
                start_date= "2019-01-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id | country   |     revenue |   revenue_month |   revenue_year | create_time |
        |---:|:-----------|-----------:|:----------|------------:|----------------:|---------------:|:------------|
        |  0 | 2019-05-01 |       1101 | Taiwan    | 10596314000 |               4 |           2019 |             |
        |  1 | 2019-05-01 |       1102 | Taiwan    |  8434811000 |               4 |           2019 |             |
        |  2 | 2019-05-01 |       1103 | Taiwan    |   160751000 |               4 |           2019 |             |
        |  3 | 2019-05-01 |       1104 | Taiwan    |   418992000 |               4 |           2019 |             |
        |  4 | 2019-05-01 |       1108 | Taiwan    |   323834000 |               4 |           2019 |             |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            country: str, # 國家
            revenue: int64, # 營收
            revenue_month: int64, # 營收月份
            revenue_year: int64, # 營收年份
            create_time: str # 建立時間 (YYYY-MM-DD)，2026-04-21 起才記錄，舊歷史資料為空字串
        }
        ```
----------------------------------
#### 減資恢復買賣參考價格 TaiwanStockCapitalReductionReferencePrice

- 資料區間：2011-01-01 ~ now
- 資料維護紀錄：[查看 TaiwanStockCapitalReductionReferencePrice 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockCapitalReductionReferencePrice)

??? note "data_id（股票代碼）非必填"
    省略 `data_id`、只帶日期區間，即回傳該區間內**所有**股票的減資恢復買賣參考價格。此不帶 `data_id` 的全市場查詢限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員；免費會員請帶 `data_id` 查詢個股。

!!! example
    === "Python"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockCapitalReductionReferencePrice",
            "data_id": "2327",
            "start_date": "2010-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

                date stock_id  ClosingPriceonTheLastTradingDay  PostReductionReferencePrice  LimitUp  LimitDown  OpeningReferencePrice  ExrightReferencePrice ReasonforCapitalReduction
        0  2013-09-18     2327                            10.20                        10.28    10.95       9.57                   10.3                   -1.0               Cash refund
        1  2014-10-09     2327                            22.05                        49.82    53.30      46.35                   49.8                   -1.0               Cash refund
        2  2016-08-15     2327                            54.80                        65.96    72.50      59.40                   66.0                   -1.0               Cash refund
        3  2017-08-18     2327                           120.50                       168.13   184.50     151.50                  168.0                   -1.0               Cash refund
        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockCapitalReductionReferencePrice",
                data_id="2327",
                start_date= "2010-01-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

                date stock_id  ClosingPriceonTheLastTradingDay  PostReductionReferencePrice  LimitUp  LimitDown  OpeningReferencePrice  ExrightReferencePrice ReasonforCapitalReduction
        1  2013-09-18     2327                            10.20                        10.28    10.95       9.57                   10.3                   -1.0               Cash refund
        2  2014-10-09     2327                            22.05                        49.82    53.30      46.35                   49.8                   -1.0               Cash refund
        3  2016-08-15     2327                            54.80                        65.96    72.50      59.40                   66.0                   -1.0               Cash refund
        4  2017-08-18     2327                           120.50                       168.13   184.50     151.50                  168.0                   -1.0               Cash refund
        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_stock_capital_reduction_reference_price(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```



----------------------------------
#### 台灣股價市值表 TaiwanStockMarketValue (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2004-01-01 ~ now
- 資料更新時間 **星期一至五 23:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockMarketValue 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockMarketValue)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_market_value(
            stock_id='2330',
            start_date='2023-01-01',
            end_date='2024-01-01'
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockMarketValue",
            "data_id": "2330",
            "start_date": "2023-01-01",
            "end_date": "2024-01-01",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
            response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockMarketValue",
                data_id= "2330",
                start_date= "2023-01-01",
                end_date= "2024-01-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id |   market_value |
        |---:|:-----------|-----------:|-----------------:|
        |  0 | 2023-01-03 |       2330 |         1.174646e+13 |
        |  1 | 2023-01-04 |       2330 |         1.165571e+13 |
        |  2 | 2023-01-05 |       2330 |         1.188908e+13 |
        |  3 | 2023-01-06 |       2330 |         1.188908e+13 |
        |  4 | 2023-01-09 |       2330 |         1.247251e+13 |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            market_value: int64 # 市值
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_daily(
            start_date='2023-01-03',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockMarketValue",
            "start_date": "2023-01-03",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockMarketValue",
                start_date= "2023-01-03"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id |     market_value |
        |---:|:-----------|-----------:|-----------------:|
        |  0 | 2023-01-03 |       0050 |     2.561094e+11 |
        |  1 | 2023-01-03 |       0051 |     7.967000e+08 |
        |  2 | 2023-01-03 |       0052 |     5.644650e+09 |
        |  3 | 2023-01-03 |       0053 |     2.611218e+08 |
        |  4 | 2023-01-03 |       0055 |     1.625804e+09 |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            market_value: int64 # 市值
        }
        ```


----------------------------------
#### 台灣股票下市櫃表 TaiwanStockDelisting

- 資料區間：1995-09-23 ~ now
- 資料更新時間 **星期一至五 23:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockDelisting 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDelisting)

??? note "市場別、下市原因、轉市場日、下市日來源"
    - **一個代號一列**：同一代號多次終止時，`date` 為最後一次離開一般交易的日期。終止上市後轉到櫃買管理股票交易的公司，`date` 為終止上市日。
    - `market`：終止掛牌的市場，`twse` 為終止上市、`tpex` 為終止上櫃，值與 `TaiwanStockInfo` 的 `type` 相同。
    - `reason`：終止上櫃的官方原因分類，共 7 種：被合併或參與股份轉換而終止上櫃之公司、參與轉換設立金控而終止上櫃之公司、轉上市而終止上櫃之公司、取消第二類股時，轉列興櫃或公開發行公司、因有拒絕往來或退票紀錄而終止上櫃之公司、因其他原因終止上櫃者、管理股票終止上櫃者。證交所終止上市清單未提供原因，`market` 為 `twse` 的列 `reason` 為空字串。
    - `transfer_date`：由上櫃轉上市的日期。`reason` 為「轉上市而終止上櫃之公司」的列即為 `date`（早期轉上市的公司多換用新代號，舊代號從此不再交易）；終止上市前曾由上櫃轉上市的公司為當時的轉上市日。沒有轉市場的列為空字串。
    - `date_source`：`official` 為證交所終止上市、櫃買終止上櫃官方清單的日期；`estimated` 為官方清單未列（如部分 ETF、少數已下市公司），以最後交易日推估的日期。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_delisting()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockDelisting",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockDelisting"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_stock_delisting(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       |   stock_id | stock_name   | market   | reason                             | transfer_date   | date_source   |
        |---:|:-----------|-----------:|:-------------|:---------|:-----------------------------------|:----------------|:--------------|
        |  0 | 2026-03-27 |       3454 | 晶睿         | twse     |                                    | 2011-07-22      | official      |
        |  1 | 2006-06-26 |       1408 | 中興紡織     | twse     |                                    |                 | official      |
        |  2 | 2002-08-26 |       4901 | 台灣大哥大   | tpex     | 轉上市而終止上櫃之公司             | 2002-08-26      | official      |
        |  3 | 2022-04-29 |       8406 | 金可-KY      | tpex     | 被合併或參與股份轉換而終止上櫃之公司 |                 | official      |
        |  4 | 2014-09-18 |       5326 | 漢磊         | tpex     |                                    |                 | estimated     |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            stock_name: str, # 股票名稱
            market: str, # 市場別
            reason: str, # 下市原因
            transfer_date: str, # 轉市場日
            date_source: str # 下市日來源
        }
        ```


----------------------------------
#### 台股市值比重表 TaiwanStockMarketValueWeight (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2024-10-30 ~ now
- 資料更新時間 **每月1,2,3,28,29,30,31 23:45**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockMarketValueWeight 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockMarketValueWeight)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_market_value_weight(
            stock_id='2330',
            start_date='2024-01-01',
            end_date='2025-01-01'
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockMarketValueWeight",
            "data_id": "2330",
            "start_date": "2024-01-01",
            "end_date": "2025-01-01",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockMarketValueWeight",
                data_id= "2330",
                start_date= "2024-01-01",
                end_date= "2025-01-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | rank |  stock_id  |  stock_name |  weight_per  |    date     |   type  |
        |---:|:-----|-----------:|------------:|-------------:|------------:|--------:|
        |  0 |   1  |    2330    |   台積電     |    36.8397   | 2024-10-30  |   twse  |
    === "Schema"
        ```
        {
            rank: int64, # 排名
            stock_id: str, # 股票代碼
            stock_name: str, # 股票名稱
            weight_per: float32, # 權重百分比
            date: str, # 日期
            type: str # 上市(twse)/上櫃(tpex)
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_market_value_weight(
            start_date='2024-10-30',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockMarketValueWeight",
            "start_date": "2024-10-30",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockMarketValueWeight",
                start_date= "2024-10-30"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | rank  |  stock_id  |  stock_name |  weight_per  |    date     |   type  |
        |---:|:------|-----------:|------------:|-------------:|------------:|--------:|
        |  0 |   43  |    1101    |   台泥       |    0.3327    | 2024-10-30  |   twse  |
        |  0 |   63  |    1102    |   亞泥       |    0.2282    | 2024-10-30  |   twse  |
        |  0 |   394 |    1103    |   嘉泥       |    0.0192    | 2024-10-30  |   twse  |
        |  0 |   305 |    1104    |   環泥       |    0.0286    | 2024-10-30  |   twse  |
        |  0 |   651 |    1108    |   幸福       |    0.0082    | 2024-10-30  |   twse  |
    === "Schema"
        ```
        {
            rank: int64, # 排名
            stock_id: str, # 股票代碼
            stock_name: str, # 股票名稱
            weight_per: float32, # 權重百分比
            date: str, # 日期
            type: str # 上市(twse)/上櫃(tpex)
        }
        ```


----------------------------------
#### 台股分割後參考價 TaiwanStockSplitPrice

- 提供台股分割後參考價。
- 資料更新時間-星期一至五 18:00，實際更新時間以 API 資料為主。
- 資料維護紀錄：[查看 TaiwanStockSplitPrice 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockSplitPrice)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_split_price()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockSplitPrice",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockSplitPrice"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       | stock_id   | type   |   before_price |   after_price |   max_price |   min_price |   open_price |
        |---:|:-----------|:-----------|:-------|---------------:|--------------:|------------:|------------:|-------------:|
        |  0 | 2024-12-11 | 00632R     | 反分割 |           3.28 |         22.96 |       25.25 |       20.67 |        22.96 |
        |  1 | 2025-02-19 | 00676R     | 反分割 |           2.04 |         12.23 |       13.45 |       11.01 |        12.23 |
        |  2 | 2025-06-11 | 00663L     | 分割   |         170.15 |         24.3  |       29.16 |       19.44 |        24.3  |
        |  3 | 2025-06-18 | 0050       | 分割   |         188.65 |         47.16 |       51.85 |       42.45 |        47.16 |
    === "Schema"
        ```
        {
            date: str, # 分割日期
            stock_id: str, # 股票代碼
            type: str, # 分割類型
            before_price: float, # 分割前價格
            after_price: float, # 分割後價格
            max_price: float, # 分割後最高價
            min_price: float, # 分割後最低價
            open_price: float # 分割後開盤價
        }
        ```

----------------------------------
#### 台灣股票變更面額恢復買賣參考價格 TaiwanStockParValueChange

- 資料區間：2019-09-09 ~ now
- 資料維護紀錄：[查看 TaiwanStockParValueChange 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockParValueChange)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_par_value_change(
            start_date='2020-01-01',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockParValueChange",
            "start_date": "2020-01-01",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockParValueChange",
                start_date= "2020-01-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id | stock_name   | before_close | after_ref_close | after_ref_max | after_ref_min | after_ref_open |
        |---:|:-----------|-----------:|-------------:|-------------:|----------------:|-------------:|----------------:|-------------:|
        |  0 | 2020-08-17 |       8070 | 長華         |      190       |      19        |      20.9     |      17.1      |      19      |
        |  1 | 2021-10-18 |       6531 | 愛普         |      750       |     375        |     412.5     |     337.5      |     375      |
        |  2 | 2022-07-13 |       6415 | 矽力-K       |     2485       |     621.25     |     683       |     560        |     621      |
        |  3 | 2024-11-11 |       8476 | 台境         |       58.8     |      29.4      |      32.3     |      26.5      |      29.4    |
        |  4 | 2025-06-30 |       4763 | 材料-KY      |      885       |      88.5      |      97.3     |      79.7      |      88.5    |
    === "Schema"
        ```
        {
            date: str, # 日期
            stock_id: str, # 股票代碼
            stock_name: str, # 股票名稱
            before_close: float64, # 停止買賣前收盤價格
            after_ref_close: float64, # 恢復買賣參考價
            after_ref_max: float64, # 漲停價格
            after_ref_min: float64, # 跌停價格
            after_ref_open: float64 # 開盤競價基準
        }
        ```

----------------------------------
#### 台股財報與年報 PDF TaiwanStockFinancialReportFile (只限 [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 提供上市、上櫃、興櫃公司財務報告書與股東會年報的完整 PDF 檔案。
- 資料區間：財務報告書 2013-03-31 ~ now（2013 年第一季起，每季一份）；股東會年報 2013-12-31 ~ now（2013 年度起，每年一份）
- 透過 `/api/v4/storage_objects` 一次下載一個檔案，輸入 `data_id`（股票代號）、`year`（西元年）、`quarter`（季別 1～4）、`report_category`（報告類別），四者皆必填；不提供全市場下載。
- `quarter=1`～`3` 為該季財務報告書；`quarter=4` 有年度財務報告書（`financial_report`）與股東會年報（`annual_report`）。
- 資料維護紀錄：[查看 TaiwanStockFinancialReportFile 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockFinancialReportFile)

??? note "下載參數與回應"
    | 參數 | 說明 |
    |---|---|
    | `dataset` | `TaiwanStockFinancialReportFile` |
    | `data_id` | 股票代號，必填 |
    | `year` | 西元年，必填 |
    | `quarter` | 季別 1～4，必填 |
    | `report_category` | `financial_report`（財務報告書）或 `annual_report`（股東會年報），必填；`annual_report` 只有 `quarter=4` |

    - 回應為轉址，跟隨轉址即可下載檔案本身。
    - 下載檔名格式：`TaiwanStockFinancialReportFile_{data_id}_{date}_{report_category}.pdf`（`date` 為期間截止日，例如 `2025-12-31`）。
    - 該期沒有對應檔案時回傳 404。
    - 參數缺漏或不合法（例如 `quarter` 不是 1～4、`report_category` 不是上述兩值、`annual_report` 但 `quarter` 不是 4）時回傳 400。

??? note "提供的是 PDF 檔案，不是財報數字"
    本資料集提供的是報告 PDF 檔案。如需損益、資產負債、現金流量等財報數字，請使用 [綜合損益表 TaiwanStockFinancialStatements](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements)、[資產負債表 TaiwanStockBalanceSheet](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)、[現金流量表 TaiwanStockCashFlowsStatement](https://finmind.github.io/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement)。

??? note "收錄範圍"
    - 財務報告書（`financial_report`）每期一份中文版報告，以合併財務報告為主；沒有合併財務報告時，依序收錄個別、重編、個體財務報告。不含英文版。
    - 檔案多為 PDF；少數 2013 年財務報告來源僅提供 Word 檔，下載的檔案為 .doc 檔。
    - 股東會年報（`annual_report`）收錄中文版年報。
    - 部分年報 PDF 的文字層可能為亂碼或殘缺（來源檔本身如此），如需擷取文字可能需要使用 OCR。

??? note "使用範圍"
    檔案權利屬原發行公司，詳見[商業使用 Q&A](https://finmind.github.io/CommercialUse/)。

??? note "用 AI 直接讀財報（MCP）"
    使用 [FinMind MCP Server](https://finmind.github.io/tutor/ai/Mcp/#tools)（0.1.1 版起）時，不需要寫程式下載：直接問「台積電 2026 第二季財報附註裡的存貨組成是什麼？」，AI 會用 `download_financial_report` 下載這份 PDF、看目錄並讀出相關頁面。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        # 一次下載一個檔案，回傳檔案內容（bytes）；該期沒有檔案時會丟出例外
        content = api.taiwan_stock_financial_report_file_download(
            stock_id="2330",
            year=2025,
            quarter=4,
            report_category="annual_report",
        )
        with open("TaiwanStockFinancialReportFile_2330_2025-12-31_annual_report.pdf", "wb") as f:
            f.write(content)
        ```
    === "Python-request"
        ```python
        import requests

        url = "https://api.finmindtrade.com/api/v4/storage_objects"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockFinancialReportFile",
            "data_id": "2330",
            "year": 2025,
            "quarter": 4,
            "report_category": "annual_report",
        }
        # requests 預設會跟隨轉址，直接取得檔案本身
        resp = requests.get(url, headers=headers, params=parameter)
        resp.raise_for_status()  # 該期沒有檔案時為 404
        # 少數 2013 年財務報告為 Word 檔（.doc），其餘為 PDF
        ext = "doc" if resp.headers.get("Content-Type") == "application/msword" else "pdf"
        with open(f"TaiwanStockFinancialReportFile_2330_2025-12-31_annual_report.{ext}", "wb") as f:
            f.write(resp.content)

        ```
    === "R"
        ```R
        library(httr)

        url = 'https://api.finmindtrade.com/api/v4/storage_objects'
        token = "" # 參考登入，獲取金鑰
        # httr 預設會跟隨轉址，write_disk 直接把檔案寫到本機
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockFinancialReportFile",
                data_id= "2330",
                year= 2025,
                quarter= 4,
                report_category= "annual_report"
            ),
            add_headers(Authorization = paste("Bearer", token)),
            write_disk("TaiwanStockFinancialReportFile_2330_2025-12-31_annual_report.pdf", overwrite = TRUE)
        )
        stop_for_status(response) # 該期沒有檔案時為 404

        ```
    === "多期下載"
        ```python
        import requests

        url = "https://api.finmindtrade.com/api/v4/storage_objects"
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        quarter_end = {1: "03-31", 2: "06-30", 3: "09-30", 4: "12-31"}

        # 下載 2330 在 2024～2025 年各季財務報告書與年度股東會年報
        for year in [2024, 2025]:
            for quarter in [1, 2, 3, 4]:
                categories = ["financial_report"]
                if quarter == 4:
                    categories.append("annual_report")  # 股東會年報只有第四季
                for report_category in categories:
                    parameter = {
                        "dataset": "TaiwanStockFinancialReportFile",
                        "data_id": "2330",
                        "year": year,
                        "quarter": quarter,
                        "report_category": report_category,
                    }
                    resp = requests.get(url, headers=headers, params=parameter)
                    if resp.status_code == 404:
                        print(year, quarter, report_category, "該期沒有檔案")
                        continue
                    resp.raise_for_status()
                    ext = "doc" if resp.headers.get("Content-Type") == "application/msword" else "pdf"
                    file_name = (
                        f"TaiwanStockFinancialReportFile_2330_"
                        f"{year}-{quarter_end[quarter]}_{report_category}.{ext}"
                    )
                    with open(file_name, "wb") as f:
                        f.write(resp.content)
                    print(file_name, len(resp.content))

        ```
