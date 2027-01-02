
台湾株のファンダメンタルデータとして、次の 13 種類のデータセットを提供しています。

- [包括利益計算書 TaiwanStockFinancialStatements](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements)
- [貸借対照表 TaiwanStockBalanceSheet](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)
- [キャッシュフロー計算書 TaiwanStockCashFlowsStatement](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement)
- [配当方針 TaiwanStockDividend](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockdividend)
- [権利落ち・配当落ちの結果 TaiwanStockDividendResult](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockdividendresult)
- [月次売上高 TaiwanStockMonthRevenue](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockmonthrevenue)
- [減資後の売買再開基準価格 TaiwanStockCapitalReductionReferencePrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockcapitalreductionreferenceprice)
- [台湾株 時価総額 TaiwanStockMarketValue](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockmarketvaluebackersponsor)
- [台湾株 上場廃止一覧 TaiwanStockDelisting](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockdelisting)
- [台湾株 時価総額構成比 TaiwanStockMarketValueWeight](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockmarketvalueweightbackersponsor)
- [台湾株 株式分割後の基準価格 TaiwanStockSplitPrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstocksplitprice)
- [台湾株 額面変更後の売買再開基準価格 TaiwanStockParValueChange](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockparvaluechange)
- [台湾株 財務報告書・年次報告書 PDF TaiwanStockFinancialReportFile](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#pdf-taiwanstockfinancialreportfilesponsor-pro)

----------------------------------
#### 包括利益計算書 TaiwanStockFinancialStatements

- データ期間：1990-03-01 ~ now
- 対象：上場（TWSE）・店頭（TPEx）・興櫃（エマージング市場）の企業。`stock_id` で区別します（市場区分は `TaiwanStockInfo` で確認できます）
- データメンテナンス記録：[TaiwanStockFinancialStatements の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockFinancialStatements)

??? note "金額の単位、通貨、単四半期の計算方法"
    - **通貨**：KY の外国企業を含め、すべての企業を一律に**台湾ドル**で表示します。他の通貨はありません。
    - **単位**：`value` は**台湾ドル（1 台湾ドル単位）**です。財務報告の元の単位は千台湾ドルですが、本データでは 1000 を掛けて 1 台湾ドル単位に換算済みです。`EPS` は 1 株あたりの台湾ドルで、換算はしていません。
    - **単四半期の値**：`date` は四半期末日で、金額の科目はすべて**単四半期**の数値です。財務報告が公表するのは年初からその四半期までの累計値で、本データでは同一年度内で四半期ごとに差し引いています：Q1 = Q1 累計、Q2 = 上半期累計 − Q1 累計、Q3 = 第 3 四半期までの累計 − 上半期累計、Q4 = 通期 − 第 3 四半期までの累計。したがって、4 四半期を合計すると通期の数値になります。2330 を例にとると、2024 年の各四半期の `Revenue` は 5,926 / 6,735 / 7,597 / 8,685 億台湾ドルで、各四半期の 3 か月分の `TaiwanStockMonthRevenue` の合計と一致します。
    - **半期報告と年次報告のみを公表する企業**（多くは興櫃の企業）：その年度は 06-30、12-31 の 2 件のみで、06-30 は上半期の合計、12-31 は下半期の合計（通期 − 上半期）です。その年度に 03-31／09-30 の 2 件があるかどうかで判断できます。
    - **金融業**：銀行、金融持株会社、証券、保険の損益計算書の科目は一般の業種と異なります。たとえば金融持株会社の `Revenue` は「淨收益」（純収益）に対応します。各行に対応する元の科目名は `origin_name` フィールドで確認してください。
    - **収録範囲**：台湾預託証券（TDR、コードは 91 で始まる、例：9105）は本データセットの収録対象外で、検索すると空のデータを返します。`TaiwanStockInfo` の `industry_category`（TDR は「存託憑證」）で先に銘柄の種類を確認できます。

??? note "EPS は単四半期の値です。株式配当／分割があると遡及調整されるため、四半期の合計は累計 EPS と一致しないことがあります"
    本データの `EPS`（基本的 1 株当たり利益）は**単四半期**の数値で、各四半期には**その四半期の財務報告が公表された時点の値**を収録しています。

    IAS 33 により、無償の株式交付（株式配当）や株式分割のように対価を伴わない株数の変動については、**表示するすべての期間の加重平均株式数を遡及調整**する必要があります。そのため、ある四半期に株式配当があると、その四半期の財務報告ではそれ以前の各四半期の EPS も合わせて下方に調整されますが、本データでは公表済みの以前の値を書き換えません。その結果、**同一年度内でも四半期ごとに EPS の株数の基準が異なり、そのまま合計しても財務報告の累計 EPS とは一致しません**。

    3081（聯亞）の 2026 年を例にとると、同社は 2026-07-15 に権利落ちとなり、1 台湾ドルの株式配当（1,000 株につき 100 株、すなわち 10% の無償交付）を実施しました。本データの 2026 Q1 の `EPS` は **3.44**（Q1 財務報告の値、株式配当前の株数）、2026 Q2 は **4.62**（Q2 財務報告の値、遡及調整後の株数）で、合計は 8.06 です。一方、財務報告の上半期累計 EPS は **7.75** です。差は、Q1 の 3.44 が Q2 の財務報告で `3.44 ÷ 1.1 = 3.13` に遡及調整されたことによるもので、`3.13 + 4.62 = 7.75` となります。

    **推奨方法**：四半期をまたいで合計する場合は、`EPS` を直接足さず、`IncomeAfterTaxes`（当期純利益）を合計してから、同一の加重平均株式数で割ってください。上の例では `(317,515,000 + 468,487,000) 台湾ドル ÷ 約 101,420,000 株 = 7.75` となります。

    検索期間内に株式配当があったかどうかは、`TaiwanStockDividend` の `StockEarningsDistribution`（株式配当）フィールドで確認できます。上の例では、このフィールドの値は 1.0 です。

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            type: str, # 種類
            value: float64, # 数値
            origin_name: str # 元の科目名
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            type: str, # 種類
            value: float64, # 数値
            origin_name: str # 元の科目名
        }
        ```

----------------------------------
#### 貸借対照表 TaiwanStockBalanceSheet

- データ期間：1989-03-31 ~ now
- 対象：上場・店頭・興櫃・公開発行企業。`stock_id` で区別します（市場区分は `TaiwanStockInfo` で確認できます）
- データメンテナンス記録：[TaiwanStockBalanceSheet の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockBalanceSheet)

??? note "金額の単位、通貨と `_per` フィールド"
    - **通貨／単位**：すべての企業（KY の外国企業を含む）を一律に**台湾ドル**で表示し、`value` は **1 台湾ドル単位**です（財務報告の元の単位は千台湾ドルで、本データでは 1000 を掛けています）。
    - **時点の値**：貸借対照表は各四半期末日時点の残高であり、単四半期／累計の区別はありません。
    - **各四半期の数値**：公開情報観測站（MOPS）のその四半期の財務報告と同じです。翌年の財務報告の比較欄にある修正再表示後の数値は採用していません。
    - **`_per` で終わる `type`**（例：`TotalAssets_per`）：その科目が資産総額に占める比率で、単位は % です。金額ではありません。`TotalAssets_per` は 100 になります。

??? note "2011 年以前（旧制度の財務報告）の科目"
    - **報告書の種類**：2011 年（を含む）以前の各四半期は個別財務諸表、2012 年からは IFRS の連結財務諸表です（2011 年にすでに IFRS を採用していた一部の企業は、その四半期の財務報告の様式に従って表示しています）。
    - **科目**：1989 ~ 2011 の各四半期は、旧制度の財務報告の主要科目として次の 13 個の `type` を提供します：`CashAndCashEquivalents`、`CurrentAssets`、`PropertyPlantAndEquipment`、`IntangibleAssets`、`TotalAssets`、`CurrentLiabilities`、`BondsPayable`、`Liabilities`、`CapitalStock`、`CapitalSurplus`、`RetainedEarnings`、`NoncontrollingInterests`、`Equity`。各企業については、その四半期の財務報告で開示された科目のみを表示します。
    - **`origin_name`**：旧制度の財務報告の科目名です（例：「固定資產」「股東權益總計」）。
    - **`_per` フィールドはありません**：旧制度の財務報告の期間には、`_per` で終わる比率の `type` を提供していません。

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            type: str, # 種類
            value: float64, # 数値
            origin_name: str # 元の科目名
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            type: str, # 種類
            value: float64, # 数値
            origin_name: str # 元の科目名
        }
        ```

----------------------------------
#### キャッシュフロー計算書 TaiwanStockCashFlowsStatement

- データ期間：2008-06-01 ~ now
- 対象：上場（TWSE）・店頭（TPEx）・興櫃（エマージング市場）の企業。`stock_id` で区別します（市場区分は `TaiwanStockInfo` で確認できます）
- データメンテナンス記録：[TaiwanStockCashFlowsStatement の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockCashFlowsStatement)

??? note "金額の単位、通貨と年初からの累計値"
    - **通貨／単位**：すべての企業（KY の外国企業を含む）を一律に**台湾ドル**で表示し、`value` は **1 台湾ドル単位**です（財務報告の元の単位は千台湾ドルで、本データでは 1000 を掛けています）。
    - **年初からの累計**：包括利益計算書とは異なり、本データは単四半期に換算して**いません**。各四半期には、財務報告の**年初からその四半期までの累計値**を収録しており、12-31 が通期の数値です。2330 の 2024 年の `CashFlowsFromOperatingActivities` を例にとると、4 四半期は順に 4,363 / 8,140 / 12,060 / 18,262 億台湾ドルです。単四半期の値が必要な場合は、同一年度の隣り合う 2 つの四半期を差し引いてください（Q1 は差し引き不要）。
    - **各四半期の数値**：公開情報観測站（MOPS）のその四半期の財務報告と同じです。翌年の財務報告の比較欄にある修正再表示後の数値は採用していません。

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            type: str, # 種類
            value: float64, # 数値
            origin_name: str # 元の科目名
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            type: str, # 種類
            value: float64, # 数値
            origin_name: str # 元の科目名
        }
        ```

----------------------------------
#### 配当方針 TaiwanStockDividend

- データ期間：2005-05-01 ~ now
- データメンテナンス記録：[TaiwanStockDividend の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDividend)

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 権利確定の基準日
            stock_id: str, # 銘柄コード
            year: str, # 配当の対象年度
            StockEarningsDistribution: float64, # 株式配当：利益剰余金の資本組入れによる株式交付
            StockStatutorySurplus: float64, # 株式配当：法定準備金・資本剰余金の資本組入れによる株式交付
            StockExDividendTradingDate: str, # 権利落ち日
            TotalEmployeeStockDividend: float64, # 従業員への株式交付
            TotalEmployeeStockDividendAmount: float64, # 従業員への株式交付の金額
            RatioOfEmployeeStockDividendOfTotal: float64, # 株式交付総数が利益剰余金からの株式交付総数に占める比率
            RatioOfEmployeeStockDividend: float64, # 従業員賞与の株式交付率
            CashEarningsDistribution: float64, # 現金配当：利益剰余金からの配当
            CashStatutorySurplus: float64, # 現金配当：法定準備金・資本剰余金からの配当
            CashExDividendTradingDate: str, # 配当落ち日
            CashDividendPaymentDate: str, # 現金配当の支払日
            TotalEmployeeCashDividend: float64, # 従業員賞与の総額
            TotalNumberOfCashCapitalIncrease: float64, # 現金増資の総株数
            CashIncreaseSubscriptionRate: float64, # 現金増資の割当比率
            CashIncreaseSubscriptionpRrice: float64, # 現金増資の引受価格
            RemunerationOfDirectorsAndSupervisors: float64, # 取締役・監査役の報酬
            ParticipateDistributionOfTotalShares: float64, # 配当の対象となる総株数
            AnnouncementDate: str, # 公告日
            AnnouncementTime: str # 公告時刻
        }
        ```



#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 権利確定の基準日
            stock_id: str, # 銘柄コード
            year: str, # 配当の対象年度
            StockEarningsDistribution: float64, # 株式配当：利益剰余金の資本組入れによる株式交付
            StockStatutorySurplus: float64, # 株式配当：法定準備金・資本剰余金の資本組入れによる株式交付
            StockExDividendTradingDate: str, # 権利落ち日
            TotalEmployeeStockDividend: float64, # 従業員への株式交付
            TotalEmployeeStockDividendAmount: float64, # 従業員への株式交付の金額
            RatioOfEmployeeStockDividendOfTotal: float64, # 株式交付総数が利益剰余金からの株式交付総数に占める比率
            RatioOfEmployeeStockDividend: float64, # 従業員賞与の株式交付率
            CashEarningsDistribution: float64, # 現金配当：利益剰余金からの配当
            CashStatutorySurplus: float64, # 現金配当：法定準備金・資本剰余金からの配当
            CashExDividendTradingDate: str, # 配当落ち日
            CashDividendPaymentDate: str, # 現金配当の支払日
            TotalEmployeeCashDividend: float64, # 従業員賞与の総額
            TotalNumberOfCashCapitalIncrease: float64, # 現金増資の総株数
            CashIncreaseSubscriptionRate: float64, # 現金増資の割当比率
            CashIncreaseSubscriptionpRrice: float64, # 現金増資の引受価格
            RemunerationOfDirectorsAndSupervisors: float64, # 取締役・監査役の報酬
            ParticipateDistributionOfTotalShares: float64, # 配当の対象となる総株数
            AnnouncementDate: str, # 公告日
            AnnouncementTime: str # 公告時刻
        }
        ```

----------------------------------
#### 権利落ち・配当落ちの結果 TaiwanStockDividendResult

- データ期間：2003-05-01 ~ now
- データメンテナンス記録：[TaiwanStockDividendResult の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDividendResult)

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            before_price: float32, # 権利落ち・配当落ち前の終値
            after_price: float32, # 権利落ち・配当落ちの基準価格（取引所の公表値であり、実際の約定価格ではありません）
            stock_and_cache_dividend: float32, # 権利・配当の価値
            stock_or_cache_dividend: str, # 権利／配当の種別（上場：權（権利落ち）、息（配当落ち）、權息（両方）。店頭：除權、除息、除權息）
            max_price: float32, # ストップ高価格
            min_price: float32, # ストップ安価格
            open_price: float32, # 寄付の競売基準価格（取引所の公表値であり、実際の始値ではありません）
            reference_price: float32 # 配当控除後の基準価格
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            before_price: float32, # 権利落ち・配当落ち前の終値
            after_price: float32, # 権利落ち・配当落ちの基準価格（取引所の公表値であり、実際の約定価格ではありません）
            stock_and_cache_dividend: float32, # 権利・配当の価値
            stock_or_cache_dividend: str, # 権利／配当の種別（上場：權（権利落ち）、息（配当落ち）、權息（両方）。店頭：除權、除息、除權息）
            max_price: float32, # ストップ高価格
            min_price: float32, # ストップ安価格
            open_price: float32, # 寄付の競売基準価格（取引所の公表値であり、実際の始値ではありません）
            reference_price: float32 # 配当控除後の基準価格
        }
        ```

----------------------------------
#### 月次売上高 TaiwanStockMonthRevenue

- データ期間：2002-02-01 ~ now
- 対象：上場（TWSE）・店頭（TPEx）・興櫃（エマージング市場）の企業。`stock_id` で区別します（市場区分は `TaiwanStockInfo` で確認できます）
- 上場廃止企業：2013 年以降に上場廃止となった企業は、廃止までのデータを収録しています（例：2311、2325 は 2018-05 まで）
- データメンテナンス記録：[TaiwanStockMonthRevenue の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockMonthRevenue)

??? note "`create_time` は 2026-04-21 から値があり、FinMind のデータベースに入った時点を表します"
    `create_time` は**その月次売上高が FinMind のデータベースに入った日付**（YYYY-MM-DD）で、**2026-04-21** から記録を開始しました。それ以前の過去データには `create_time` が**なく**、このフィールドは空文字列です。

    そのため、**企業が公開情報観測站（MOPS）で正式に公告した時刻とは異なり**、FinMind がそのデータを確認した時点とのみみなせます。ただし FinMind は月次売上高データを 1 日に複数回収集しているため、理論上は公告時刻と大きな差はなく、「この売上高がいつごろ公表されたか」の近似的な参考としてお使いいただけます。

    なお、2026-04-21（フィールドの提供開始日）に書き込まれた行の `create_time` はすべて 2026-04-21 です。これは提供開始時の初期値であり、それらの売上高がその日に公告されたことを示すものではありません。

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            country: str, # 国
            revenue: int64, # 売上高
            revenue_month: int64, # 売上高の対象月
            revenue_year: int64, # 売上高の対象年
            create_time: str # 作成日 (YYYY-MM-DD)。2026-04-21 から記録、それ以前の過去データは空文字列
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            country: str, # 国
            revenue: int64, # 売上高
            revenue_month: int64, # 売上高の対象月
            revenue_year: int64, # 売上高の対象年
            create_time: str # 作成日 (YYYY-MM-DD)。2026-04-21 から記録、それ以前の過去データは空文字列
        }
        ```
----------------------------------
#### 減資後の売買再開基準価格 TaiwanStockCapitalReductionReferencePrice

- データ期間：2011-01-01 ~ now
- データメンテナンス記録：[TaiwanStockCapitalReductionReferencePrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockCapitalReductionReferencePrice)

??? note "data_id（銘柄コード）は必須ではありません"
    `data_id` を省略して期間のみを指定すると、その期間内の**すべての**銘柄の減資後の売買再開基準価格を返します。`data_id` を指定しない市場全体の検索は [Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定です。無料会員の方は `data_id` を指定して個別銘柄を検索してください。

!!! example
    === "Python"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
#### 台湾株 時価総額 TaiwanStockMarketValue（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2004-01-01 ~ now
- データ更新時刻 **月〜金曜 23:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockMarketValue の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockMarketValue)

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            market_value: int64 # 時価総額
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            market_value: int64 # 時価総額
        }
        ```


----------------------------------
#### 台湾株 上場廃止一覧 TaiwanStockDelisting

- データ期間：1995-09-23 ~ now
- データ更新時刻 **月〜金曜 23:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockDelisting の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDelisting)

??? note "市場区分、上場廃止の理由、市場変更日、上場廃止日の出典"
    - **1 コードにつき 1 行**：同じコードが複数回終了している場合、`date` は最後に通常取引を離れた日付です。上場廃止後に TPEx の管理株式（管理股票）としての取引に移った企業の `date` は、上場廃止日です。
    - `market`：上場が終了した市場です。`twse` は上場（TWSE）の廃止、`tpex` は店頭（TPEx）の廃止で、値は `TaiwanStockInfo` の `type` と同じです。
    - `reason`：店頭廃止の公式な理由分類で、次の 7 種類です（値は中国語の原文）：被合併或參與股份轉換而終止上櫃之公司（合併または株式交換）、參與轉換設立金控而終止上櫃之公司（金融持株会社の設立に伴う株式移転）、轉上市而終止上櫃之公司（上場への市場変更）、取消第二類股時，轉列興櫃或公開發行公司（第二類株の廃止に伴う興櫃または公開発行企業への移行）、因有拒絕往來或退票紀錄而終止上櫃之公司（取引停止処分または不渡りの記録）、因其他原因終止上櫃者（その他の理由）、管理股票終止上櫃者（管理株式の店頭廃止）。台湾証券取引所の上場廃止一覧には理由が記載されていないため、`market` が `twse` の行の `reason` は空文字列です。
    - `transfer_date`：店頭から上場へ移った日付です。`reason` が「轉上市而終止上櫃之公司」の行では `date` と同じです（初期に上場へ移った企業の多くは新しいコードに変わり、旧コードは以後取引されていません）。上場廃止より前に店頭から上場へ移っていた企業では、その当時の上場日です。市場変更のない行は空文字列です。
    - `date_source`：`official` は台湾証券取引所の上場廃止、TPEx の店頭廃止の公式一覧の日付です。`estimated` は公式一覧に記載がないもの（一部の ETF や少数の上場廃止企業など）について、最終取引日から推定した日付です。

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            stock_name: str, # 銘柄名
            market: str, # 市場区分
            reason: str, # 上場廃止の理由
            transfer_date: str, # 市場変更日
            date_source: str # 上場廃止日の出典
        }
        ```


----------------------------------
#### 台湾株 時価総額構成比 TaiwanStockMarketValueWeight（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2024-10-30 ~ now
- データ更新時刻 **毎月1,2,3,28,29,30,31 23:45（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockMarketValueWeight の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockMarketValueWeight)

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            rank: int64, # 順位
            stock_id: str, # 銘柄コード
            stock_name: str, # 銘柄名
            weight_per: float32, # ウエイト（%）
            date: str, # 日付
            type: str # 上場(twse)/店頭(tpex)
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            rank: int64, # 順位
            stock_id: str, # 銘柄コード
            stock_name: str, # 銘柄名
            weight_per: float32, # ウエイト（%）
            date: str, # 日付
            type: str # 上場(twse)/店頭(tpex)
        }
        ```


----------------------------------
#### 台湾株 株式分割後の基準価格 TaiwanStockSplitPrice

- 台湾株の株式分割後の基準価格を提供します。
- データ更新時刻：月〜金曜 18:00（台湾時間）。実際の更新時刻は API のデータに準じます。
- データメンテナンス記録：[TaiwanStockSplitPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockSplitPrice)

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 分割日
            stock_id: str, # 銘柄コード
            type: str, # 分割の種類
            before_price: float, # 分割前の価格
            after_price: float, # 分割後の価格
            max_price: float, # 分割後の高値
            min_price: float, # 分割後の安値
            open_price: float # 分割後の始値
        }
        ```

----------------------------------
#### 台湾株 額面変更後の売買再開基準価格 TaiwanStockParValueChange

- データ期間：2019-09-09 ~ now
- データメンテナンス記録：[TaiwanStockParValueChange の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockParValueChange)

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            date: str, # 日付
            stock_id: str, # 銘柄コード
            stock_name: str, # 銘柄名
            before_close: float64, # 売買停止前の終値
            after_ref_close: float64, # 売買再開時の基準価格
            after_ref_max: float64, # ストップ高価格
            after_ref_min: float64, # ストップ安価格
            after_ref_open: float64 # 寄付の競売基準価格
        }
        ```

----------------------------------
#### 台湾株 財務報告書・年次報告書 PDF TaiwanStockFinancialReportFile（[Sponsor Pro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- 上場・店頭・興櫃企業の財務報告書と株主総会年次報告書（股東會年報）の完全な PDF ファイルを提供します。
- データ期間：財務報告書は 2013-03-31 ~ now（2013 年第 1 四半期から、四半期ごとに 1 件）、株主総会年次報告書は 2013-12-31 ~ now（2013 年度から、年 1 件）
- `/api/v4/storage_objects` で 1 回に 1 ファイルをダウンロードします。`data_id`（銘柄コード）、`year`（西暦年）、`quarter`（四半期 1～4）、`report_category`（報告書の種類）の 4 つはすべて必須です。市場全体の一括ダウンロードは提供していません。
- `quarter=1`～`3` はその四半期の財務報告書です。`quarter=4` には年度の財務報告書（`financial_report`）と株主総会年次報告書（`annual_report`）があります。
- データメンテナンス記録：[TaiwanStockFinancialReportFile の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockFinancialReportFile)

??? note "ダウンロードのパラメータとレスポンス"
    | パラメータ | 説明 |
    |---|---|
    | `dataset` | `TaiwanStockFinancialReportFile` |
    | `data_id` | 銘柄コード、必須 |
    | `year` | 西暦年、必須 |
    | `quarter` | 四半期 1～4、必須 |
    | `report_category` | `financial_report`（財務報告書）または `annual_report`（株主総会年次報告書）、必須。`annual_report` は `quarter=4` のみ |

    - レスポンスはリダイレクトです。リダイレクトに従うとファイル本体をダウンロードできます。
    - ダウンロードするファイル名の形式：`TaiwanStockFinancialReportFile_{data_id}_{date}_{report_category}.pdf`（`date` は対象期間の末日、例：`2025-12-31`）。
    - 該当する期のファイルがない場合は 404 を返します。
    - パラメータの不足または不正（例：`quarter` が 1～4 以外、`report_category` が上記の 2 つの値以外、`annual_report` で `quarter` が 4 以外）の場合は 400 を返します。

??? note "提供するのは PDF ファイルであり、財務数値ではありません"
    本データセットが提供するのは報告書の PDF ファイルです。損益、資産・負債、キャッシュフローなどの財務数値が必要な場合は、[包括利益計算書 TaiwanStockFinancialStatements](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockfinancialstatements)、[貸借対照表 TaiwanStockBalanceSheet](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockbalancesheet)、[キャッシュフロー計算書 TaiwanStockCashFlowsStatement](https://finmind.github.io/ja/tutor/TaiwanMarket/Fundamental/#taiwanstockcashflowsstatement)をご利用ください。

??? note "収録範囲"
    - 財務報告書（`financial_report`）は期ごとに中国語版を 1 件収録し、連結財務報告を優先します。連結財務報告がない場合は、個別（個別）、修正再表示（重編）、単体（個體）の財務報告の順に収録します。英語版は含みません。
    - ファイルの多くは PDF です。2013 年の一部の財務報告は提供元に Word ファイルしかないため、ダウンロードされるファイルは .doc です。
    - 株主総会年次報告書（`annual_report`）は中国語版を収録しています。
    - 一部の年次報告書 PDF は、テキスト層が文字化けまたは欠損していることがあります（提供元のファイル自体の状態です）。テキストを抽出する場合は OCR が必要になることがあります。

??? note "利用範囲"
    ファイルの権利は発行会社に帰属します。詳しくは[商用利用 Q&A](https://finmind.github.io/ja/CommercialUse/)をご覧ください。

??? note "AI で財務報告を直接読む（MCP）"
    [FinMind MCP Server](https://finmind.github.io/ja/tutor/ai/Mcp/#tools)（バージョン 0.1.1 以降）を使えば、ダウンロード用のプログラムを書く必要はありません。「TSMC の 2026 年第 2 四半期の財務諸表注記にある棚卸資産の内訳は？」と質問するだけで、AI が `download_financial_report` でこの PDF をダウンロードし、目次を確認して関連ページを読み取ります。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        # 1 回に 1 ファイルをダウンロードし、ファイルの内容（bytes）を返します。該当する期のファイルがない場合は例外が発生します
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
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockFinancialReportFile",
            "data_id": "2330",
            "year": 2025,
            "quarter": 4,
            "report_category": "annual_report",
        }
        # requests はデフォルトでリダイレクトに従い、ファイル本体を直接取得します
        resp = requests.get(url, headers=headers, params=parameter)
        resp.raise_for_status()  # 該当する期のファイルがない場合は 404
        # 2013 年の一部の財務報告は Word ファイル（.doc）、その他は PDF です
        ext = "doc" if resp.headers.get("Content-Type") == "application/msword" else "pdf"
        with open(f"TaiwanStockFinancialReportFile_2330_2025-12-31_annual_report.{ext}", "wb") as f:
            f.write(resp.content)

        ```
    === "R"
        ```R
        library(httr)

        url = 'https://api.finmindtrade.com/api/v4/storage_objects'
        token = "" # ログインのページを参照してキーを取得
        # httr はデフォルトでリダイレクトに従い、write_disk でファイルを直接ローカルに保存します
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
        stop_for_status(response) # 該当する期のファイルがない場合は 404

        ```
    === "複数期のダウンロード"
        ```python
        import requests

        url = "https://api.finmindtrade.com/api/v4/storage_objects"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        quarter_end = {1: "03-31", 2: "06-30", 3: "09-30", 4: "12-31"}

        # 2330 の 2024～2025 年の各四半期の財務報告書と年度の株主総会年次報告書をダウンロード
        for year in [2024, 2025]:
            for quarter in [1, 2, 3, 4]:
                categories = ["financial_report"]
                if quarter == 4:
                    categories.append("annual_report")  # 株主総会年次報告書は第 4 四半期のみ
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
