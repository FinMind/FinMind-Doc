
台湾のその他のデータとして、次の 5 種類のデータセットを提供しています。

- [関連ニュース TaiwanStockNews](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwanstocknews)
- [台湾の月次景気対策信号 TaiwanBusinessIndicator](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwanbusinessindicatorbackersponsor)
- [個別企業の所属産業チェーン TaiwanStockIndustryChain](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwanstockindustrychainbackersponsor)
- [台湾の金現物 日次取引情報 TaiwanGoldSpotPrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwangoldspotprice)
- [台湾金利 TaiwanInterestRate](https://finmind.github.io/ja/tutor/TaiwanMarket/Others/#taiwaninterestrate)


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
            start_date='2026-12-01',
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
            "start_date": "2026-12-01",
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
                start_date= "2026-12-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | date | stock_id | link | source | title |
        |---:|:---|:---|:---|:---|:---|
        |  0 | 2026-12-01 01:03:00 | 2330 | https://finance.ettoday.net/news/3281262 | ETtoday財經雲 | 台積電跌5元至2275　台股翻紅漲百點 - ETtoday財經雲 |
        |  1 | 2026-12-01 01:09:56 | 2330 | https://news.pchome.com.tw/finance/nownews/20261201/index-79... | PChome Online 新聞 | 台股開盤下跌不到1點 台積電跌10元 - PChome Online 新聞 |
        |  2 | 2026-12-01 01:18:45 | 2330 | https://tw.news.yahoo.com/%E5%8F%B0%E8%82%A1%E9%96%8B%E7%9B%... | Yahoo新聞 | 台股開盤下跌不到1點 台積電跌10元 - Yahoo新聞 |
        |  3 | 2026-12-01 01:28:35 | 2330 | https://tw.stock.yahoo.com/news/%E4%B8%8D%E6%80%95%E9%BB%83%... | Yahoo股市 | 不怕黃仁勳聽證會亂流？台積電力守平盤價2280元 分析師看好上攻2370元 - Yahoo股市 |
        |  4 | 2026-12-01 01:54:16 | 2330 | https://tw.news.yahoo.com/%E5%BF%AB%E8%A8%8A-%E5%8F%B0%E8%82... | Yahoo新聞 | 快訊／台股翻紅上漲近300點 台積電小漲5元 - Yahoo新聞 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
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

----------------------------------
#### 台湾金利 TaiwanInterestRate

- 台湾の銀行定期預金金利と短期金融市場金利を、合計 9 種類提供します。単位は年利率（%）です
- `data_id` は金利種別 `rate_type`（例：`TimeDeposit`、`InterbankCall`）です。省略可能で、省略した場合は期間内のすべての金利種別を返します
- データ期間：1987-05-31 ~ now（定期預金は 2001-01-31 から。金利種別ごとの開始日は下記を参照）
- データ更新時刻 **毎月（翌月に公表）**。実際の更新時刻は API のデータに準じます
- データソース：台湾の中央銀行（中華民国中央銀行）、[政府資料開放授權條款（政府オープンデータ利用許諾条項）第 1 版](https://data.gov.tw/license)に基づく
- 各国中央銀行の政策金利は[政策金利 InterestRate](https://finmind.github.io/ja/tutor/InterestRate/#interestrate)をご覧ください

??? note "金利種別・期間・開始日"
    | `rate_type` | 金利種別 | 期間 `tenor` | データ期間 |
    |:---|:---|:---|:---|
    | `TimeDeposit` | 定期預金 | `1M` `3M` `6M` `9M` `1Y` `2Y` `3Y` | 2001-01 ~ now |
    | `InterbankCall` | インターバンク・コール | `ALL` | 1991-10 ~ now |
    | `CommercialPaperPrimary` | コマーシャルペーパー（発行市場） | `1-30D` `31-90D` `91-180D` | 1987-05 ~ now |
    | `CommercialPaperSecondary` | コマーシャルペーパー（流通市場） | `1-30D` `31-90D` `91-180D` | 1987-05 ~ now |
    | `NegotiableCDSecondary` | 譲渡性預金（流通市場） | `1-90D` `91-180D` | 1987-05 ~ now |
    | `BankersAcceptanceSecondary` | 銀行引受手形（流通市場） | `1-30D` `31-90D` `91-180D` | 1987-05 ~ 2020-05 |
    | `TreasuryBillPrimary` | 国庫短期証券（発行市場） | `1-91D` `92-182D` `183-364D` | 1987-09 ~ now |
    | `TreasuryBillSecondary` | 国庫短期証券（流通市場） | `1-30D` `31-91D` `92-182D` | 2003-01 ~ now |
    | `BondRepoSecondary` | 国債レポ取引（流通市場） | `1-30D` `31-90D` `91-180D` | 1998-01 ~ now |

    - 期間：`M` は月、`Y` は年、`D` は日です。インターバンク・コールは期間の区分がなく、`ALL` です。
    - 定期預金の `institution` は銀行名（中国語表記）、`rate_method` は固定金利 `fixed` または変動金利 `floating` です。その他の金利の `institution` は `市場`、`rate_method` は空文字列です。
    - 銀行名：`臺灣銀行`（台湾銀行）、`合作金庫`（合作金庫銀行）、`第一銀行`（第一銀行）、`華南銀行`（華南銀行）、`土地銀行`（台湾土地銀行）、`彰化銀行`（彰化銀行）。

??? note "ご利用前の注意：公表時期、金利の基準、欠損値"
    - **翌月に公表**：`date` はデータ対象月の最終日で、公表日ではありません。例えば 2026-11-30 のデータは 2026-12 に公表されました。バックテストでは前月の値を使ってください。その時点で前月の値が未公表の場合は、さらに 1 か月前の値を使い、未公表のデータを使わないようにしてください。
    - **金利の基準**：定期預金は月末の店頭表示金利、インターバンク・コールは月中平均です。この 2 つは数値の比較から確認したものです。その他の市場金利の基準は、データソースに説明がありません。
    - **対象銀行**：定期預金は大手 5 行が対象です。2008-11 に対象銀行が入れ替わり、`彰化銀行`は 2008-11 まで、`土地銀行`は 2008-11 からの提供で、この月は両行のデータがあります。`臺灣銀行`、`合作金庫`、`第一銀行`、`華南銀行`は全期間のデータがあります。平均を計算する際は、対象銀行の変更にご注意ください。
    - **気配がない月は行がありません**：気配がない月を 0 で補完することはありません。国庫短期証券は毎月データがあるわけではないため、連続した時系列としての利用には適しません。

??? note "主な用途"
    - 台湾株の 3 ファクターモデル：第一銀行の 1 年物固定金利定期預金がよく使われます（`TimeDeposit`、`第一銀行`、`1Y`、`fixed`）。
    - オプションの価格評価：流通市場の 30 日以内のコマーシャルペーパーがよく使われます（`CommercialPaperSecondary`、`1-30D`）。
    - 値はすべて年利率（%）です。月次リターンや日次リターンに使う場合は、先に換算してください。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_interest_rate(
            rate_type='TimeDeposit',
            start_date='2026-07-01',
            end_date='2026-11-30',
        )
        # 第一銀行、1 年物、固定金利
        df = df[
            (df["institution"] == "第一銀行")
            & (df["tenor"] == "1Y")
            & (df["rate_method"] == "fixed")
        ].reset_index(drop=True)
        print(df.head())
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanInterestRate",
            "data_id": "TimeDeposit",
            "start_date": "2026-07-01",
            "end_date": "2026-11-30",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        # 第一銀行、1 年物、固定金利
        df = df[
            (df["institution"] == "第一銀行")
            & (df["tenor"] == "1Y")
            & (df["rate_method"] == "fixed")
        ].reset_index(drop=True)
        print(df.head())

        ```
    === "R"
        ```R
        library(httr)
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanInterestRate",
                data_id="TimeDeposit",
                start_date="2026-07-01",
                end_date="2026-11-30"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = do.call('rbind', lapply(data$data, as.data.frame))
        # 第一銀行、1 年物、固定金利
        df = subset(df, institution == "第一銀行" & tenor == "1Y" & rate_method == "fixed")
        head(df, 5)

        ```

!!! output
    === "DataFrame"
        |    | date | rate_type | institution | tenor | rate_method | annual_rate |
        |---:|:---|:---|:---|:---|:---|---:|
        |  0 | 2026-07-31 | TimeDeposit | 第一銀行 | 1Y | fixed | 1.7 |
        |  1 | 2026-08-31 | TimeDeposit | 第一銀行 | 1Y | fixed | 1.7 |
        |  2 | 2026-09-30 | TimeDeposit | 第一銀行 | 1Y | fixed | 1.7 |
        |  3 | 2026-10-31 | TimeDeposit | 第一銀行 | 1Y | fixed | 1.7 |
        |  4 | 2026-11-30 | TimeDeposit | 第一銀行 | 1Y | fixed | 1.7 |
    === "Schema"
        ```
        {
            date: str, # 日付（データ対象月の最終日）
            rate_type: str, # 金利種別
            institution: str, # 機関。銀行名、市場金利は「市場」
            tenor: str, # 期間
            rate_method: str, # 計算方式。定期預金は fixed／floating、市場金利は空文字列
            annual_rate: float64 # 年利率（%）
        }
        ```
    === "フィールド説明"
        | フィールド | 型 | 説明 |
        |:---|:---|:---|
        | `date` | str | 日付（データ対象月の最終日） |
        | `rate_type` | str | 金利種別 |
        | `institution` | str | 機関。銀行名、市場金利は「市場」 |
        | `tenor` | str | 期間 |
        | `rate_method` | str | 計算方式。定期預金は fixed／floating、市場金利は空文字列 |
        | `annual_rate` | float64 | 年利率（%） |

#### data_id を指定せず、全金利種別を一括取得

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_interest_rate(
            start_date='2026-11-01',
            end_date='2026-11-30',
        )
        print(df.head())
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanInterestRate",
            "start_date": "2026-11-01",
            "end_date": "2026-11-30",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df.head())

        ```
    === "R"
        ```R
        library(httr)
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanInterestRate",
                start_date="2026-11-01",
                end_date="2026-11-30"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = do.call('rbind', lapply(data$data, as.data.frame))
        head(df, 5)

        ```

!!! output
    === "DataFrame"
        |    | date | rate_type | institution | tenor | rate_method | annual_rate |
        |---:|:---|:---|:---|:---|:---|---:|
        |  0 | 2026-11-30 | BondRepoSecondary | 市場 | 1-30D |  | 1.379 |
        |  1 | 2026-11-30 | BondRepoSecondary | 市場 | 31-90D |  | 1.41 |
        |  2 | 2026-11-30 | BondRepoSecondary | 市場 | 91-180D |  | 1.491 |
        |  3 | 2026-11-30 | CommercialPaperPrimary | 市場 | 1-30D |  | 1.91 |
        |  4 | 2026-11-30 | CommercialPaperPrimary | 市場 | 31-90D |  | 1.98 |
    === "Schema"
        ```
        {
            date: str, # 日付（データ対象月の最終日）
            rate_type: str, # 金利種別
            institution: str, # 機関。銀行名、市場金利は「市場」
            tenor: str, # 期間
            rate_method: str, # 計算方式。定期預金は fixed／floating、市場金利は空文字列
            annual_rate: float64 # 年利率（%）
        }
        ```
    === "フィールド説明"
        | フィールド | 型 | 説明 |
        |:---|:---|:---|
        | `date` | str | 日付（データ対象月の最終日） |
        | `rate_type` | str | 金利種別 |
        | `institution` | str | 機関。銀行名、市場金利は「市場」 |
        | `tenor` | str | 期間 |
        | `rate_method` | str | 計算方式。定期預金は fixed／floating、市場金利は空文字列 |
        | `annual_rate` | float64 | 年利率（%） |
