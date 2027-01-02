
台湾の転換社債（CB）データとして、次の 8 種類のデータセットを提供しています。

- [転換社債一覧 TaiwanStockConvertibleBondInfo](https://finmind.github.io/ja/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondinfobackersponsor)
- [転換社債 日次取引情報 TaiwanStockConvertibleBondDaily](https://finmind.github.io/ja/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebonddailybackersponsor)
- [転換社債 三大機関投資家の日次売買 TaiwanStockConvertibleBondInstitutionalInvestors](https://finmind.github.io/ja/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondinstitutionalinvestorsbackersponsor)
- [転換社債 日次概要 TaiwanStockConvertibleBondDailyOverview](https://finmind.github.io/ja/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebonddailyoverviewbackersponsor)
- [転換社債 月次分析 TaiwanStockConvertibleBondMonthlyAnalysis](https://finmind.github.io/ja/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondmonthlyanalysisbackersponsor)
- [転換社債 プットオプション行使日程 TaiwanStockConvertibleBondPutProvision](https://finmind.github.io/ja/tutor/TaiwanMarket/ConvertibleBond/#taiwanstockconvertiblebondputprovisionbackersponsor)
- [アセットスワップ（固定利付）日次取引情報 TaiwanAssetSwapFixedIncomeDaily](https://finmind.github.io/ja/tutor/TaiwanMarket/ConvertibleBond/#taiwanassetswapfixedincomedailybackersponsor)
- [アセットスワップ・オプション 日次取引情報 TaiwanAssetSwapOptionDaily](https://finmind.github.io/ja/tutor/TaiwanMarket/ConvertibleBond/#taiwanassetswapoptiondailybackersponsor)


#### 転換社債一覧 TaiwanStockConvertibleBondInfo（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データメンテナンス記録：[TaiwanStockConvertibleBondInfo の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockConvertibleBondInfo)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_info()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockConvertibleBondInfo",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockConvertibleBondInfo"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    |   cb_id | cb_name   | InitialDateOfConversion   | DueDateOfConversion   |   IssuanceAmount |
        |---:|--------:|:----------|:--------------------------|:----------------------|-----------------:|
        |  0 |   12101 | 大成一    | 2007-10-22                | 2012-09-11            |       1000000000 |
        |  1 |   12161 | 統一一    | 2007-11-26                | 2010-10-15            |       5000000000 |
        |  2 |   12171 | 愛之一    | 2011-06-12                | 2014-05-01            |       1100000000 |
        |  3 |   12172 | 愛之二    | 2011-06-13                | 2016-05-02            |        300000000 |
        |  4 |   12173 | 愛之味三  | 2013-04-08                | 2018-02-25            |       1000000000 |
    === "Schema"
        ```
        {
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            InitialDateOfConversion: str, # 転換開始日
            DueDateOfConversion: str, # 転換終了日
            IssuanceAmount: int # 当初発行総額
        }
        ```

---

#### 転換社債 日次取引情報 TaiwanStockConvertibleBondDaily（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データメンテナンス記録：[TaiwanStockConvertibleBondDaily の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockConvertibleBondDaily)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_daily(
            cb_id="15131",
            start_date="2020-04-01",
            end_date="2020-04-10",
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
            "dataset": "TaiwanStockConvertibleBondDaily",
            "data_id":"15131",
            "start_date": "2020-04-01",
            "end_date": "2020-04-10",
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

        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockConvertibleBondDaily",
                data_id="15131",
                start_date= "2020-04-01",
                end_date='2020-04-10'
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    |   cb_id | cb_name   | transaction_type   |   close |   change |   open |   max |   min |   no_of_transactions |   unit |   trading_value |   avg_price |   next_ref_price |   next_max_limit |   next_min_limit | date       |
        |---:|--------:|:----------|:-------------------|--------:|---------:|-------:|------:|------:|---------------------:|-------:|----------------:|------------:|-----------------:|-----------------:|-----------------:|:-----------|
        |  0 |   15131 | 中興電一  | 等價               |   104   |     -0.5 | 103.6  | 104   | 103.5 |                   14 |    116 |        12029500 |      103.7  |            104   |           114.4  |            93.6  | 2020-04-01 |
        |  1 |   15131 | 中興電一  | 等價               |   104.4 |      0.4 | 104    | 104.4 | 103.8 |                    9 |     29 |         3016200 |      104    |            104.4 |           114.8  |            94    | 2020-04-06 |
        |  2 |   15131 | 中興電一  | 等價               |   105.8 |      1.4 | 105.15 | 105.8 | 104.5 |                   21 |    113 |        11877450 |      105.11 |            105.8 |           116.35 |            95.25 | 2020-04-07 |
        |  3 |   15131 | 中興電一  | 等價               |   105.6 |     -0.2 | 105    | 106   | 105   |                   12 |     32 |         3370500 |      105.32 |            105.6 |           116.15 |            95.05 | 2020-04-08 |
        |  4 |   15131 | 中興電一  | 等價               |   104.8 |     -0.8 | 104    | 105   | 104   |                   12 |     40 |         4177800 |      104.44 |            104.8 |           115.25 |            94.35 | 2020-04-09 |
    === "Schema"
        ```
        {
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            transaction_type: str, # 取引状況
            close: float32, # 終値
            change: float32, # 騰落幅
            open: float32, # 始値
            max: float32, # 高値
            min: float32, # 安値
            no_of_transactions: int64, # 取引件数
            unit: int64, # 出来高
            trading_value: int64, # 売買代金
            avg_price: float32, # 平均約定価格
            next_ref_price: float32, # 翌日の基準価格
            next_max_limit: float32, # 翌日のストップ高価格
            next_min_limit: float32, # 翌日のストップ安価格
            date: str # 日付
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_daily(
            start_date="2020-04-06",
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
            "dataset": "TaiwanStockConvertibleBondDaily",
            "start_date": "2020-04-06",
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
                dataset="TaiwanStockConvertibleBondDaily",
                start_date= "2020-04-06"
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
        |    |   cb_id | cb_name   | transaction_type   |   close |   change |   open |   max |   min |   no_of_transactions |   unit |   trading_value |   avg_price |   next_ref_price |   next_max_limit |   next_min_limit | date       |
        |---:|--------:|:----------|:-------------------|--------:|---------:|-------:|------:|------:|---------------------:|-------:|----------------:|------------:|-----------------:|-----------------:|-----------------:|:-----------|
        |  0 |   12582 | 其祥二KY  | 等價               |       0 |        0 |      0 |     0 |     0 |                    0 |      0 |               0 |       87.43 |            87.2  |            95.9  |            78.5  | 2020-04-06 |
        |  1 |   13163 | 上曜三    | 等價               |       0 |        0 |      0 |     0 |     0 |                    0 |      0 |               0 |      101.68 |           102    |           112.2  |            91.8  | 2020-04-06 |
        |  2 |   14361 | 華友聯一  | 等價               |     107 |        0 |    107 |   107 |   107 |                    1 |      2 |          214000 |      107    |           107    |           117.7  |            96.3  | 2020-04-06 |
        |  3 |   14423 | 名軒三    | 等價               |       0 |        0 |      0 |     0 |     0 |                    0 |      0 |               0 |      135    |           135    |           148.5  |           121.5  | 2020-04-06 |
        |  4 |   14721 | 三洋紡一  | 等價               |       0 |        0 |      0 |     0 |     0 |                    0 |      0 |               0 |      100.35 |           100.35 |           110.35 |            90.35 | 2020-04-06 |
    === "Schema"
        ```
        {
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            transaction_type: str, # 取引状況
            close: float32, # 終値
            change: float32, # 騰落幅
            open: float32, # 始値
            max: float32, # 高値
            min: float32, # 安値
            no_of_transactions: int64, # 取引件数
            unit: int64, # 出来高
            trading_value: int64, # 売買代金
            avg_price: float32, # 平均約定価格
            next_ref_price: float32, # 翌日の基準価格
            next_max_limit: float32, # 翌日のストップ高価格
            next_min_limit: float32, # 翌日のストップ安価格
            date: str # 日付
        }
        ```

---

#### 転換社債 三大機関投資家の日次売買 TaiwanStockConvertibleBondInstitutionalInvestors（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データメンテナンス記録：[TaiwanStockConvertibleBondInstitutionalInvestors の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockConvertibleBondInstitutionalInvestors)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_institutional_investors(
            cb_id="15131",
            start_date="2020-04-01",
            end_date="2020-04-10",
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
            "dataset": "TaiwanStockConvertibleBondInstitutionalInvestors",
            "data_id":"15131",
            "start_date": "2020-04-01",
            "end_date": "2020-04-10",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockConvertibleBondInstitutionalInvestors",
                data_id="15131",
                start_date= "2020-04-01",
                end_date='2020-04-10'
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    |   Foreign_Investor_Buy |   Foreign_Investor_Sell |   Foreign_Investor_Overbuy |   Investment_Trust_Buy |   Investment_Trust_Sell |   Investment_Trust_Overbuy |   Dealer_self_Buy |   Dealer_self_Sell |   Dealer_self_Overbuy |   Total_Overbuy |   cb_id | cb_name    | date       |
        |---:|-----------------------:|------------------------:|---------------------------:|-----------------------:|------------------------:|---------------------------:|------------------:|-------------------:|----------------------:|----------------:|--------:|:-----------|:-----------|
        |  0 |                      0 |                       0 |                          0 |                      0 |                       0 |                          0 |                 2 |                  2 |                     0 |               0 |   14361 | 華友聯一   | 2020-04-06 |
        |  1 |                      0 |                       0 |                          0 |                      0 |                       0 |                          0 |                12 |                 28 |                   -16 |             -16 |   15131 | 中興電一   | 2020-04-06 |
        |  2 |                      0 |                       0 |                          0 |                      0 |                       0 |                          0 |                 5 |                  0 |                     5 |               5 |   15981 | 岱宇一     | 2020-04-06 |
        |  3 |                      0 |                      10 |                        -10 |                      0 |                       0 |                          0 |                13 |                  0 |                    13 |               3 |   16262 | 艾美特二KY | 2020-04-06 |
        |  4 |                      0 |                       0 |                          0 |                      0 |                       0 |                          0 |                20 |                 20 |                     0 |               0 |   17333 | 五鼎三     | 2020-04-06 |
    === "Schema"
        ```
        {
            Foreign_Investor_Buy: int64, # 外国人投資家の買付数量
            Foreign_Investor_Sell: int64, # 外国人投資家の売付数量
            Foreign_Investor_Overbuy: int64, # 外国人投資家の買い越し数量
            Investment_Trust_Buy: int64, # 投資信託の買付数量
            Investment_Trust_Sell: int64, # 投資信託の売付数量
            Investment_Trust_Overbuy: int64, # 投資信託の買い越し数量
            Dealer_self_Buy: int64, # 自己売買部門の買付数量
            Dealer_self_Sell: int64, # 自己売買部門の売付数量
            Dealer_self_Overbuy: int64, # 自己売買部門の買い越し数量
            Total_Overbuy: int64, # 買い越し数量の合計
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            date: str # 日付
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_institutional_investors(
            start_date="2020-04-06",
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
            "dataset": "TaiwanStockConvertibleBondInstitutionalInvestors",
            "start_date": "2020-04-06",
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
                dataset="TaiwanStockConvertibleBondInstitutionalInvestors",
                start_date= "2020-04-06"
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
        |    |   Foreign_Investor_Buy |   Foreign_Investor_Sell |   Foreign_Investor_Overbuy |   Investment_Trust_Buy |   Investment_Trust_Sell |   Investment_Trust_Overbuy |   Dealer_self_Buy |   Dealer_self_Sell |   Dealer_self_Overbuy |   Total_Overbuy |   cb_id | cb_name    | date       |
        |---:|-----------------------:|------------------------:|---------------------------:|-----------------------:|------------------------:|---------------------------:|------------------:|-------------------:|----------------------:|----------------:|--------:|:-----------|:-----------|
        |  0 |                      0 |                       0 |                          0 |                      0 |                       0 |                          0 |                 2 |                  2 |                     0 |               0 |   14361 | 華友聯一   | 2020-04-06 |
        |  1 |                      0 |                       0 |                          0 |                      0 |                       0 |                          0 |                12 |                 28 |                   -16 |             -16 |   15131 | 中興電一   | 2020-04-06 |
        |  2 |                      0 |                       0 |                          0 |                      0 |                       0 |                          0 |                 5 |                  0 |                     5 |               5 |   15981 | 岱宇一     | 2020-04-06 |
        |  3 |                      0 |                      10 |                        -10 |                      0 |                       0 |                          0 |                13 |                  0 |                    13 |               3 |   16262 | 艾美特二KY | 2020-04-06 |
        |  4 |                      0 |                       0 |                          0 |                      0 |                       0 |                          0 |                20 |                 20 |                     0 |               0 |   17333 | 五鼎三     | 2020-04-06 |
    === "Schema"
        ```
        {
            Foreign_Investor_Buy: int64, # 外国人投資家の買付数量
            Foreign_Investor_Sell: int64, # 外国人投資家の売付数量
            Foreign_Investor_Overbuy: int64, # 外国人投資家の買い越し数量
            Investment_Trust_Buy: int64, # 投資信託の買付数量
            Investment_Trust_Sell: int64, # 投資信託の売付数量
            Investment_Trust_Overbuy: int64, # 投資信託の買い越し数量
            Dealer_self_Buy: int64, # 自己売買部門の買付数量
            Dealer_self_Sell: int64, # 自己売買部門の売付数量
            Dealer_self_Overbuy: int64, # 自己売買部門の買い越し数量
            Total_Overbuy: int64, # 買い越し数量の合計
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            date: str # 日付
        }
        ```

---

#### 転換社債 日次概要 TaiwanStockConvertibleBondDailyOverview（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データメンテナンス記録：[TaiwanStockConvertibleBondDailyOverview の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockConvertibleBondDailyOverview)

??? note "プットオプション／強制償還に関するフィールドの多くが空値である理由"
    `LatestInitialDateOfPut`（直近のプットオプション行使開始日）、`LatestDueDateOfPut`（直近のプットオプション行使終了日）、`LatestPutPrice`（直近のプットオプション行使価格）、`InitialDateOfEarlyRedemption`（強制償還の開始日）、`DueDateOfEarlyRedemption`（強制償還の終了日）、`EarlyRedemptionPrice`（強制償還価格）などのフィールドは、その転換社債のプットオプションまたは強制償還の手続きが公表されている期間だけ値が入り、終了後は空値に戻ります。そのため、多くの日付・多くの転換社債でこれらのフィールドが空であるのは正常であり、データの欠落ではありません。本データセットは日次概要のスナップショットで、発行条件の完全な静的情報（プットオプションの全日程、満期償還価格など）は含みません。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_daily_overview(
            cb_id="15131",
            start_date="2020-04-01",
            end_date="2020-04-10",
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
            "dataset": "TaiwanStockConvertibleBondDailyOverview",
            "data_id":"15131",
            "start_date": "2020-04-01",
            "end_date": "2020-04-10",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockConvertibleBondDailyOverview",
                data_id="15131",
                start_date= "2020-04-01",
                end_date='2020-04-10'
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    |   cb_id | cb_name   | date       | InitialDateOfConversion   | DueDateOfConversion   | InitialDateOfStopConversion   | DueDateOfStopConversion   |   ConversionPrice | NextEffectiveDateOfConversionPrice   | LatestInitialDateOfPut   | LatestDueDateOfPut   |   LatestPutPrice | InitialDateOfEarlyRedemption   | DueDateOfEarlyRedemption   |   EarlyRedemptionPrice | DateOfDelisted   |   IssuanceAmount |   OutstandingAmount |   ReferencePrice |   PriceOfUnderlyingStock | InitialDateOfSuspension   | DueDateOfSuspension   |   CouponRate |
        |---:|--------:|:----------|:-----------|:--------------------------|:----------------------|:------------------------------|:--------------------------|------------------:|:-------------------------------------|:-------------------------|:---------------------|-----------------:|:-------------------------------|:---------------------------|-----------------------:|:-----------------|-----------------:|--------------------:|-----------------:|-------------------------:|:--------------------------|:----------------------|-------------:|
        |  0 |   15131 | 中興電一  | 2020-04-01 | 2020-04-17                | 2025-01-16            |                               |                           |              27.7 | 2020-01-16                           |                          |                      |                0 |                                |                            |                      0 |                  |          1.5e+09 |             1.5e+09 |            104   |                    22.2  |                           |                       |            0 |
        |  1 |   15131 | 中興電一  | 2020-04-06 | 2020-04-17                | 2025-01-16            |                               |                           |              27.7 | 2020-01-16                           |                          |                      |                0 |                                |                            |                      0 |                  |          1.5e+09 |             1.5e+09 |            104.4 |                    22.25 |                           |                       |            0 |
        |  2 |   15131 | 中興電一  | 2020-04-07 | 2020-04-17                | 2025-01-16            |                               |                           |              27.7 | 2020-01-16                           |                          |                      |                0 |                                |                            |                      0 |                  |          1.5e+09 |             1.5e+09 |            105.8 |                    23.15 |                           |                       |            0 |
        |  3 |   15131 | 中興電一  | 2020-04-08 | 2020-04-17                | 2025-01-16            |                               |                           |              27.7 | 2020-01-16                           |                          |                      |                0 |                                |                            |                      0 |                  |          1.5e+09 |             1.5e+09 |            105.6 |                    23.35 |                           |                       |            0 |
        |  4 |   15131 | 中興電一  | 2020-04-09 | 2020-04-17                | 2025-01-16            |                               |                           |              27.7 | 2020-01-16                           |                          |                      |                0 |                                |                            |                      0 |                  |          1.5e+09 |             1.5e+09 |            104.8 |                    23.25 |                           |                       |            0 |
    === "Schema"
        ```
        {
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            date: str, # 日付
            InitialDateOfConversion: str, # 転換開始日
            DueDateOfConversion: str, # 転換終了日
            InitialDateOfStopConversion: str, # 直近の転換停止開始日
            DueDateOfStopConversion: str, # 直近の転換停止終了日
            ConversionPrice: float32, # 転換価格
            NextEffectiveDateOfConversionPrice: str, # 次回の転換価格の適用日
            LatestInitialDateOfPut: str, # 直近のプットオプション行使開始日
            LatestDueDateOfPut: str, # 直近のプットオプション行使終了日
            LatestPutPrice: float32, # 直近のプットオプション行使価格
            InitialDateOfEarlyRedemption: str, # 強制償還の開始日
            DueDateOfEarlyRedemption: str, # 強制償還の終了日
            EarlyRedemptionPrice: float32, # 強制償還価格
            DateOfDelisted: str, # 店頭売買の終了日
            IssuanceAmount: float32, # 当初発行総額
            OutstandingAmount: float32, # 前月末の発行残高
            ReferencePrice: float32, # 転換社債の参考価格
            PriceOfUnderlyingStock: float32, # 転換対象株式の価格
            InitialDateOfSuspension: str, # 売買停止の開始日
            DueDateOfSuspension: str, # 売買停止の終了日
            CouponRate: float32 # 表面利率
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

??? note "プットオプション／強制償還に関するフィールドの多くが空値である理由"
    `LatestInitialDateOfPut`（直近のプットオプション行使開始日）、`LatestDueDateOfPut`（直近のプットオプション行使終了日）、`LatestPutPrice`（直近のプットオプション行使価格）、`InitialDateOfEarlyRedemption`（強制償還の開始日）、`DueDateOfEarlyRedemption`（強制償還の終了日）、`EarlyRedemptionPrice`（強制償還価格）などのフィールドは、その転換社債のプットオプションまたは強制償還の手続きが公表されている期間だけ値が入り、終了後は空値に戻ります。そのため、多くの日付・多くの転換社債でこれらのフィールドが空であるのは正常であり、データの欠落ではありません。本データセットは日次概要のスナップショットで、発行条件の完全な静的情報（プットオプションの全日程、満期償還価格など）は含みません。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_daily_overview(
            start_date="2020-04-06",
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
            "dataset": "TaiwanStockConvertibleBondDailyOverview",
            "start_date": "2020-04-06",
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
                dataset="TaiwanStockConvertibleBondDailyOverview",
                start_date= "2020-04-06"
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
        |    |   cb_id | cb_name   | date       | InitialDateOfConversion   | DueDateOfConversion   | InitialDateOfStopConversion   | DueDateOfStopConversion   |   ConversionPrice | NextEffectiveDateOfConversionPrice   | LatestInitialDateOfPut   | LatestDueDateOfPut   |   LatestPutPrice | InitialDateOfEarlyRedemption   | DueDateOfEarlyRedemption   |   EarlyRedemptionPrice | DateOfDelisted   |   IssuanceAmount |   OutstandingAmount |   ReferencePrice |   PriceOfUnderlyingStock | InitialDateOfSuspension   | DueDateOfSuspension   |   CouponRate |
        |---:|--------:|:----------|:-----------|:--------------------------|:----------------------|:------------------------------|:--------------------------|------------------:|:-------------------------------------|:-------------------------|:---------------------|-----------------:|:-------------------------------|:---------------------------|-----------------------:|:-----------------|-----------------:|--------------------:|-----------------:|-------------------------:|:--------------------------|:----------------------|-------------:|
        |  0 |   12582 | 其祥二KY  | 2020-04-06 | 2019-01-11                | 2023-09-10            |                               |                           |              30   | 2018-09-10                           |                          |                      |             0    |                                |                            |                      0 |                  |            3e+08 |           2.999e+08 |            87.2  |                     9.34 |                           |                       |            0 |
        |  1 |   13163 | 上曜三    | 2020-04-06 | 2019-02-08                | 2021-11-07            |                               |                           |              14.7 | 2019-08-07                           |                          |                      |             0    |                                |                            |                      0 |                  |            5e+08 |           4.556e+08 |           102    |                     8.34 |                           |                       |            0 |
        |  2 |   14361 | 華友聯一  | 2020-04-06 | 2020-04-18                | 2025-01-17            |                               |                           |              40   | 2020-01-17                           |                          |                      |             0    |                                |                            |                      0 |                  |            3e+08 |           3e+08     |           107    |                    36    |                           |                       |            0 |
        |  3 |   14423 | 名軒三    | 2020-04-06 | 2016-01-02                | 2020-12-01            |                               |                           |              11.5 | 2019-08-17                           | 2018-10-23               | 2018-12-01           |           103.79 |                                |                            |                      0 |                  |            8e+08 |           6.4e+08   |           135    |                    14.9  |                           |                       |            0 |
        |  4 |   14721 | 三洋紡一  | 2020-04-06 | 2019-05-01                | 2022-01-30            |                               |                           |              29.2 | 2019-03-19                           |                          |                      |             0    |                                |                            |                      0 |                  |            3e+08 |           2.889e+08 |           100.35 |                     9.2  |                           |                       |            0 |
    === "Schema"
        ```
        {
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            date: str, # 日付
            InitialDateOfConversion: str, # 転換開始日
            DueDateOfConversion: str, # 転換終了日
            InitialDateOfStopConversion: str, # 直近の転換停止開始日
            DueDateOfStopConversion: str, # 直近の転換停止終了日
            ConversionPrice: float32, # 転換価格
            NextEffectiveDateOfConversionPrice: str, # 次回の転換価格の適用日
            LatestInitialDateOfPut: str, # 直近のプットオプション行使開始日
            LatestDueDateOfPut: str, # 直近のプットオプション行使終了日
            LatestPutPrice: float32, # 直近のプットオプション行使価格
            InitialDateOfEarlyRedemption: str, # 強制償還の開始日
            DueDateOfEarlyRedemption: str, # 強制償還の終了日
            EarlyRedemptionPrice: float32, # 強制償還価格
            DateOfDelisted: str, # 店頭売買の終了日
            IssuanceAmount: float32, # 当初発行総額
            OutstandingAmount: float32, # 前月末の発行残高
            ReferencePrice: float32, # 転換社債の参考価格
            PriceOfUnderlyingStock: float32, # 転換対象株式の価格
            InitialDateOfSuspension: str, # 売買停止の開始日
            DueDateOfSuspension: str, # 売買停止の終了日
            CouponRate: float32 # 表面利率
        }
        ```

----------------------------------
#### 転換社債 月次分析 TaiwanStockConvertibleBondMonthlyAnalysis（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2026-05-01 ~ now
- データ更新時刻 **月〜土曜 18:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockConvertibleBondMonthlyAnalysis の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockConvertibleBondMonthlyAnalysis)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_monthly_analysis(
            cb_id='13166',
            start_date='2026-05-01',
            end_date='2026-06-01',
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
            "dataset": "TaiwanStockConvertibleBondMonthlyAnalysis",
            "data_id": "13166",
            "start_date": "2026-05-01",
            "end_date": "2026-06-01",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockConvertibleBondMonthlyAnalysis",
                data_id="13166",
                start_date= "2026-05-01",
                end_date= "2026-06-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | cb_id | cb_name | cb_name_en | custody_balance | last_month_balance | change | change_percent | issued_units | custody_accounts | pledged_units | date       |
        |---:|:------|:--------|:-----------|----------------:|-------------------:|-------:|---------------:|-------------:|-----------------:|--------------:|:-----------|
        |  0 | 13166 | 上曜六  | SUN YAD-CB6 |            4000 |               4000 |      0 |            0.0 |         4000 |               24 |             0 | 2026-05-01 |
    === "Schema"
        ```
        {
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            cb_name_en: str, # 転換社債の英語名
            custody_balance: int, # 保管残高
            last_month_balance: int, # 前月残高
            change: int, # 増減
            change_percent: float64, # 増減率
            issued_units: int, # 発行単位数
            custody_accounts: int, # 保管口座数
            pledged_units: int, # 質権設定単位数
            date: str # 日付
        }
        ```

---

#### 転換社債 プットオプション行使日程 TaiwanStockConvertibleBondPutProvision（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2011-06-22 ~ now（公表済みの将来の行使日程を含みます）。
- 各転換社債のプットオプションの行使基準日、償還金額、償還利回りを提供します。
- **`data_id`（転換社債コード）は不要です**。期間を指定するだけで、その期間内のすべての転換社債の行使日程を返します。
- データ更新時刻 **月〜金曜 19:00（台湾時間）**。実際の更新時刻は API のデータに準じます。
- データメンテナンス記録：[TaiwanStockConvertibleBondPutProvision の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockConvertibleBondPutProvision)

??? note "data_id（転換社債コード）は不要です"
    検索に必要なのは `start_date`、`end_date` だけです。`data_id` を省略すると、その期間内の**すべての**転換社債の行使日程を返します（プットオプションの行使日程は転換社債ごとに年に数回のイベントであり、1 銘柄ずつの検索は不便なためです）。単一の転換社債だけを見たい場合は、`data_id` を付けて絞り込めます。

??? note "公表済みの将来の行使日程を含みます"
    本データセットには公表済みの将来の行使日程（通常は約 1 年前に公表）が含まれます。`end_date` に将来の日付を指定すると、今後の行使日程を取得できます。`TaiwanStockConvertibleBondDailyOverview` のプットオプション関連フィールド（手続きの公表期間だけ値が入ります）を補完するもので、全日程が必要な場合は本データセットをご利用ください。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_convertible_bond_put_provision(
            start_date="2011-06-01",
            end_date="2011-12-31",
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
            "dataset": "TaiwanStockConvertibleBondPutProvision",
            "start_date": "2011-06-01",
            "end_date": "2011-12-31",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockConvertibleBondPutProvision",
                start_date= "2011-06-01",
                end_date='2011-12-31'
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | date       |   cb_id | cb_name   |   PutPrice |   PutYieldRate |
        |---:|:-----------|--------:|:----------|-----------:|---------------:|
        |  0 | 2011-06-22 |   14773 | 聚陽三    |     101.51 |           0.75 |
        |  1 | 2011-07-01 |   33833 | 新世三    |     104.04 |           2    |
        |  2 | 2011-08-07 |   26033 | 長榮三    |     101    |           0.5  |
        |  3 | 2011-08-11 |   89331 | 愛地一    |    103.022 |           1.5  |
        |  4 | 2011-09-29 |   55123 | 力麒三    |     101    |           0.5  |
        |  5 | 2011-12-21 |   12251 | 福脂一    |     100    |           0    |
    === "Schema"
        ```
        {
            date: str, # プットオプションの行使基準日
            cb_id: str, # 転換社債コード
            cb_name: str, # 転換社債名
            PutPrice: float64, # 償還金額
            PutYieldRate: float64 # 償還利回り
        }
        ```

----------------------------------
#### アセットスワップ（固定利付）日次取引情報 TaiwanAssetSwapFixedIncomeDaily（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2011-05-03 ~ now
- データ更新時刻 **月〜金曜 22:00 ~ 24:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanAssetSwapFixedIncomeDaily の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanAssetSwapFixedIncomeDaily)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_asset_swap_fixed_income_daily(
            stock_id='17172',
            start_date='2026-06-15',
            end_date='2026-06-30',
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
            "dataset": "TaiwanAssetSwapFixedIncomeDaily",
            "data_id": "17172",
            "start_date": "2026-06-15",
            "end_date": "2026-06-30",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanAssetSwapFixedIncomeDaily",
                data_id="17172",
                start_date= "2026-06-15",
                end_date= "2026-06-30"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       | stock_id   | stock_name   |   notional_amount |   number_of_transactions |   rate_lowest |   rate_highest |   rate_average |   contract_term_years |
        |---:|:-----------|:-----------|:-------------|------------------:|-------------------------:|--------------:|---------------:|---------------:|----------------------:|
        |  0 | 2026-06-15 | 17172      | 長興二       |         330000000 |                       13 |          3.25 |           3.25 |           3.25 |                     3 |
        |  1 | 2026-06-16 | 17172      | 長興二       |         265000000 |                       10 |          3.25 |           3.25 |           3.25 |                     3 |
        |  2 | 2026-06-17 | 17172      | 長興二       |          95000000 |                        4 |          3.25 |           3.25 |           3.25 |                     3 |
        |  3 | 2026-06-18 | 17172      | 長興二       |          40000000 |                        3 |          3.25 |           3.25 |           3.25 |                     3 |
        |  4 | 2026-06-22 | 17172      | 長興二       |           5000000 |                        1 |          3.25 |           3.25 |           3.25 |                     3 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 転換社債コード
            stock_name: str, # 転換社債名
            notional_amount: int64, # 想定元本
            number_of_transactions: int64, # 約定件数
            rate_lowest: float64, # 最低利率
            rate_highest: float64, # 最高利率
            rate_average: float64, # 平均利率
            contract_term_years: float64 # 契約期間（年）
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanAssetSwapFixedIncomeDaily",
            "start_date": "2026-06-15",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanAssetSwapFixedIncomeDaily",
                start_date= "2026-06-15"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       | stock_id   | stock_name   |   notional_amount |   number_of_transactions |   rate_lowest |   rate_highest |   rate_average |   contract_term_years |
        |---:|:-----------|:-----------|:-------------|------------------:|-------------------------:|--------------:|---------------:|---------------:|----------------------:|
        |  0 | 2026-06-15 | 17172      | 長興二       |         330000000 |                       13 |          3.25 |           3.25 |           3.25 |                     3 |
        |  1 | 2026-06-15 | 17182      | 長興三       |         100000000 |                        5 |          3.10 |           3.10 |           3.10 |                     3 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 転換社債コード
            stock_name: str, # 転換社債名
            notional_amount: int64, # 想定元本
            number_of_transactions: int64, # 約定件数
            rate_lowest: float64, # 最低利率
            rate_highest: float64, # 最高利率
            rate_average: float64, # 平均利率
            contract_term_years: float64 # 契約期間（年）
        }
        ```

----------------------------------
#### アセットスワップ・オプション 日次取引情報 TaiwanAssetSwapOptionDaily（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2011-05-03 ~ now
- データ更新時刻 **月〜金曜 22:00 ~ 24:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanAssetSwapOptionDaily の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanAssetSwapOptionDaily)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_asset_swap_option_daily(
            stock_id='17172',
            start_date='2026-06-15',
            end_date='2026-06-30',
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
            "dataset": "TaiwanAssetSwapOptionDaily",
            "data_id": "17172",
            "start_date": "2026-06-15",
            "end_date": "2026-06-30",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanAssetSwapOptionDaily",
                data_id="17172",
                start_date= "2026-06-15",
                end_date= "2026-06-30"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       | stock_id   | stock_name   |   notional_amount |   number_of_transactions |   premium_lowest |   premium_highest |   premium_average |   contract_term_years |
        |---:|:-----------|:-----------|:-------------|------------------:|-------------------------:|-----------------:|------------------:|------------------:|----------------------:|
        |  0 | 2026-06-15 | 17172      | 長興二       |        1079200000 |                      293 |            39.61 |             45.93 |           41.7304 |                     3 |
        |  1 | 2026-06-16 | 17172      | 長興二       |         312800000 |                      128 |            38.50 |             42.48 |           39.4443 |                     3 |
        |  2 | 2026-06-17 | 17172      | 長興二       |          26300000 |                       79 |            36.67 |             42.00 |           38.8259 |                     3 |
        |  3 | 2026-06-18 | 17172      | 長興二       |          25000000 |                       48 |            38.85 |             41.8381 |          40.1887 |                     3 |
        |  4 | 2026-06-22 | 17172      | 長興二       |          19700000 |                       57 |            39.24 |             42.42 |           40.5177 |                     3 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 転換社債コード
            stock_name: str, # 転換社債名
            notional_amount: int64, # 想定元本
            number_of_transactions: int64, # 約定件数
            premium_lowest: float64, # 最低プレミアム
            premium_highest: float64, # 最高プレミアム
            premium_average: float64, # 平均プレミアム
            contract_term_years: float64 # 契約期間（年）
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanAssetSwapOptionDaily",
            "start_date": "2026-06-15",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanAssetSwapOptionDaily",
                start_date= "2026-06-15"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       | stock_id   | stock_name   |   notional_amount |   number_of_transactions |   premium_lowest |   premium_highest |   premium_average |   contract_term_years |
        |---:|:-----------|:-----------|:-------------|------------------:|-------------------------:|-----------------:|------------------:|------------------:|----------------------:|
        |  0 | 2026-06-15 | 17172      | 長興二       |        1079200000 |                      293 |            39.61 |             45.93 |           41.7304 |                     3 |
        |  1 | 2026-06-15 | 17182      | 長興三       |         500000000 |                      150 |            38.00 |             43.50 |           40.2500 |                     3 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 転換社債コード
            stock_name: str, # 転換社債名
            notional_amount: int64, # 想定元本
            number_of_transactions: int64, # 約定件数
            premium_lowest: float64, # 最低プレミアム
            premium_highest: float64, # 最高プレミアム
            premium_average: float64, # 平均プレミアム
            contract_term_years: float64 # 契約期間（年）
        }
        ```
