
台湾のその他のデータとして、次の 4 種類のデータセットを提供しています。

- [関連ニュース TaiwanStockNews](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwanstocknews)
- [台湾の月次景気対策信号 TaiwanBusinessIndicator](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwanbusinessindicatorbackersponsor)
- [個別企業の所属産業チェーン TaiwanStockIndustryChain](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwanstockindustrychainbackersponsor)
- [台湾の金現物 日次取引情報 TaiwanGoldSpotPrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwangoldspotprice)


#### 関連ニュース TaiwanStockNews

（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_news(
            stock_id='2330',
            start_date='2026-04-01',
        )
        ```
    === "Python"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockNews",
            "data_id":"2330",
            "start_date": "2020-04-01",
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
                dataset="TaiwanStockNews",
                data_id="2330",
                start_date= "2020-04-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        | date | stock_id             | description     | link         | source                | title |
        |-----:|:---------------------|----------------:|:-------------:|:--------------------:|:------|
        | 0    | 2020-04-01 00:00:00  |   2330          | &lt;a href="https://tw.news.yahoo.com/%E9%9B%B...  | https://tw.news.yahoo.com/%E9%9B%BB%E5%AD%90%E...    | Yahoo奇摩新聞  | 電子時報：台積電3奈米照走，三星衝擊大，蘋果下修5奈米訂單，NVIDIA補位 - Yahoo...
        | 1    | 2020-04-01 00:57:33  |   2330          | &lt;a href="https://udn.com/news/story/6850/44...  | https://udn.com/news/story/6850/4458587              | udn 聯合新聞網                             | 世芯中國伺服器需求增 - udn 聯合新聞網
        | 2    | 2020-04-01 00:58:42  |   2330          | &lt;a href="https://finance.technews.tw/2020/0...  | https://finance.technews.tw/2020/04/01/tsmc-wa...    | 科技新報 TechNews             | 台積電發展工業廢水再生技術，南科工程明年啟動 - 科技新報 TechNews
        | 3    | 2020-04-01 00:59:38  |   2330          | &lt;a href="https://tw.news.yahoo.com/%E5%8F%B...  | https://tw.news.yahoo.com/%E5%8F%B0%E7%A9%8D%E...    | Yahoo奇摩股市     | 台積電ADR31日下跌0.03美元跌幅0.06%折台股289.17元 - Yahoo奇摩股市
        | 4    | 2020-04-01 02:40:00  |   2330          | &lt;a href="https://fnc.ebc.net.tw/FncNews/Con...  | https://fnc.ebc.net.tw/FncNews/Content/117374        | 東森財經新聞        | 外資:半導體庫存面臨修正台積電營收成長、目標價遭雙降｜東森財經新聞 - 東森財經新聞
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            description: str, # 概要
            link: str, # リンク
            source: str, # 出典
            title: str # タイトル
        }
        ```

#### 台湾の月次景気対策信号 TaiwanBusinessIndicator（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：1982-01-01 ~ now
- データメンテナンス記録：[TaiwanBusinessIndicator の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanBusinessIndicator)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_business_indicator(
            start_date='2024-04-01',
            end_date='2025-01-01',
        )
        ```
    === "Python"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanBusinessIndicator",
            "start_date": "2024-04-01",
            "end_date": "2025-01-01",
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
                dataset="TaiwanBusinessIndicator",
                start_date= "2020-04-01",
                end_date= "2025-01-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |      |    date     |   leading  | leading_notrend   | coincident  | coincident_notrend  | lagging |  lagging_notrend |  monitoring |  monitoring_color |
        |-----:|:------------|-----------:|:-----------------:|:-----------:|:--------------------|:--------|:-----------------|:------------|:------------------|
        | 0    | 2024-01-01  |    92.32   |      99.85        |      90.8   |          98.21      |  91.82  |         99.31    |      27     |         G         |
        | 1    | 2024-02-01  |    92.71   |      100.35       |      91.45  |          98.99      |  91.68  |         99.25    |      29     |         G         |
        | 2    | 2024-03-01  |    93.19   |      100.95       |      92.28  |          99.97      |  91.6   |         99.23    |      31     |         G         |
        | 3    | 2024-04-01  |    93.75   |      101.63       |      93.23  |          101.07     |  91.52  |         99.22    |      35     |         YR        |
        | 4    | 2024-05-01  |    94.29   |      102.28       |      94.21  |          102.19     |  91.41  |         99.16    |      36     |         YR        |
    === "Schema"
        ```
        {
            date: str, # 日付
            leading: float32, # 先行指標総合指数
            leading_notrend: float32, # 先行指標（トレンドを除く）指数
            coincident: float32, # 一致指標総合指数
            coincident_notrend: float32, # 一致指標（トレンドを除く）指数
            lagging: float32, # 遅行指標総合指数
            lagging_notrend: float32, # 遅行指標（トレンドを除く）指数
            monitoring: float32, # 景気対策信号の総合点数
            monitoring_color: str # 景気対策信号
        }
        ```

#### 個別企業の所属産業チェーン TaiwanStockIndustryChain（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）


- データメンテナンス記録：[TaiwanStockIndustryChain の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockIndustryChain)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_industry_chain()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockIndustryChain",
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
                dataset="TaiwanStockIndustryChain"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |      | stock_id  |   industry  |      sub_industry        |    date    |
        |-----:|:----------|-----------:|:-------------------------:|:------------:|
        | 0    |    1218   |    食品     | 冷凍、罐頭、脫水、醃漬食品 |   2025-03-30  |
        | 1    |    1218   |    食品     |          加工食品        |   2025-03-30  |
        | 2    |    1219   |    食品     |          加工食品        |   2025-03-30  |
        | 3    |    1219   |    雲端運算 |          系統整合        |   2025-03-30 |
        | 4    |    1236   |    食品     |          乳製品          |   2025-03-30 |
    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            industry: str, # 所属産業
            sub_industry: str, # サブカテゴリ
            date: str # 更新日
        }
        ```


----------------------------------
#### 台湾の金現物 日次取引情報 TaiwanGoldSpotPrice

- TPEx の金現物の日次相場を提供します。高値、安値、平均約定価格、出来高、約定件数を含みます
- 金現物コード（`data_id`）：`AU9901` 臺銀金（台湾銀行の金）、`AU9902` 一銀金（第一銀行の金）
- データ期間：2015-01-05 ~ now
- データ更新時刻 **月〜金曜 17:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データソース：金融監督管理委員会証券先物局（TPEx）、[政府資料開放授權條款（政府オープンデータ利用許諾条項）第 1 版](https://data.gov.tw/license)に基づく

??? note "価格の単位は「台湾ドル／台銭」、出来高の単位は「台銭」です"
    - すべての価格フィールド（`max`、`min`、`average_price`）は**台湾ドル／台銭**です。1 台銭 = 3.75 グラムです。1 グラムあたりの価格に換算するには 3.75 で割ってください
    - `Trading_Volume`（出来高）の単位は**台銭**です。グラムに換算するには 3.75 を掛けてください
    - 金現物の取引単位は 2025-10-01 から台両が台銭に変更されました。2025-10-01 より前の出来高は台銭に換算済み（1 台両 = 10 台銭）で、全期間で単位は同じです

    これは[金価格 GoldPrice](https://finmind.github.io/ja/tutor/Materials/)（国際金価格）の価格単位とは異なります。比較する際は先に換算してください。

??? note "終値は提供していません。約定のない日は 0 です"
    - データソースが始値と終値を提供していないため、本データセットは高値、安値、平均約定価格で当日の相場を示します。売買代金も提供していません
    - 当日に約定がない場合、`max`、`min`、`average_price`、`Trading_Volume`、`Trading_turnover` はすべて `0` です。約定のあるデータだけが必要な場合は、`Trading_Volume > 0` で絞り込んでください

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_gold_spot_price(
            stock_id='AU9901',
            start_date='2015-01-05',
            end_date='2015-01-09',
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
            "dataset": "TaiwanGoldSpotPrice",
            "data_id": "AU9901",
            "start_date": "2015-01-05",
            "end_date": "2015-01-09",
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
                dataset="TaiwanGoldSpotPrice",
                data_id= "AU9901",
                start_date= "2015-01-05",
                end_date= "2015-01-09"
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
        |    | date       | stock_id |    max |    min |   average_price |   Trading_Volume |   Trading_turnover |
        |---:|:-----------|:---------|-------:|-------:|----------------:|-----------------:|-------------------:|
        |  0 | 2015-01-05 | AU9901   | 4630.0 | 4567.3 |          4593.1 |              210 |                 10 |
        |  1 | 2015-01-06 | AU9901   | 4681.0 | 4640.2 |          4665.1 |              120 |                 10 |
        |  2 | 2015-01-07 | AU9901   | 4719.0 | 4676.4 |          4704.1 |              450 |                 28 |
        |  3 | 2015-01-08 | AU9901   | 4700.9 | 4670.0 |          4681.5 |              210 |                 18 |
        |  4 | 2015-01-09 | AU9901   | 4695.2 | 4664.2 |          4683.8 |              170 |                 13 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 金現物コード。AU9901 臺銀金（台湾銀行）、AU9902 一銀金（第一銀行）
            max: float64, # 高値。当日の最高約定価格（台湾ドル／台銭）、約定がない日は 0
            min: float64, # 安値。当日の最低約定価格（台湾ドル／台銭）、約定がない日は 0
            average_price: float64, # 平均約定価格（台湾ドル／台銭）、約定がない日は 0
            Trading_Volume: int64, # 出来高。単位：台銭（1 台銭 = 3.75 グラム）、2025-10-01 より前は台銭に換算済み
            Trading_turnover: int64 # 約定件数
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_gold_spot_price(
            start_date='2026-12-17',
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
            "dataset": "TaiwanGoldSpotPrice",
            "start_date": "2026-12-17",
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
                dataset="TaiwanGoldSpotPrice",
                start_date= "2026-12-17"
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
        |    | date       | stock_id |   max |   min |   average_price |   Trading_Volume |   Trading_turnover |
        |---:|:-----------|:---------|------:|------:|----------------:|-----------------:|-------------------:|
        |  0 | 2026-12-17 | AU9901   | 14750 | 14608 |         14669.7 |              501 |                128 |
        |  1 | 2026-12-17 | AU9902   | 14728 | 14632 |         14678.2 |               45 |                 16 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 金現物コード。AU9901 臺銀金（台湾銀行）、AU9902 一銀金（第一銀行）
            max: float64, # 高値。当日の最高約定価格（台湾ドル／台銭）、約定がない日は 0
            min: float64, # 安値。当日の最低約定価格（台湾ドル／台銭）、約定がない日は 0
            average_price: float64, # 平均約定価格（台湾ドル／台銭）、約定がない日は 0
            Trading_Volume: int64, # 出来高。単位：台銭（1 台銭 = 3.75 グラム）、2025-10-01 より前は台銭に換算済み
            Trading_turnover: int64 # 約定件数
        }
        ```
