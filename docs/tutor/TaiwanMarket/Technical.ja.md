台湾株のテクニカルデータとして、次の 22 種類のデータセットを提供しています。

- [台湾株一覧 TaiwanStockInfo](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockinfo)
- [業種分類の変遷 TaiwanStockIndustryCategoryHistory](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockindustrycategoryhistory)
- [台湾株一覧（ワラントを含む） TaiwanStockInfoWithWarrant](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockinfowithwarrant)
- [台湾ワラント 対象銘柄対照表 TaiwanStockInfoWithWarrantSummary](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockinfowithwarrantsummarysponsor)
- [台湾株 取引日 TaiwanStockTradingDate](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstocktradingdate)
- [台湾株 株価 TaiwanStockPrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockprice)
- [時間外固定価格取引 TaiwanStockAfterHoursFixedPriceTrading](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockafterhoursfixedpricetrading)
- [台湾株 週足 TaiwanStockWeekPrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockweekpricebackersponsor)
- [台湾株 月足 TaiwanStockMonthPrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockmonthpricebackersponsor)
- [台湾株 調整後株価 TaiwanStockPriceAdj](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockpriceadjbackersponsor)
- [台湾株 ヒストリカルティック（歩み値） TaiwanStockPriceTick](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockpricetickbackersponsor)
- [台湾株 個別銘柄の PER・PBR TaiwanStockPER](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#perpbr-taiwanstockper)
- [5秒ごとの注文・約定統計 TaiwanStockStatisticsOfOrderBookAndTrade](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#5-taiwanstockstatisticsoforderbookandtrade)
- [台湾加権指数 TaiwanVariousIndicators5Seconds](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanvariousindicators5seconds)
- [デイトレード対象銘柄と売買高・売買代金 TaiwanStockDayTrading](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockdaytrading)
- [加権・TPEx 配当込み指数（トータルリターン指数） TaiwanStockTotalReturnIndex](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#tpex-taiwanstocktotalreturnindex)
- [台湾株 個別銘柄の10年移動平均線 TaiwanStock10Year](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#10-taiwanstock10yearbackersponsor)
- [台湾株 分足 TaiwanStockKBar](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockkbarsponsor)
- [5秒ごとの指数統計 TaiwanStockEvery5SecondsIndex](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#5-taiwanstockevery5secondsindexbackersponsor)
- [台湾株 売買停止のお知らせ TaiwanStockSuspended](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstocksuspendedbackersponsor)
- [売り先行デイトレード停止の予告 TaiwanStockDayTradingSuspension](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockdaytradingsuspensionbackersponsor)
- [日次の値幅制限価格（ストップ高・ストップ安） TaiwanStockPriceLimit](https://finmind.github.io/ja/tutor/TaiwanMarket/Technical/#taiwanstockpricelimitbackersponsor)


----------------------------------
#### 台湾株一覧 TaiwanStockInfo

- 台湾の全銘柄（上場・店頭・興櫃）の銘柄名、コード、業種を一覧にしたデータです。
- データ更新時刻 **毎日 1:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockInfo の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockInfo)

??? note "市場変更した銘柄は複数の行が残ります：`date` が最新の行を現在の市場区分としてください"
    興櫃から上場 / 店頭へ移った銘柄については、`emerging` と `twse` / `tpex` の 2 行が残ります。`emerging` の行の `date` はその銘柄が興櫃を離れた日付のままで、`twse` / `tpex` の行の `date` が当日になります。そのため、**`type == "emerging"` だけで絞り込むと、すでに市場変更した銘柄も含まれてしまいます**。同じ `stock_id` の中で `date` が最新の行を使ってください。`TaiwanStockPriceTick` と `TaiwanStockKBar` は `volume` の単位が市場区分によって異なるため（上場 / 店頭は「張」（1張＝1,000株）、興櫃は「株」）、これらを使うときは特に重要です。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_info()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockInfo",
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
                dataset = "TaiwanStockInfo"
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
        |    | industry_category   |   stock_id | stock_name   | type   | date       |
        |---:|:--------------------|-----------:|:-------------|:-------|:-----------|
        |  0 | ETF                 |       0050 | 元大台灣50   | twse   | 2021-10-05 |
        |  1 | ETF                 |       0051 | 元大中型100  | twse   | 2021-10-05 |
        |  2 | ETF                 |       0052 | 富邦科技     | twse   | 2021-10-05 |
        |  3 | ETF                 |       0053 | 元大電子     | twse   | 2021-10-05 |
        |  4 | ETF                 |       0054 | 元大台商50   | twse   | 2021-10-05 |
    === "Schema"
        ```
        {
            industry_category: str, # 業種
            stock_id: str, # 銘柄コード
            stock_name: str, # 銘柄名
            type: str, # 市場区分
            date: str # 更新日
        }
        ```


----------------------------------
#### 業種分類の変遷 TaiwanStockIndustryCategoryHistory

- 台湾の上場・店頭・興櫃株式の業種分類の変遷を提供します。各銘柄がどの期間にどの業種に属していたかがわかります。
- データ期間：2016-01-26 ~ now（上場・店頭は 2016-01-26 から、興櫃は 2018-07-19 から）
- データ更新時刻 **月〜金曜 19:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データソース：台湾証券取引所の ISIN 一覧（過去の時点はウェブアーカイブから取得）
- `data_id`（銘柄コード）は省略でき、省略すると全銘柄の変遷を返します。本データには日付による絞り込みがないため、`start_date` も省略できます。
- `TaiwanStockInfo` は各銘柄の現在の分類のみを保持します。ある時点での業種を調べるには、本データをご利用ください。

??? note "期間の意味：`start_date`、`end_date` は確認された日付であり、公式の発効日ではありません"
    各行は、同じ銘柄について同じ市場区分（`type`）と業種（`industry_category`）が連続して確認された 1 つの期間を表します。`seq` は 0 から始まる時系列の番号です。`start_date` はその期間で最初に確認された日付、`end_date` は最後に確認された日付なので、**実際の変更日は「前の期間の `end_date` より後、この期間の `start_date` 以前」にあります**。

    - 各銘柄の最後の期間の `end_date` は最新の確認日と同じで、その期間が現在の分類です。
    - 初期の確認時点は数週間から 2 年の間隔があるため、変更日は上記の範囲内としか特定できません。提供開始後は取引日ごとに更新しており、以降の変更は 1 取引日単位で特定できます。
    - 最初の期間の `start_date` は最も古い確認日（上場・店頭は 2016-01-26、興櫃は 2018-07-19）であり、その分類がその日から始まったことを意味するものではありません。
    - 業種は公式の原文（中国語）のままです。公式の分類名の変更（例：2023-07-03 から「觀光事業」が「觀光餐旅」に変更）でも新しい期間に分かれます。市場区分の変更（例：店頭から上場）も同様です。
    - 例：2340 は「光電業」から「半導體業」へ、9930 は「其他業」から「綠能環保」へ変更されました。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_industry_category_history(
            stock_id="2340",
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
            "dataset": "TaiwanStockIndustryCategoryHistory",
            "data_id": "2340",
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
                dataset = "TaiwanStockIndustryCategoryHistory",
                data_id = "2340"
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
        |    |   stock_id |   seq | stock_name   | type   | industry_category   | start_date   | end_date   |
        |---:|-----------:|------:|:-------------|:-------|:--------------------|:-------------|:-----------|
        |  0 |       2340 |     0 | 台亞         | twse   | 光電業              | 2016-01-26   | 2022-02-20 |
        |  1 |       2340 |     1 | 台亞         | twse   | 半導體業            | 2023-12-03   | 2026-12-29 |
    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            seq: int64, # 期間の番号（0 から、時系列順）
            stock_name: str, # 銘柄名（その期間で最後に確認された名称）
            type: str, # 市場区分：twse 上場 / tpex 店頭 / emerging 興櫃
            industry_category: str, # 業種（公式の原文）
            start_date: str, # その期間で最初に確認された日付
            end_date: str # その期間で最後に確認された日付
        }
        ```


----------------------------------
#### 台湾株一覧（ワラントを含む） TaiwanStockInfoWithWarrant

- 台湾の全銘柄（上場・店頭・興櫃）の株式とワラントの名称、コード、業種を一覧にしたデータです。
- データ量は 5 万件を超えます
- データ更新時刻 **毎日 1:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockInfoWithWarrant の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockInfoWithWarrant)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_info_with_warrant()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockInfoWithWarrant",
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
                dataset = "TaiwanStockInfoWithWarrant"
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
        |    | industry_category   |   stock_id | stock_name   | type   | date       |
        |---:|:--------------------|-----------:|:-------------|:-------|:-----------|
        |  0 | ETF                 |       0050 | 元大台灣50   | twse   | 2021-10-05 |
        |  1 | ETF                 |       0051 | 元大中型100  | twse   | 2021-10-05 |
        |  2 | ETF                 |       0052 | 富邦科技     | twse   | 2021-10-05 |
        |  3 | ETF                 |       0053 | 元大電子     | twse   | 2021-10-05 |
        |  4 | ETF                 |       0054 | 元大台商50   | twse   | 2021-10-05 |
    === "Schema"
        ```
        {
            industry_category: str, # 業種
            stock_id: str, # 銘柄コード
            stock_name: str, # 銘柄名
            type: str, # 市場区分
            date: str # 更新日
        }
        ```

----------------------------------
#### 台湾ワラント 対象銘柄対照表 TaiwanStockInfoWithWarrantSummary（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- ワラントと対象銘柄の対照表を提供します。（ワラントのデータを含むためデータ量が大きく、取得に約 1 分かかります。）
- **上場 (TWSE) と店頭 (TPEX)** のワラントについて、対象銘柄（原資産の株式 `target_stock_id`）との対照を収録しています。店頭ワラントの対照は **2011-01-03** まで遡り、原資産の銘柄コードから対応するワラント（満期済みやコードが再利用された過去のワラントを含む）を逆引きできます。
- データ更新時刻 **毎日 1:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockInfoWithWarrantSummary の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockInfoWithWarrantSummary)

??? note "同じワラントコードが異なる対象銘柄に対応することがあります"
    ワラントには満期日があり、**同じワラントコード (`stock_id`) は、満期による上場廃止後に回収され、別の銘柄を対象とする新しいワラントに再び割り当てられます**。そのため、同じ `stock_id` が本データに複数回現れ、それぞれ異なる対象銘柄 (`target_stock_id`) に対応し、それぞれの `date`（上場日）と `end_date`（最終取引日）を持つことがあります。

    あるワラントコードが特定の日付にどの銘柄に対応するかを判断するときは、**「検索日がその行の `date` ～ `end_date` の範囲内にあること」**を基準にしてください。同じコードでも時期の異なるワラントは期間が重ならないため、自然に区別できます。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_stock_info_with_warrant_summary(
            stock_id='2330', # 省略可
            start_date='2020-04-06', # 省略可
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
            "dataset": "TaiwanStockInfoWithWarrantSummary",
            "data_id": "2330",# パラメータは省略可
            "start_date": "2020-04-06",# パラメータは省略可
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
                dataset = "TaiwanStockInfoWithWarrantSummary",
                data_id = "2330",# パラメータは省略可
                start_date = "2020-04-06"# パラメータは省略可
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
        |    |   stock_id | date       |   close |   target_stock_id |   target_close | type   | fulfillment_method   | end_date   | fulfillment_start_date   | fulfillment_end_date   |   exercise_ratio |   fulfillment_price |
        |---:|-----------:|:-----------|--------:|------------------:|---------------:|:-------|:---------------------|:-----------|:-------------------------|:-----------------------|-----------------:|--------------------:|
        |  0 |     052018 | 2023-07-18 |       0 |              2330 |              0 | 認購   | 美式                 | 2025-07-15 | 2023-07-18               | 2025-07-17             |             0.1  |                   0 |
        |  1 |     052405 | 2023-07-21 |       0 |              2330 |              0 | 認購   | 美式                 | 2025-07-17 | 2023-07-21               | 2025-07-21             |             0.01 |                   0 |
        |  2 |     057397 | 2023-09-04 |       0 |              2330 |              0 | 認購   | 美式                 | 2025-09-01 | 2023-09-04               | 2025-09-03             |             0.03 |                   0 |
        |  3 |     057607 | 2023-09-06 |       0 |              2330 |              0 | 認購   | 美式                 | 2025-09-03 | 2023-09-06               | 2025-09-05             |             0.06 |                   0 |
        |  4 |     060985 | 2023-10-03 |       0 |              2330 |              0 | 認購   | 美式                 | 2025-09-30 | 2023-10-03               | 2025-10-02             |             0.03 |                   0 |
    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            date: str, # 上場日
            close: float, # 終値
            target_stock_id: str, # 対象銘柄のコード
            target_close: float, # 対象銘柄の終値
            type: str, # ワラントの種類
            fulfillment_method: str, # 行使方式
            end_date: str, # 最終取引日
            fulfillment_start_date: str, # 行使開始日
            fulfillment_end_date: str, # 行使期限日
            exercise_ratio: float, # 行使比率
            fulfillment_price: float # 権利行使価格
        }
        ```

----------------------------------
#### 台湾株 取引日 TaiwanStockTradingDate

- 台湾株の取引日を提供します。
- データ更新時刻：月〜金曜 18:00（台湾時間）。実際の更新時刻は API のデータに準じます。
- データメンテナンス記録：[TaiwanStockTradingDate の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockTradingDate)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_trading_date()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockTradingDate",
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
                dataset = "TaiwanStockTradingDate"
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
        |    | date       |
        |---:|:-----------|
        |  0 | 2005-01-03 |
        |  1 | 2005-01-04 |
        |  2 | 2005-01-05 |
        |  3 | 2005-01-06 |
        |  4 | 2005-01-07 |
    === "Schema"
        ```
        {
            date: str # 取引日
        }
        ```

----------------------------------
#### 株価の日次取引情報 TaiwanStockPrice

- 台湾株（上場・店頭・興櫃）の日次取引情報を提供します。
- データ期間：1994-10-01 ~ now
- データ更新時刻 **月〜金曜 17:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPrice)

??? warning "興櫃銘柄：`open` は「前日の平均価格」のため、当日の高値・安値の範囲外になることがあります（データの誤りではありません）"
    興櫃株式は**相対交渉取引で、始値がありません**。そのため本データでは、興櫃銘柄の `open` には当日の始値ではなく**「前日の平均価格」**を入れています。`max` / `min` / `close` は当日の高値 / 安値 / 最終約定価格で、いずれも正しく利用できます。

    このため、興櫃銘柄の値動きが大きいときは `open` が `max` より高い、または `min` より低いことがよくありますが、これは**フィールド定義の違いであり、データの誤りではありません**。ローソク足を描く際は `max` / `min` / `close` を使うか、`open` を前日の平均価格として扱ってください。

    **例**：6515 穎崴 2020-03-19（当時は興櫃）→ `open=218.06`、`max=200`、`min=170`、`close=174.9`。このうち 218.06 が当日の「前日の平均価格」です。この銘柄はその後上場し、上場後のデータは通常どおりです。

    **もう 1 つのケース：興櫃の登録初日は `open=0`。** 興櫃の `open` は「前日の平均価格」なので、銘柄の**最初の取引日**には参照できる「前日」がなく、`open` は `0` と表示されます。`max` / `min` / `close` は当日の正しい値で、翌日からは `open` に通常の前日の平均価格が入ります。これも同様にフィールド定義の違いであり、データの誤りではありません。

    **例**：8272 全景 2023-10-17（興櫃の登録初日）→ `open=0`、`max=136`、`min=112.5`、`close=130`。翌日の 2023-10-18 は `open=129.39` で、2023-10-17 の平均価格です。このルールは `TaiwanStockPriceAdj`（調整後株価）にも当てはまります。調整後の価格は元の価格に調整係数を掛けたものなので、`0` はそのまま引き継がれます。

??? warning "当日に公表された約定価格がない銘柄は、`open` / `max` / `min` / `close` がすべて `0` になります（データの誤りではありません）"
    台湾証券取引所と TPEx の日次の個別銘柄相場では、**当日に公表された約定価格がない**銘柄の四本値は `--` と表示されます。本データは元の公表内容に従って数値 `0` に変換しているため、その銘柄の当日の `open` / `max` / `min` / `close` / `spread` は同時に `0` になります。これは**元の公表に価格がない**ためであり、取得漏れではありません。

    この状況は**どの市場区分でも起こり得ます**（上場・店頭・興櫃のいずれも）。前述の興櫃の `open` のフィールド定義とは関係ありません。銘柄の売買停止、当日の約定が皆無、または当日の約定がわずかで公表価格が形成されなかった場合が、これに当たります。

    **例 1（約定が皆無）**：2317 鴻海 2025-07-30 → `Trading_Volume=0`、`open`/`max`/`min`/`close` はすべて `0`。台湾証券取引所のその日の公表も「売買株数 0、四本値 `--`」です。前取引日の 2025-07-29（`close=171.5`）と翌取引日の 2025-07-31（`close=178`）のデータはいずれも通常どおりです。

    **例 2（出来高はあるが公表価格がない）**：9929 秋雨 2025-07-31 → `Trading_Volume=451` ですが、`open`/`max`/`min`/`close` は `0` です。台湾証券取引所の公表も「売買株数 451、四本値 `--`」です。

    **判断方法**：例 2 のようなケースがあるため、**`Trading_Volume > 0` だけで絞り込まないでください**。この条件では「出来高はあるが価格がない」行を見落とします。価格フィールドで直接判断することをおすすめします：

    ```python
    df = df[df["close"] > 0]          # 公表された約定価格のある取引日だけを残す
    # または前取引日の終値で補完する
    df["close"] = df["close"].replace(0, method="ffill")
    ```

    **`TaiwanStockPriceAdj` との違い**：調整後株価のデータでは、このような日付でも `0` には**ならず**、前取引日の調整後価格を引き継ぎます（`Trading_Volume` は当日の実際の値のままです）。たとえば 2317 鴻海の 2025-07-30 は、`TaiwanStockPriceAdj` では `open=169.94`、`max=170.43`、`min=166.06`、`close=166.54` で、2025-07-29 の調整後価格です。「価格のない日に `0` を残さない」系列が必要な場合は `TaiwanStockPriceAdj` をご利用ください。どの日に公表価格がなかったかを識別する必要がある場合は、`TaiwanStockPrice` の `0` を基準にしてください。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_daily(
            stock_id='2330',
            start_date='2020-04-02',
            end_date='2020-04-12'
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
            "dataset": "TaiwanStockPrice",
            "data_id": "2330",
            "start_date": "2020-04-02",
            "end_date": "2020-04-12",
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
                dataset="TaiwanStockPrice",
                data_id= "2330",
                start_date= "2020-04-02",
                end_date= "2020-04-08"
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
        df = api.taiwan_stock_daily(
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
        |    | date       |   stock_id |   Trading_Volume |   Trading_money |   open |   max |   min |   close |   spread |   Trading_turnover |
        |---:|:-----------|-----------:|-----------------:|----------------:|-------:|------:|------:|--------:|---------:|-------------------:|
        |  0 | 2020-04-06 |       2330 |         59712754 |     16324198154 |  273   | 275.5 | 270   |   275.5 |      4   |              19971 |
        |  1 | 2020-04-07 |       2330 |         48887346 |     13817936851 |  283.5 | 284   | 280.5 |   283   |      7.5 |              24281 |
        |  2 | 2020-04-08 |       2330 |         38698826 |     11016972354 |  285   | 285.5 | 283   |   285   |      2   |              19126 |
        |  3 | 2020-04-09 |       2330 |         29276430 |      8346209654 |  287.5 | 288   | 282.5 |   283   |     -2   |              15271 |
        |  4 | 2020-04-10 |       2330 |         28206858 |      7894277586 |  280   | 282   | 279   |   279.5 |     -3.5 |              15833 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            Trading_Volume: int64, # 出来高
            Trading_money: int64, # 売買代金
            open: float64, # 始値
            max: float64, # 高値
            min: float64, # 安値
            close: float64, # 終値
            spread: float64, # 騰落幅
            Trading_turnover: float32 # 取引件数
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
            start_date='2020-04-06',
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
            "dataset": "TaiwanStockPrice",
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
                dataset="TaiwanStockPrice",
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
        |    | date       |   stock_id |   Trading_Volume |   Trading_money |   open |   max |   min |   close |   spread |   Trading_turnover |
        |---:|:-----------|-----------:|-----------------:|----------------:|-------:|------:|------:|--------:|---------:|-------------------:|
        |  0 | 2020-04-06 |       0050 |         12207626 |       935731083 |  76.95 | 77.1  | 75.75 |   77.05 |     1.15 |               5824 |
        |  1 | 2020-04-06 |       0051 |            33000 |          953030 |  29.05 | 29.05 | 28.74 |   29.05 |     0.38 |                 21 |
        |  2 | 2020-04-06 |       0052 |           178700 |        10660088 |  59.4  | 60.05 | 58.75 |   60    |     1.25 |                 56 |
        |  3 | 2020-04-06 |       0053 |            17000 |          589750 |  34.66 | 35    | 34.48 |   34.84 |     0.18 |                 17 |
        |  4 | 2020-04-06 |       0054 |            10000 |          200040 |  19.87 | 20.03 | 19.87 |   20.03 |     0    |                  4 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            Trading_Volume: int64, # 出来高
            Trading_money: int64, # 売買代金
            open: float64, # 始値
            max: float64, # 高値
            min: float64, # 安値
            close: float64, # 終値
            spread: float64, # 騰落幅
            Trading_turnover: int64 # 取引件数
        }
        ```


----------------------------------

#### 時間外固定価格取引 TaiwanStockAfterHoursFixedPriceTrading

- 台湾株（上場・店頭）の各証券について、日次の時間外固定価格取引（当日の終値で約定）の結果を提供します。約定価格、出来高、約定件数、売買代金、および約定後に残った未約定の買い数量・売り数量を含みます
- データ期間：2004-12-24 ~ now（上場は 2004-12-24、店頭は 2011-01-03 から）
- データ更新時刻 **月〜金曜 15:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockAfterHoursFixedPriceTrading の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockAfterHoursFixedPriceTrading)

??? note "`volume`、`unfilled_buy_volume`、`unfilled_sell_volume` の単位は「張」であり、株ではありません"
    本データの `volume`（出来高）、`unfilled_buy_volume`（未約定の買い数量）、`unfilled_sell_volume`（未約定の売り数量）は、いずれも取引所が公表する**取引単位（張）**のままです。一般の株式は 1 張 = 1,000 株で、外貨建ての ETF などはそれぞれの取引単位によります。本データでは株数に換算していません。これは `TaiwanStockPrice` の `Trading_Volume`（単位は株）とは異なるため、比較する際は先に換算してください。

??? note "時間外の約定がない行も含め、当日の全証券を収録しています"
    本データは取引所の公表表にある**全証券**を収録しています。当日に時間外固定価格取引の約定がない証券にも 1 行あり、その `volume`、`trading_turnover`、`trading_money` は `0` です。このような約定のない行の `price` は次のとおりです：

    - **上場**（`market="twse"`）：当日の固定価格、すなわち当日の終値
    - **店頭**（`market="tpex"`）：`0`

    実際に時間外の約定があるデータだけが必要な場合は、`volume > 0` で絞り込んでください。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_after_hours_fixed_price_trading(
            stock_id='2330',
            start_date='2025-09-22',
            end_date='2025-09-26',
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
            "dataset": "TaiwanStockAfterHoursFixedPriceTrading",
            "data_id": "2330",
            "start_date": "2025-09-22",
            "end_date": "2025-09-26",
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
                dataset="TaiwanStockAfterHoursFixedPriceTrading",
                data_id= "2330",
                start_date= "2025-09-22",
                end_date= "2025-09-26"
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
        df = api.taiwan_stock_after_hours_fixed_price_trading(
            stock_id_list=['2330', '2317', '2454', '3008'],
            start_date='2025-01-01',
            end_date='2025-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       |   stock_id | market   |   price |   volume |   trading_turnover |   trading_money |   unfilled_buy_volume |   unfilled_sell_volume |
        |---:|:-----------|-----------:|:---------|--------:|---------:|-------------------:|----------------:|----------------------:|-----------------------:|
        |  0 | 2025-09-22 |       2330 | twse     |    1295 |       97 |                 68 |       125615000 |                    50 |                      0 |
        |  1 | 2025-09-23 |       2330 | twse     |    1340 |       97 |                 75 |       129980000 |                     0 |                    158 |
        |  2 | 2025-09-24 |       2330 | twse     |    1340 |      100 |                 76 |       134000000 |                    20 |                      0 |
        |  3 | 2025-09-25 |       2330 | twse     |    1320 |       57 |                 50 |        75240000 |                   231 |                      0 |
        |  4 | 2025-09-26 |       2330 | twse     |    1300 |       77 |                 68 |       100100000 |                    84 |                      0 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            market: str, # 市場区分。twse 上場、tpex 店頭
            price: float64, # 約定価格。時間外固定価格取引の約定価格（台湾ドル）
            volume: int64, # 出来高。単位：張（1張＝1,000株）
            trading_turnover: int64, # 約定件数
            trading_money: int64, # 売買代金（台湾ドル）
            unfilled_buy_volume: int64, # 未約定の買い数量。約定後に残った買い注文の数量（張）
            unfilled_sell_volume: int64 # 未約定の売り数量。約定後に残った売り注文の数量（張）
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_after_hours_fixed_price_trading(
            start_date='2025-09-22',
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
            "dataset": "TaiwanStockAfterHoursFixedPriceTrading",
            "start_date": "2025-09-22",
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
                dataset="TaiwanStockAfterHoursFixedPriceTrading",
                start_date= "2025-09-22"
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
        |    | date       | stock_id | market   |   price |   volume |   trading_turnover |   trading_money |   unfilled_buy_volume |   unfilled_sell_volume |
        |---:|:-----------|:---------|:---------|--------:|---------:|-------------------:|----------------:|----------------------:|-----------------------:|
        |  0 | 2025-09-22 | 0050     | twse     |   57.4  |      155 |                105 |         8897000 |                   123 |                      0 |
        |  1 | 2025-09-22 | 0051     | twse     |   86.3  |        0 |                  0 |               0 |                     4 |                      0 |
        |  2 | 2025-09-22 | 0052     | twse     |  226.25 |        0 |                  0 |               0 |                     0 |                      0 |
        |  3 | 2025-09-22 | 0053     | twse     |  125.55 |        0 |                  0 |               0 |                     0 |                      0 |
        |  4 | 2025-09-22 | 0055     | twse     |   30.74 |        0 |                  0 |               0 |                     0 |                      0 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            market: str, # 市場区分。twse 上場、tpex 店頭
            price: float64, # 約定価格。時間外固定価格取引の約定価格（台湾ドル）
            volume: int64, # 出来高。単位：張（1張＝1,000株）
            trading_turnover: int64, # 約定件数
            trading_money: int64, # 売買代金（台湾ドル）
            unfilled_buy_volume: int64, # 未約定の買い数量。約定後に残った買い注文の数量（張）
            unfilled_sell_volume: int64 # 未約定の売り数量。約定後に残った売り注文の数量（張）
        }
        ```


----------------------------------

#### 台湾株 週足 TaiwanStockWeekPrice（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- 台湾株（上場・店頭・興櫃）の日次取引情報を提供します。
- データ期間：2000-01-01 ~ now
- データ更新時刻 **月〜金曜 17:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockWeekPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockWeekPrice)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_weekly(
            stock_id='2330',
            start_date='2020-04-02',
            end_date='2020-04-12'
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
            "dataset": "TaiwanStockWeekPrice",
            "data_id": "2330",
            "start_date": "2020-04-02",
            "end_date": "2020-04-12",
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
                dataset="TaiwanStockWeekPrice",
                data_id= "2330",
                start_date= "2020-04-02",
                end_date= "2020-04-08"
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
        df = api.taiwan_stock_weekly(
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
        |    |  stock_id  |  yweek  | max | min | trading_volume | trading_money | trading_turnover |    date    |  close  |   open |   spread |
        |---:|:-----------|:--------|-----|----:|---------------:|--------------:|-----------------:|-----------:|--------:|-------:|---------:|
        |  0 |    2330    | 2020W15 | 288 | 270 |    409564428   |  114799189198 |      188964      | 2020-04-06 |  279.5  |   273  |      8   |

    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            yweek: str, # 週の日付
            max: float64, # 高値
            min: float64, # 安値
            trading_volume: int64, # 出来高
            trading_money: int64, # 売買代金
            trading_turnover: float32, # 取引件数
            date: str, # 日付
            close: float64, # 終値
            open: float64, # 始値
            spread: float64 # 騰落幅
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
            "dataset": "TaiwanStockWeekPrice",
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
                dataset="TaiwanStockWeekPrice",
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
        |    |  stock_id  |  yweek  | max | min | trading_volume | trading_money | trading_turnover |    date    |  close  |   open |   spread |
        |---:|:-----------|:--------|-----|----:|---------------:|--------------:|-----------------:|-----------:|--------:|-------:|---------:|
        |  0 |    2330    | 2020W15 | 288 | 270 |    409564428   |  114799189198 |      188964      | 2020-04-06 |  279.5  |   273  |      8   |

    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            yweek: str, # 週の日付
            max: float64, # 高値
            min: float64, # 安値
            trading_volume: int64, # 出来高
            trading_money: int64, # 売買代金
            trading_turnover: float32, # 取引件数
            date: str, # 日付
            close: float64, # 終値
            open: float64, # 始値
            spread: float64 # 騰落幅
        }
        ```


#### 台湾株 月足 TaiwanStockMonthPrice（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- 台湾株（上場・店頭・興櫃）の日次取引情報を提供します。
- データ期間：2000-01-01 ~ now
- データ更新時刻 **月〜金曜 17:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockMonthPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockMonthPrice)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_monthly(
            stock_id='2330',
            start_date='2020-04-02',
            end_date='2020-04-12'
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
            "dataset": "TaiwanStockMonthPrice",
            "data_id": "2330",
            "start_date": "2020-04-02",
            "end_date": "2020-04-12",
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
                dataset="TaiwanStockMonthPrice",
                data_id= "2330",
                start_date= "2020-04-02",
                end_date= "2020-05-08"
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
        df = api.taiwan_stock_monthly(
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
        |    |  stock_id  |  ymonth  |  max  |  min  | trading_volume | trading_money | trading_turnover |    date    |  close  |   open   |  spread   |
        |---:|:-----------|:---------|-------|------:|---------------:|--------------:|-----------------:|-----------:|--------:|---------:|----------:|
        |  0 |    2330    | 2020M05  | 301.5 | 288.5 |   1744651784   |  513799591970 |      788158      | 2020-05-01 |   292   |   294.5  |   -12.5   |

    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            ymonth: str, # 月の日付
            max: float64, # 高値
            min: float64, # 安値
            trading_volume: int64, # 出来高
            trading_money: int64, # 売買代金
            trading_turnover: float32, # 取引件数
            date: str, # 日付
            close: float64, # 終値
            open: float64, # 始値
            spread: float64 # 騰落幅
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
            "dataset": "TaiwanStockMonthPrice",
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
                dataset="TaiwanStockMonthPrice",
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
        |    |  stock_id  |  ymonth  |  max  |  min  | trading_volume | trading_money | trading_turnover |    date    |  close  |   open   |  spread   |
        |---:|:-----------|:---------|-------|------:|---------------:|--------------:|-----------------:|-----------:|--------:|---------:|----------:|
        |  0 |    2330    | 2020M05  | 301.5 | 288.5 |   1744651784   |  513799591970 |      788158      | 2020-05-01 |   292   |   294.5  |   -12.5   |

    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            ymonth: str, # 月の日付
            max: float64, # 高値
            min: float64, # 安値
            trading_volume: int64, # 出来高
            trading_money: int64, # 売買代金
            trading_turnover: float32, # 取引件数
            date: str, # 日付
            close: float64, # 終値
            open: float64, # 始値
            spread: float64 # 騰落幅
        }
        ```


#### 台湾株 調整後株価 TaiwanStockPriceAdj（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：1994-10-01 ~ now
- データ更新時刻 **月〜金曜 17:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockPriceAdj の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPriceAdj)

??? note "調整係数の更新時点と基準日"
    調整後価格は遡って計算します。データの最新の取引日を基準とし、過去に向かって調整係数を順に掛けていきます。そのため、**イベント当日の調整後価格は常にその日の元の価格と等しく**、調整はその日「より前」の過去データに反映されます。

    権利落ち・配当落ち、減資、株式分割、額面変更などのイベントの調整係数は、**イベント当日の取引終了後の更新時に計算へ反映**され、翌取引日まで遅れることはありません。

    イベントの予定日が市場全体の休場（台風による休場など）にあたり順延された場合、調整は当初の予定日ではなく、**実際に取引が行われた日付**を基準とします。

??? note "調整の対象となるイベントと開始日"
    調整後株価は次のイベントに基づいて計算します。各イベントを調整に含める開始日は次のとおりです：

    - **権利落ち・配当落ち**：上場は 2003-05-05 から、店頭は 2007-12-17 から
    - **減資**：上場は 2011-01-25 から、店頭は 2013-01-16 から
    - **額面変更**：2019-09-09 から（最初の事例）

    上記の日付より前のイベントは調整に含まれていないため、それ以前の期間の調整後価格と元の価格は一定の比率になります。

    権利落ち・配当落ちの結果（`TaiwanStockDividendResult`）の `date` は公式の予定日です。休場で順延された場合、調整後株価は実際の取引再開日に自動的に合わせます（例：1701 の配当落ち予定日 2024-07-25 は休場のため、調整は 2024-07-26 に反映されます）。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_daily_adj(
            stock_id='2330',
            start_date='2020-04-02',
            end_date='2020-04-12'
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
            "dataset": "TaiwanStockPriceAdj",
            "data_id": "2330",
            "start_date": "2020-04-02",
            "end_date": "2020-04-12",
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
                dataset="TaiwanStockPriceAdj",
                data_id= "2330",
                start_date= "2020-04-02",
                end_date= "2020-04-08"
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
        df = api.taiwan_stock_daily_adj(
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
        |    | date       |   stock_id |   Trading_Volume |   Trading_money |   open |   max |   min |   close |   spread |   Trading_turnover |
        |---:|:-----------|-----------:|-----------------:|----------------:|-------:|------:|------:|--------:|---------:|-------------------:|
        |  0 | 2020-04-06 |       2330 |         59712754 |     16324198154 |  273   | 275.5 | 270   |   275.5 |      4   |              19971 |
        |  1 | 2020-04-07 |       2330 |         48887346 |     13817936851 |  283.5 | 284   | 280.5 |   283   |      7.5 |              24281 |
        |  2 | 2020-04-08 |       2330 |         38698826 |     11016972354 |  285   | 285.5 | 283   |   285   |      2   |              19126 |
        |  3 | 2020-04-09 |       2330 |         29276430 |      8346209654 |  287.5 | 288   | 282.5 |   283   |     -2   |              15271 |
        |  4 | 2020-04-10 |       2330 |         28206858 |      7894277586 |  280   | 282   | 279   |   279.5 |     -3.5 |              15833 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            Trading_Volume: int64, # 出来高
            Trading_money: int64, # 売買代金
            open: float64, # 始値
            max: float64, # 高値
            min: float64, # 安値
            close: float64, # 終値
            spread: float64, # 騰落幅
            Trading_turnover: float32 # 取引件数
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
            "dataset": "TaiwanStockPriceAdj",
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
                dataset="TaiwanStockPriceAdj",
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
        |    | date       |   stock_id |   Trading_Volume |   Trading_money |   open |   max |   min |   close |   spread |   Trading_turnover |
        |---:|:-----------|-----------:|-----------------:|----------------:|-------:|------:|------:|--------:|---------:|-------------------:|
        |  0 | 2020-04-06 |       0050 |         12207626 |       935731083 |  76.95 | 77.1  | 75.75 |   77.05 |     1.15 |               5824 |
        |  1 | 2020-04-06 |       0051 |            33000 |          953030 |  29.05 | 29.05 | 28.74 |   29.05 |     0.38 |                 21 |
        |  2 | 2020-04-06 |       0052 |           178700 |        10660088 |  59.4  | 60.05 | 58.75 |   60    |     1.25 |                 56 |
        |  3 | 2020-04-06 |       0053 |            17000 |          589750 |  34.66 | 35    | 34.48 |   34.84 |     0.18 |                 17 |
        |  4 | 2020-04-06 |       0054 |            10000 |          200040 |  19.87 | 20.03 | 19.87 |   20.03 |     0    |                  4 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            Trading_Volume: int64, # 出来高
            Trading_money: int64, # 売買代金
            open: float64, # 始値
            max: float64, # 高値
            min: float64, # 安値
            close: float64, # 終値
            spread: float64, # 騰落幅
            Trading_turnover: float32 # 取引件数
        }
        ```


----------------------------------
#### 台湾株 ヒストリカルティック（歩み値） TaiwanStockPriceTick（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日 1 銘柄分のデータのみです）

- データ期間：2018-12-07 ~ now。
- dataset、stock_id、start_date パラメータを指定すると、start_date 当日のデータを返します。
- データ更新時刻 **月〜金曜 15:30（台湾時間）**。実際の更新時刻は API のデータに準じます。
- 一部の日付のデータがありません。該当日：2018-12-22、2019-02-20、2019-02-21、2019-02-22。また、2019-05-16 は一部の ETF のデータのみです。
- 上場株式のティックは一部の時間帯に欠落があり、補完できません：2022-03-01 ~ 2022-03-10 の寄付後の数区間（最長約 2 分）、2024-07-02 09:38:25 ~ 09:38:40、2024-07-03 09:00:11 ~ 09:00:22、2024-07-18 12:12:32 ~ 12:12:45、2026-03-10 11:19:45 ~ 11:19:55。
- Async 機能を有効にすると、データ取得時間を大幅に短縮できます。colab での実測では、2236 銘柄のダウンロードが 3 分 40 秒で完了しました。
- データメンテナンス記録：[TaiwanStockPriceTick の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPriceTick)

??? note "TickType の内盤・外盤の判定を全面的に更新しました（2018-12-07 ~ 2023-03-10）"
    2023-03-13 より前のデータについて、旧版では内盤・外盤を判定できない約定をすべて 1（外盤）としていたため、外盤の比率が明らかに高くなっていました。この期間の全取引日は、2023-03-13 以降と同じ判定ルールで作成し直しました。以前にこれらの日付のデータをダウンロードされた方は、再取得をお願いします。

    **2021-06-22 より前の日付では、約 8% ~ 10% の約定の TickType が 0（判定不能）です**。これは提供元のデータ自体に、これらの約定の内盤・外盤の情報がないためで、旧版では一律に外盤に分類していました。TickType で分類して集計する場合は、0 を外盤や内盤に含めず、別に扱ってください。

??? note "`volume` の単位は市場区分によって異なります：上場 / 店頭は「張」、興櫃は「株」"
    本データの `volume` は各市場の元の取引単位のままです：**上場・店頭銘柄は「張」（1 張 = 1,000 株）、興櫃銘柄は「株」**。そのため同じ日のデータに 2 種類の単位が混在しますが、市場区分の違いによるもので、データの誤りではありません。`TaiwanStockKBar`（分足）の `volume` にも同じルールが適用されます。

    銘柄が現在どの市場区分に属するかは、`TaiwanStockInfo` の `type` フィールド（`twse` / `tpex` / `emerging`）で確認してください。**注意**：興櫃から上場 / 店頭へ移った銘柄は、`TaiwanStockInfo` に `emerging` と `twse` / `tpex` の 2 行が残り、`emerging` の行の `date` はその銘柄が興櫃を離れた日付のままです。`type == "emerging"` だけで「興櫃株式」を絞り込むと、すでに市場変更した銘柄も含まれ、興櫃の数量単位が不揃いに見えてしまいます。同じ `stock_id` の中で `date` が最新の行を現在の市場区分としてください。

    **例**：1294 漢田生技は `emerging` の行の `date` が 2024-09-25 のままで、`tpex` の行の `date` が当日です。これは現在は店頭株であることを示し、`volume` の単位は「張」です。1260 富味鄉は `emerging` の 1 行のみで `date` が当日なので、現在も興櫃株であり、`volume` の単位は「株」です。

    また、ティックデータと `TaiwanStockPrice` の日次出来高を照合する際は、上場 / 店頭銘柄の日次出来高には**大口取引が含まれる**こと（`TaiwanStockBlockTrade` を参照）にご注意ください。ティックデータには大口取引が含まれないため、両者はそのままでは一致しません。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_tick(
            stock_id='2330',
            date='2020-01-02'
        )
        ```
    === "Python-request"
        ```python
        import io
        import requests
        import pandas as pd

        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockPriceTick",
            "data_id": "2330",
            "start_date": "2020-01-02",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        token = ""

        data_loader = DataLoader()
        data_loader.login_by_token(token)

        date = '2025-12-08'
        start = datetime.datetime.now()
        df = data_loader.taiwan_stock_tick(
            date=date,
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        # 00:03:41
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
                dataset="TaiwanStockPriceTick",
                data_id= "2330",
                start_date= "2020-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = do.call('cbind',data$data) %>%
        data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id |   deal_price |   volume | Time         |   TickType |
        |---:|:-----------|-----------:|-------------:|---------:|:-------------|-----------:|
        |  0 | 2020-01-02 |       2330 |        332.5 |      520 | 09:00:00.646 |          0 |
        |  1 | 2020-01-02 |       2330 |        333   |       45 | 09:00:05.660 |          0 |
        |  2 | 2020-01-02 |       2330 |        333   |       22 | 09:00:10.672 |          1 |
        |  3 | 2020-01-02 |       2330 |        333   |       15 | 09:00:15.686 |          1 |
        |  4 | 2020-01-02 |       2330 |        333.5 |        3 | 09:00:20.700 |          1 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            deal_price: float64, # 約定価格
            volume: int64, # 出来高
            Time: str, # 時刻
            TickType: str # 約定の種類 (0: 判定不能, 1: 外盤（買い手主導、売り気配で約定）, 2: 内盤（売り手主導、買い気配で約定）)
        }
        ```


#### 特定日の全データを一括取得（[Sponsor Pro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：2018-12-07 ~ now。
- dataset、date パラメータを指定すると、date 当日のデータを返します。
- データ更新時刻 **月〜金曜 15:30（台湾時間）**。実際の更新時刻は API のデータに準じます。
- 一部の日付のデータがありません。該当日：2018-12-22、2019-02-20、2019-02-21、2019-02-22。また、2019-05-16 は一部の ETF のデータのみです。
- 上場株式のティックは一部の時間帯に欠落があり、補完できません：2022-03-01 ~ 2022-03-10 の寄付後の数区間（最長約 2 分）、2024-07-02 09:38:25 ~ 09:38:40、2024-07-03 09:00:11 ~ 09:00:22、2024-07-18 12:12:32 ~ 12:12:45、2026-03-10 11:19:45 ~ 11:19:55。

??? note "TickType の内盤・外盤の判定を全面的に更新しました（2018-12-07 ~ 2023-03-10）"
    2023-03-13 より前のデータについて、旧版では内盤・外盤を判定できない約定をすべて 1（外盤）としていたため、外盤の比率が明らかに高くなっていました。この期間の全取引日は、2023-03-13 以降と同じ判定ルールで作成し直しました。以前にこれらの日付のデータをダウンロードされた方は、再取得をお願いします。

    **2021-06-22 より前の日付では、約 8% ~ 10% の約定の TickType が 0（判定不能）です**。これは提供元のデータ自体に、これらの約定の内盤・外盤の情報がないためで、旧版では一律に外盤に分類していました。TickType で分類して集計する場合は、0 を外盤や内盤に含めず、別に扱ってください。

??? note "`volume` の単位は市場区分によって異なります：上場 / 店頭は「張」、興櫃は「株」"
    本データの `volume` は各市場の元の取引単位のままです：**上場・店頭銘柄は「張」（1 張 = 1,000 株）、興櫃銘柄は「株」**。そのため同じ日のデータに 2 種類の単位が混在しますが、市場区分の違いによるもので、データの誤りではありません。`TaiwanStockKBar`（分足）の `volume` にも同じルールが適用されます。

    銘柄が現在どの市場区分に属するかは、`TaiwanStockInfo` の `type` フィールド（`twse` / `tpex` / `emerging`）で確認してください。**注意**：興櫃から上場 / 店頭へ移った銘柄は、`TaiwanStockInfo` に `emerging` と `twse` / `tpex` の 2 行が残り、`emerging` の行の `date` はその銘柄が興櫃を離れた日付のままです。`type == "emerging"` だけで「興櫃株式」を絞り込むと、すでに市場変更した銘柄も含まれ、興櫃の数量単位が不揃いに見えてしまいます。同じ `stock_id` の中で `date` が最新の行を現在の市場区分としてください。

    **例**：1294 漢田生技は `emerging` の行の `date` が 2024-09-25 のままで、`tpex` の行の `date` が当日です。これは現在は店頭株であることを示し、`volume` の単位は「張」です。1260 富味鄉は `emerging` の 1 行のみで `date` が当日なので、現在も興櫃株であり、`volume` の単位は「株」です。

    また、ティックデータと `TaiwanStockPrice` の日次出来高を照合する際は、上場 / 店頭銘柄の日次出来高には**大口取引が含まれる**こと（`TaiwanStockBlockTrade` を参照）にご注意ください。ティックデータには大口取引が含まれないため、両者はそのままでは一致しません。

??? note "1 日分のデータの並び順"
    1 日分のデータは `stock_id`、`Time` の順に並んでいます。同じ時刻に複数の約定がある場合は、実際の約定順に並びます。ファイルの並び順のまま、各銘柄の最初の約定（寄付）や、ある時点より前の最後の約定を取り出せます。

??? note "同じ時刻・同じ価格・同じ数量の複数行は重複データではありません"
    逐次約定方式では、同じ銘柄に時刻、約定価格、出来高がまったく同じ複数の行が現れることがあります。その多くは、1 件の大口注文が複数回に分けて約定した実際の約定であり、重複データではありません。重複除去は行わないでください。`TaiwanStockPrice` の日次の約定件数（`Trading_turnover`）と出来高で照合できます。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_tick(
            date='2019-01-02',
            use_object=True,
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd

        url = "https://api.finmindtrade.com/api/v4/storage_objects"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockPriceTick",
            "date": '2019-01-02',
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = pd.read_parquet(io.BytesIO(resp.content))
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        library(arrow)

        url = 'https://api.finmindtrade.com/api/v4/storage_objects'
        token = "" # ログインのページを参照してキーを取得
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockPriceTick",
                date= "2019-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        con = content(response, "raw")
        data <- read_parquet(con)
        close(con)
        head(data)
        ```

!!! output
    === "DataFrame"
        |    | date       |   stock_id |   deal_price |   volume | Time         |   TickType |
        |---:|:-----------|-----------:|-------------:|---------:|:-------------|-----------:|
        |  0 | 2019-01-02 |       0050 |        75.85 |      167 | 09:00:03.794 |          0 |
        |  1 | 2019-01-02 |       0050 |        75.90 |       11 | 09:00:08.813 |          1 |
        |  2 | 2019-01-02 |       0050 |        75.85 |        2 | 09:00:18.852 |          2 |
        |  3 | 2019-01-02 |       0050 |        75.85 |       31 | 09:00:23.871 |          2 |
        |  4 | 2019-01-02 |       0050 |        75.85 |       19 | 09:00:28.890 |          2 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            deal_price: float64, # 約定価格
            volume: int64, # 出来高
            Time: str, # 時刻
            TickType: str # 約定の種類 (0: 判定不能, 1: 外盤（買い手主導、売り気配で約定）, 2: 内盤（売り手主導、買い気配で約定）)
        }
        ```


----------------------------------
#### 個別銘柄の PER・PBR TaiwanStockPER

- データ期間：2005-10-01 ~ now
- データ更新時刻 **月〜金曜 18:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockPER の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPER)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_per_pbr(
            stock_id='2330',
            start_date='2020-01-02',
            end_date='2020-04-12',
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
            "dataset": "TaiwanStockPER",
            "data_id": "2330",
            "start_date": "2020-04-01",
            "end_date": "2020-04-12",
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
                dataset="TaiwanStockPER",
                data_id= "2330",
                start_date= "2020-01-02",
                end_date= "2020-04-12"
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
        df = api.taiwan_stock_per_pbr(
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
        |    | date       |   stock_id |   dividend_yield |   PER |   PBR |
        |---:|:-----------|-----------:|-----------------:|------:|------:|
        |  0 | 2020-01-02 |       2330 |             2.36 | 26.69 |  5.54 |
        |  1 | 2020-01-03 |       2330 |             2.36 | 26.73 |  5.55 |
        |  2 | 2020-01-06 |       2330 |             2.41 | 26.14 |  5.42 |
        |  3 | 2020-01-07 |       2330 |             2.43 | 25.94 |  5.38 |
        |  4 | 2020-01-08 |       2330 |             2.43 | 25.94 |  5.38 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            dividend_yield: float64, # 配当利回り
            PER: float64, # 株価収益率（PER）
            PBR: float64 # 株価純資産倍率（PBR）
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_per_pbr(
            start_date='2020-04-06',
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
            "dataset": "TaiwanStockPER",
            "start_date": "2020-04-06",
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
                dataset="TaiwanStockPER",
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
        |    | date       |   stock_id |   dividend_yield |   PER |   PBR |
        |---:|:-----------|-----------:|-----------------:|------:|------:|
        |  0 | 2020-04-06 |       1101 |             7.68 |  9.12 |  1.14 |
        |  1 | 2020-04-06 |       1102 |             7.68 |  7.52 |  0.90 |
        |  2 | 2020-04-06 |       1103 |             6.60 |  7.54 |  0.43 |
        |  3 | 2020-04-06 |       1104 |             6.33 |  9.08 |  0.57 |
        |  4 | 2020-04-06 |       1108 |             2.18 | 62.64 |  0.65 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            dividend_yield: float64, # 配当利回り
            PER: float64, # 株価収益率（PER）
            PBR: float64 # 株価純資産倍率（PBR）
        }
        ```

----------------------------------
#### 5秒ごとの注文・約定統計 TaiwanStockStatisticsOfOrderBookAndTrade
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：2005-01-01 ~ now
- データメンテナンス記録：[TaiwanStockStatisticsOfOrderBookAndTrade の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockStatisticsOfOrderBookAndTrade)

??? note "累計約定の集計範囲"
    累計約定（`TotalDealOrder`、`TotalDealVolume`、`TotalDealMoney`）は集中市場の通常取引のみを集計し、**端株、大口取引、時間外固定価格取引、競売、入札買付（標購）を含みません**。そのため、引け時点の累計は日次の市場出来高をやや下回り、大口取引が多い日には差が大きくなります。数量の単位は張（1張＝1,000株）、金額の単位は百万台湾ドルです。

    データの間隔：2011-01-14 以前は 1 分ごと、2011-01-17 から 15 秒ごと、2014-02-24 から 10 秒ごと、2014-12-29 から 5 秒ごとです。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_book_and_trade(
            date='2021-01-07'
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
            "dataset": "TaiwanStockStatisticsOfOrderBookAndTrade",
            "start_date": "2021-01-07",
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
                dataset="TaiwanStockStatisticsOfOrderBookAndTrade",
                start_date= "2021-01-07"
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
        |    | Time     |   TotalBuyOrder |   TotalBuyVolume |   TotalSellOrder |   TotalSellVolume |   TotalDealOrder |   TotalDealVolume |   TotalDealMoney | date       |
        |---:|:---------|----------------:|-----------------:|-----------------:|------------------:|-----------------:|------------------:|-----------------:|:-----------|
        |  0 | 09:00:00 |          298618 |          3229222 |           365465 |           1730137 |                0 |                 0 |                0 | 2021-01-07 |
        |  1 | 09:00:05 |          301246 |          3254929 |           367886 |           1751034 |            17535 |             97251 |             4515 | 2021-01-07 |
        |  2 | 09:00:10 |          304171 |          3283698 |           370338 |           1770414 |            31370 |            150557 |             7041 | 2021-01-07 |
        |  3 | 09:00:15 |          307686 |          3325195 |           372828 |           1782960 |            40083 |            177080 |             8088 | 2021-01-07 |
        |  4 | 09:00:20 |          310927 |          3345735 |           375220 |           1792055 |            47250 |            198536 |             9137 | 2021-01-07 |
    === "Schema"
        ```
        {
            Time: str, # 時刻
            TotalBuyOrder: str, # 買い注文の累計件数
            TotalBuyVolume: int64, # 買い注文の累計数量
            TotalSellOrder: int64, # 売り注文の累計件数
            TotalSellVolume: int64, # 売り注文の累計数量
            TotalDealOrder: int64, # 約定の累計件数
            TotalDealVolume: int64, # 約定の累計数量
            TotalDealMoney: int64, # 約定の累計金額
            date: str # 日付
        }
        ```

----------------------------------
#### 加権指数 TaiwanVariousIndicators5Seconds
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：2005-01-01 ~ now
- データメンテナンス記録：[TaiwanVariousIndicators5Seconds の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanVariousIndicators5Seconds)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.tse(
            date='2020-07-01'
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
            "dataset": "TaiwanVariousIndicators5Seconds",
            "start_date": "2020-07-01",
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
                dataset="TaiwanVariousIndicators5Seconds",
                start_date="2020-07-01"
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

        date = '2025-12-08'
        start = datetime.datetime.now()
        df = api.taiwan_stock_various_indicators_5_seconds(
            data_id_list=['發行量加權股價指數', '未含金融保險股指數'],
            date=date,
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date                |   TAIEX |
        |---:|:--------------------|--------:|
        |  0 | 2020-07-01 09:00:00 | 11621.2 |
        |  1 | 2020-07-01 09:00:05 | 11622.6 |
        |  2 | 2020-07-01 09:00:10 | 11632.4 |
        |  3 | 2020-07-01 09:00:15 | 11643.5 |
        |  4 | 2020-07-01 09:00:20 | 11644.2 |
    === "Schema"
        ```
        {
            date: str, # 日付
            TAIEX: float64 # 加権指数
        }
        ```

----------------------------------
#### デイトレード対象銘柄と売買高・売買代金 TaiwanStockDayTrading

- データ期間：2014-01-01 ~ now
- データ更新時刻：当日のデイトレード対象銘柄の一覧と売り先行の表示（BuyAfterSale）は、当日の取引開始前に取得できます。当日の売買高・売買代金（Volume、BuyAmount、SellAmount）は取引終了後の 21:30（台湾時間）に更新します。実際の更新時刻は API のデータに準じます
- 売り先行の表示 BuyAfterSale：＊ = 売り先行を停止（当日は買い先行のみ可能で、現物のデイトレードは引き続き可能）、Y / 空白 = 買い先行・売り先行のどちらも可能
- 説明：BuyAfterSale は、取引所が「個別銘柄」単位で定める売り先行の可否（その銘柄が売り先行の停止リストに含まれるかどうか）です。実際に売り先行ができるかどうかは、お客様の口座の資格（売り先行に関する書面の締結、取引限度額）や、証券会社のその時点の貸株の在庫にも左右されます。そのため、証券会社のソフトウェアで「買い先行のみ可能」と表示され、本フィールドではどちらも可能と表示されることがありますが、これは正常です。各証券会社の口座資格と貸株の状況に従ってください
- データメンテナンス記録：[TaiwanStockDayTrading の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDayTrading)


!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_day_trading(
            stock_id='2330',
            start_date='2020-04-02',
            end_date='2020-04-12'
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
            "dataset": "TaiwanStockDayTrading",
            "data_id": "2330",
            "start_date": "2020-04-02",
            "end_date": "2020-04-12",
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
                dataset="TaiwanStockDayTrading",
                data_id= "2330",
                start_date= "2020-04-02",
                end_date= "2020-04-08"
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
        df = api.taiwan_stock_day_trading(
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
        |    |   stock_id | date       | BuyAfterSale   |   Volume |   BuyAmount |   SellAmount |
        |---:|-----------:|:-----------|:---------------|---------:|------------:|-------------:|
        |  0 |       2330 | 2020-04-06 | Y              |  8122000 |  2215280000 |   2218094500 |
        |  1 |       2330 | 2020-04-07 | Y              |  5128000 |  1450483500 |   1447872000 |
        |  2 |       2330 | 2020-04-08 | Y              |  2467000 |   702411500 |    702367000 |
        |  3 |       2330 | 2020-04-09 | Y              |  2583000 |   736745500 |    734035500 |
        |  4 |       2330 | 2020-04-10 | Y              |  1590000 |   445516000 |    444576000 |
    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            date: str, # 日付
            BuyAfterSale: str, # デイトレードの可否
            Volume: int64, # 出来高
            BuyAmount: int64, # 買付金額
            SellAmount: int64 # 売付金額
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_day_trading(
            start_date='2020-04-06',
        )
        ```
    === "Python-request"
        ```python
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockDayTrading",
            "start_date": "2020-04-06",
        }
        res = requests.get(url, headers=headers, params=parameter)
        temp = res.json()
        data = pd.DataFrame(temp["data"])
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
                dataset="TaiwanStockDayTrading",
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
        |    |   stock_id | date       | BuyAfterSale   |   Volume |   BuyAmount |   SellAmount |
        |---:|-----------:|:-----------|:---------------|---------:|------------:|-------------:|
        |  0 |       0050 | 2020-04-06 |                |  1296000 |    99116100 |     99343200 |
        |  1 |       0051 | 2020-04-06 |                |     2000 |       57680 |        57560 |
        |  2 |       0052 | 2020-04-06 |                |     9000 |      536200 |       537700 |
        |  3 |       0053 | 2020-04-06 |                |        0 |           0 |            0 |
        |  4 |       0054 | 2020-04-06 |                |        0 |           0 |            0 |
    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            date: str, # 日付
            BuyAfterSale: str, # デイトレードの可否
            Volume: int64, # 出来高
            BuyAmount: int64, # 買付金額
            SellAmount: int64 # 売付金額
        }
        ```

----------------------------------
#### 加権・TPEx 配当込み指数（トータルリターン指数） TaiwanStockTotalReturnIndex

- データ期間：2003-01-01 ~ now
- データ更新時刻 **月〜金曜 16:50（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStockTotalReturnIndex の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockTotalReturnIndex)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_total_return_index(
            index_id="TAIEX",
            start_date='2020-04-02',
            end_date='2020-04-12'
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
            "dataset": "TaiwanStockTotalReturnIndex",
            "data_id": "TAIEX", # 時価総額加重の配当込み指数（發行量加權股價報酬指數）
            # "data_id": "TPEx", # TPEx 指数と配当込み指数
            "start_date": "2020-04-02",
            "end_date": "2020-04-12",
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
                dataset="TaiwanStockTotalReturnIndex",
                data_id= "TAIEX", # 時価総額加重の配当込み指数（發行量加權股價報酬指數）
                # data_id= "TPEx", # TPEx 指数と配当込み指数
                start_date= "2020-04-02",
                end_date= "2020-04-08"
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
        |    |   price | stock_id   | date       |
        |---:|--------:|:-----------|:-----------|
        |  0 | 18356.5 | TAIEX      | 2020-04-06 |
        |  1 | 18688.6 | TAIEX      | 2020-04-07 |
        |  2 | 18952.7 | TAIEX      | 2020-04-08 |
        |  3 | 18922.6 | TAIEX      | 2020-04-09 |
        |  4 | 18994   | TAIEX      | 2020-04-10 |
    === "Schema"
        ```
        {
            price: float64, # 配当込み指数
            stock_id: str, # 指数コード
            date: str # 日付
        }
        ```

----------------------------------
#### 台湾株 個別銘柄の10年移動平均線 TaiwanStock10Year（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2011-01-24 ~ now
- 2500 取引日分から計算した平均価格です
- データ更新時刻 **月〜金曜 20:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanStock10Year の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStock10Year)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_10year(
            stock_id='2330',
            start_date='2020-04-02',
            end_date='2020-04-12'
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
            "dataset": "TaiwanStock10Year",
            "data_id": "2330",
            "start_date": "2020-04-02",
            "end_date": "2020-04-12",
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
                dataset="TaiwanStock10Year",
                data_id= "2330",
                start_date= "2020-04-02",
                end_date= "2020-04-12"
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
        df = api.taiwan_stock_10year(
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
        |    | date       |   stock_id |    close |
        |---:|:-----------|-----------:|-----------------:|
        |  0 | 2020-04-06 |       2330 | 150.16 |
        |  1 | 2020-04-07 |       2330 | 150.25 |
        |  2 | 2020-04-08 |       2330 | 150.34 |
        |  3 | 2020-04-09 |       2330 | 150.43 |
        |  4 | 2020-04-10 |       2330 | 150.52 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            close: float64 # 株価
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_10year(
            start_date='2020-04-06',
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
            "dataset": "TaiwanStock10Year",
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
                dataset="TaiwanStock10Year",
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
        |    | date       |   stock_id |   close |
        |---:|:-----------|-----------:|--------:|
        |  0 | 2020-04-06 |       0050 |   66.5  |
        |  1 | 2020-04-06 |       0053 |   28.68 |
        |  2 | 2020-04-06 |       0055 |   14.31 |
        |  3 | 2020-04-06 |       0056 |   24.59 |
        |  4 | 2020-04-06 |       0061 |   16.28 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            close: float64 # 株価
        }
        ```


----------------------------------
#### 台湾株 分足 TaiwanStockKBar（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：個別銘柄は 2018-12-07 ~ now。**加権指数（`data_id="TAIEX"`）は 2005-01-03 ~ now**
- データ更新時刻 **月〜金曜 15:50（台湾時間）**。実際の更新時刻は API のデータに準じます
- 一部の日付のデータがありません。該当日：2019-02-20、2019-02-21、2019-02-22（この 3 日間は加権指数 TAIEX の分足のみで、個別銘柄のデータはありません）。また、2019-05-16 の個別銘柄は一部の ETF のデータのみです。
- 上場株式のティックは一部の時間帯に欠落があり、補完できません：2022-03-01 ~ 2022-03-10 の寄付後の数区間（最長約 2 分）、2024-07-02 09:38:25 ~ 09:38:40、2024-07-03 09:00:11 ~ 09:00:22、2024-07-18 12:12:32 ~ 12:12:45、2026-03-10 11:19:45 ~ 11:19:55。
- Async 機能を有効にすると、データ取得時間を大幅に短縮できます。colab での実測では、2175 銘柄のダウンロードが 2 分 31 秒で完了しました。
- `period` パラメータを付けると 5 / 10 / 15 / 30 / 60 分足を取得できます。詳しくは[複数期間の分足](#taiwanstockkbar-period)をご覧ください。
- データメンテナンス記録：[TaiwanStockKBar の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockKBar)

??? note "本データでは加権指数（TAIEX）の分足も提供しています"
    個別銘柄のほかに、`data_id` に `TAIEX` を指定すると**台湾加権株価指数の分足**を取得できます：

    ```python
    df = api.taiwan_stock_kbar(stock_id="TAIEX", date="2026-08-19")
    ```

    - データ期間は **2005-01-03 ~ now** で、個別銘柄の分足（2018-12-07 から）より長くなっています
    - 1 取引日あたり **271 件**で、`09:00:00` ~ `13:30:00` を 1 分ごとに収録しています
    - 指数自体には出来高がないため、`volume` は**常に 0** です。`open` / `high` / `low` / `close` はその 1 分間の指数値です
    - 振替取引日の土曜日のデータもあります

??? note "`volume` の単位は市場区分によって異なります：上場 / 店頭は「張」、興櫃は「株」"
    本データの `volume` は各市場の元の取引単位のままです：**上場・店頭銘柄は「張」（1 張 = 1,000 株）、興櫃銘柄は「株」**で、`TaiwanStockPriceTick`（ティック）と同じルールです。市場区分の判断方法と注意事項（市場変更した銘柄は `TaiwanStockInfo` に 2 行残ります）は、`TaiwanStockPriceTick` の同名の説明をご覧ください。

??? note "上場 / 店頭銘柄の 13:33 の分足：引けの延長による引け約定"
    上場・店頭銘柄で、当日の引けの板寄せ時に価格安定措置が発動した場合、引けの約定は延期され、約定時刻は **13:33** になります。そのためその日は 13:33 の分足が 1 本多くなります。この分足は**当日の正式な引けの約定結果**であり、有効な約定ですので、削除しないでください。その `close` は当日の公式の終値（`TaiwanStockPrice` の `close`）と等しく、これを使って引けが延長された日かどうかを日ごとに判定できます。

    興櫃銘柄は継続的な相対交渉取引で 15:00 まで取引されるため、13:33 は取引時間中の通常の 1 分であり、引けの延長とは関係ありません。銘柄は興櫃から上場 / 店頭へ移ることがあるため、「当日」の市場区分で判断してください。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_kbar(
            stock_id='2330',
            date="2023-09-22"
        )
        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        token = ""

        data_loader = DataLoader()
        data_loader.login_by_token(token)

        date = '2024-12-20'
        taiwan_stock_price_df = data_loader.taiwan_stock_daily(start_date=date)
        # 当日の出来高が 0 より大きい銘柄のみを取得
        taiwan_stock_price_df = taiwan_stock_price_df[
            ["stock_id", "Trading_Volume"]
        ]
        taiwan_stock_price_df = taiwan_stock_price_df[
            taiwan_stock_price_df["Trading_Volume"] > 0
        ]
        # 当日の上場・店頭銘柄のうち、industry_category が 大盤, index, 所有證券 以外の銘柄 ID を取得
        # これらの銘柄には支店別（分点）データがないため
        stock_info_df = data_loader.taiwan_stock_info()
        stock_info = stock_info_df[stock_info_df["type"].isin(["twse", "tpex"])]
        cate_mask = stock_info["industry_category"].isin(
            ["大盤", "Index", "所有證券"]
        )
        id_mask = stock_info["stock_id"].isin(["TAIEX", "TPEx"])
        stock_info = stock_info[~(cate_mask | id_mask)]
        stock_info = stock_info.merge(
            taiwan_stock_price_df, how="inner", on=["stock_id"]
        )
        stock_info = stock_info[~stock_info["stock_id"].isin(taiwan_stock_price_df)]
        stock_id_list = list(set(stock_info["stock_id"].values))
        logger.info(f"len: {len(stock_id_list)}")  # 2175
        start = datetime.datetime.now()
        df = data_loader.taiwan_stock_kbar(
            stock_id_list=stock_id_list,
            date=date,
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        # 0:02:31.357733
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockKBar",
            "data_id": "2330",
            "start_date": "2023-09-22",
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
                dataset="TaiwanStockKBar",
                data_id= "2330",
                start_date= "2023-09-22"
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
        |    | date       | minute   |   stock_id |   open |   high |   low |   close |   volume |
        |---:|:-----------|:---------|-----------:|-------:|-------:|------:|--------:|---------:|
        |  0 | 2023-09-22 | 09:00:00 |       2330 |    523 |    524 |   522 |     524 |     3893 |
        |  1 | 2023-09-22 | 09:01:00 |       2330 |    524 |    524 |   523 |     524 |      159 |
        |  2 | 2023-09-22 | 09:02:00 |       2330 |    523 |    524 |   522 |     523 |      548 |
        |  3 | 2023-09-22 | 09:03:00 |       2330 |    522 |    523 |   522 |     522 |      208 |
        |  4 | 2023-09-22 | 09:04:00 |       2330 |    522 |    523 |   522 |     522 |      179 |
    === "Schema"
        ```
        {
            date: str, # 日付
            minute: str, # 分
            stock_id: str, # 銘柄コード
            open: float64, # 始値
            high: float64, # 高値
            low: float64, # 安値
            close: float64, # 終値
            volume: float32 # 出来高
        }
        ```

#### 複数期間の分足：5 / 10 / 15 / 30 / 60 分足（period パラメータ）（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定） { #taiwanstockkbar-period }
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- `TaiwanStockKBar` の検索時に `period` パラメータを付けると、1 分足から合成した複数期間の足を直接取得できます。
- `period` に指定できる値：`1min`（デフォルト）、`5min`、`10min`、`15min`、`30min`、`60min`。`period` を指定しない場合や `1min` を指定した場合の結果は、従来の 1 分足とまったく同じです。
- 会員ランク、データ期間、使用回数の数え方は 1 分足と同じです（1 request につき 1 回）。フィールドも 1 分足と同じです。
- `period` が上記以外の場合は 400 を返し、使用回数には数えません：`parameter period must be one of 1min, 5min, 10min, 15min, 30min, 60min.`

??? note "複数期間の足の合成ルール"
    - `minute` はその足の**開始時刻**です。`open` は期間内の最初の値、`high` は最高値、`low` は最安値、`close` は最後の値、`volume` は期間内の合計です。
    - 日や銘柄をまたいで合成することはありません。期間内に約定がない場合、その足は生成しません（足の補完は行いません）。
    - 09:00 を起点に区切ります。**13:30 の引けの 1 分は最後の足に含めます**。たとえば 60 分足は 09:00、10:00、11:00、12:00、13:00 の 5 本です。
    - 14:30 の時間外固定価格取引は**独立した 1 本**になります（`minute` は 14:30:00）。
    - 興櫃株式は 15:00 まで取引されます。当日の 13:31 ~ 14:59 に約定がある場合（14:30 を除く）、区切りは 15:00 まで続き、最後の足も同じ区切りで作成します。

??? note "FinMind パッケージを使う場合（2.1.5 以上が必要）"
    `taiwan_stock_kbar` に `period` パラメータが追加されました（デフォルトは `"1min"` で、動作は従来と同じです）：

    - `5min` / `10min` / `15min` / `30min` / `60min`：合成済みの足を API から直接取得します。
    - その他の分数（例：`45` や `"2h"`）：パッケージが 1 分足を取得し、同じルールでローカルで合成します。
    - `use_object=True` で市場全体の 1 日分の分足をダウンロードする場合も `period` を指定でき、ローカルで合成します。
    - ダウンロード済みの 1 分足も、`resample_kbar` で期間を変換できます：

    ```python
    from FinMind.utility.kbar import resample_kbar

    df_1min = api.taiwan_stock_kbar(stock_id="2330", date="2026-12-11")
    df_30min = resample_kbar(df_1min, "30min")
    ```

    `period` が不正な場合（例：`0`、`"5s"`、`"1d"`）は、request を送る前に `ValueError` が発生します。パッケージは `pip install -U FinMind` で更新してください。旧バージョンは `period` に対応していません。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_kbar(
            stock_id="2330",
            date="2026-12-11",
            period="60min",
        )
        print(df)
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockKBar",
            "data_id": "2330",
            "start_date": "2026-12-11",
            "period": "60min",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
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
                dataset="TaiwanStockKBar",
                data_id= "2330",
                start_date= "2026-12-11",
                period= "60min"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = data$data %>%
        do.call('rbind',.) %>%
        data.table
        df
        ```

!!! output
    === "DataFrame"
        |    | date       | minute   |   stock_id |   open |   high |   low |   close |   volume |
        |---:|:-----------|:---------|-----------:|-------:|-------:|------:|--------:|---------:|
        |  0 | 2026-12-11 | 09:00:00 |       2330 |   2010 |   2030 |  2000 |    2005 |    13974 |
        |  1 | 2026-12-11 | 10:00:00 |       2330 |   2005 |   2015 |  2000 |    2015 |     4546 |
        |  2 | 2026-12-11 | 11:00:00 |       2330 |   2015 |   2020 |  2005 |    2010 |     2982 |
        |  3 | 2026-12-11 | 12:00:00 |       2330 |   2015 |   2035 |  2005 |    2015 |     4982 |
        |  4 | 2026-12-11 | 13:00:00 |       2330 |   2020 |   2025 |  2010 |    2010 |     6174 |
        |  5 | 2026-12-11 | 14:30:00 |       2330 |   2010 |   2010 |  2010 |    2010 |       55 |
    === "Schema"
        ```
        {
            date: str, # 日付
            minute: str, # 足の開始時刻
            stock_id: str, # 銘柄コード
            open: float64, # 始値
            high: float64, # 高値
            low: float64, # 安値
            close: float64, # 終値
            volume: float32 # 出来高
        }
        ```

#### 特定日の全データを一括取得（[Sponsor Pro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：2018-12-07 ~ now。取引日ごとに提供します。
- dataset、date パラメータを指定すると、その日の市場全体のデータを返します。
- signed URL で 1 日分の parquet をダウンロードするため、銘柄ごとの検索は不要です。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_kbar(
            date='2026-01-02',
            use_object=True,
        )
        ```
    === "Python-request"
        ```python
        import io
        import requests
        import pandas as pd

        url = "https://api.finmindtrade.com/api/v4/storage_objects"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockKBar",
            "date": '2026-01-02',
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = pd.read_parquet(io.BytesIO(resp.content))
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        library(arrow)

        url = 'https://api.finmindtrade.com/api/v4/storage_objects'
        token = "" # ログインのページを参照してキーを取得
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockKBar",
                date= "2026-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        con = content(response, "raw")
        data <- read_parquet(con)
        close(con)
        head(data)
        ```

!!! output
    === "DataFrame"
        |    | date       | minute   |   stock_id |   open |   high |   low |   close |   volume |
        |---:|:-----------|:---------|-----------:|-------:|-------:|------:|--------:|---------:|
        |  0 | 2026-01-02 | 09:00:00 |       2330 |    990 |    995 |   988 |     992 |     4100 |
        |  1 | 2026-01-02 | 09:01:00 |       2330 |    992 |    993 |   990 |     991 |      210 |
        |  2 | 2026-01-02 | 09:02:00 |       2330 |    991 |    992 |   990 |     990 |      310 |
        |  3 | 2026-01-02 | 09:03:00 |       2330 |    990 |    991 |   989 |     990 |      190 |
        |  4 | 2026-01-02 | 09:04:00 |       2330 |    990 |    991 |   989 |     991 |      170 |
    === "Schema"
        ```
        {
            date: str, # 日付
            minute: str, # 分
            stock_id: str, # 銘柄コード
            open: float64, # 始値
            high: float64, # 高値
            low: float64, # 安値
            close: float64, # 終値
            volume: float32 # 出来高
        }
        ```
---------------------------------------

#### 5秒ごとの指数統計 TaiwanStockEvery5SecondsIndex（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：2005-01-03 ~ now
- データメンテナンス記録：[TaiwanStockEvery5SecondsIndex の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockEvery5SecondsIndex)

??? note "13:30:00 の引け値、指数名の変遷と既知の欠落"
    - **13:30:00 は公式の引け値です**：上場・店頭の各指数の 13:30:00 は、いずれも当日の引け値です。店頭の指数は 13:25 に引けの板寄せに入ると表示値が変わらなくなるため、13:25 ~ 13:29:55 は同じ値が続き、13:30:00 が引け値になります。
    - **店頭の化学業種の名称**：全期間で `Chemical` です（2007-07-02 ~ 2025-09-12 の元の名称は `ChemicalEngineering` で、`Chemical` に統合済み）。
    - **既知の欠落**：2017-05-08 の店頭の各指数は、元のデータが 09:00:05 から始まっており、09:00:00 のデータがありません。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_every5seconds_index(
            date='2025-05-09'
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
            "dataset": "TaiwanStockEvery5SecondsIndex",
            "start_date": "2025-05-09",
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
                dataset="TaiwanStockEvery5SecondsIndex",
                start_date="2025-05-09"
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

        date = '2025-12-08'
        start = datetime.datetime.now()
        df = api.taiwan_stock_every5seconds_index(
            data_id_list=['發行量加權股價指數', '未含金融保險股指數'],
            date=date,
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       | time     | stock_id   |   price | kind   |
        |---:|:-----------|:---------|:-----------|--------:|:-------|
        |  0 | 2025-05-09 | 09:00:00 | Automobile |  358.19 | twse   |
        |  1 | 2025-05-09 | 09:00:05 | Automobile |  358.45 | twse   |
        |  2 | 2025-05-09 | 09:00:10 | Automobile |  358.19 | twse   |
        |  3 | 2025-05-09 | 09:00:15 | Automobile |  357.63 | twse   |
        |  4 | 2025-05-09 | 09:00:20 | Automobile |  357.65 | twse   |
    === "Schema"
        ```
        {
            date: str, # 日付
            time: str, # 時刻
            stock_id: str, # 業種コード
            price: float, # 価格
            kind: str # 市場区分
        }
        ```

----------------------------------
#### 台湾株 売買停止のお知らせ TaiwanStockSuspended（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2011-09-29 ~ now
- 重要情報の公表、株主総会、処置（売買規制措置）などの理由による個別銘柄の売買停止のお知らせを記録しています。売買停止の日時と再開予定の日時を含みます
- データメンテナンス記録：[TaiwanStockSuspended の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockSuspended)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_suspended(
            start_date='2017-04-01',
            end_date='2025-01-01',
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
            "dataset": "TaiwanStockSuspended",
            "start_date": "2017-04-01",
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
                dataset="TaiwanStockSuspended",
                start_date= "2017-04-01",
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
        |    | date       | stock_id | suspension_time | resumption_date | resumption_time |
        |---:|:-----------|:---------|:----------------|:----------------|:----------------|
        |  0 | 2017-04-19 | 1101     | 8:00            | 2017-04-21      | 8:00            |
    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            date: str, # 売買停止日
            suspension_time: str, # 売買停止時刻
            resumption_date: str, # 売買再開日
            resumption_time: str # 売買再開時刻
        }
        ```

----------------------------------
#### 売り先行デイトレード停止の予告 TaiwanStockDayTradingSuspension（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2014-06-01 ~ now
- 個別銘柄の「売り先行」デイトレードの停止予告を記録しています。主な理由は権利落ち、配当落ちなどで、停止期間の開始日と終了日を含みます
- データメンテナンス記録：[TaiwanStockDayTradingSuspension の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDayTradingSuspension)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_day_trading_suspension(
            start_date='2024-12-01',
            end_date='2025-01-01',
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
            "dataset": "TaiwanStockDayTradingSuspension",
            "start_date": "2024-12-01",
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
                dataset="TaiwanStockDayTradingSuspension",
                start_date= "2024-12-01",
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
        |    | stock_id | date       | end_date   | reason |
        |---:|:---------|:-----------|:-----------|:-------|
        |  0 | 00940    | 2024-12-27 | 2025-01-03 | 除息   |
    === "Schema"
        ```
        {
            stock_id: str, # 銘柄コード
            date: str, # 売り先行停止の開始日
            end_date: str, # 売り先行停止の終了日
            reason: str # 理由
        }
        ```

----------------------------------
#### 日次の値幅制限価格（ストップ高・ストップ安） TaiwanStockPriceLimit（Backer／Sponsor 会員限定）

- データ期間：2000-01-01 ~ now
- データ更新時刻 **月〜金曜 18:00（台湾時間）**
- データメンテナンス記録：[TaiwanStockPriceLimit の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPriceLimit)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_price_limit(
            stock_id='2330',
            start_date='2023-01-01',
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
            "dataset": "TaiwanStockPriceLimit",
            "data_id": "2330",
            "start_date": "2023-01-01",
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
                dataset="TaiwanStockPriceLimit",
                data_id="2330",
                start_date= "2023-01-01"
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
        df = api.taiwan_stock_price_limit(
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
        |    | date       | stock_id | reference_price | limit_up | limit_down |
        |---:|:-----------|:---------|----------------:|---------:|-----------:|
        |  0 | 2023-01-03 | 2330     |          450.00 |   495.00 |     405.00 |
        |  1 | 2023-01-04 | 2330     |          452.00 |   497.00 |     407.00 |
        |  2 | 2023-01-05 | 2330     |          452.50 |   497.50 |     407.50 |
        |  3 | 2023-01-06 | 2330     |          454.50 |   500.00 |     409.00 |
        |  4 | 2023-01-09 | 2330     |          458.00 |   503.50 |     412.50 |
    === "Schema"
        ```
        {
            date: str, # 日付
            stock_id: str, # 銘柄コード
            reference_price: float64, # 基準価格
            limit_up: float64, # ストップ高価格（0 は値幅制限なし）
            limit_down: float64 # ストップ安価格（0 は値幅制限なし）
        }
        ```

??? note
    `limit_up` と `limit_down` が **0** の場合、その銘柄には値幅制限がないことを示します。次の銘柄が該当します：

    - 興櫃株式
    - 新規上場・新規店頭登録銘柄の最初の 5 取引日
    - 海外資産に連動する ETF（例：00646、00647L、00648R）

    その他の株式と ETF の値幅制限価格は取引所の公表値です。国内資産で構成されるレバレッジ型・インバース型 ETF（例：00631L、00632R）にも値幅制限があります。

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_price_limit(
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
            "dataset": "TaiwanStockPriceLimit",
            "start_date": "2023-01-03",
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
                dataset="TaiwanStockPriceLimit",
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
