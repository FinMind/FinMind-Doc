
台湾のデリバティブデータとして、次の 22 種類のデータセットを提供しています。

- [先物・オプション 日次取引情報の対象一覧 TaiwanFutOptDailyInfo](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfutoptdailyinfo)
- [先物 日次取引情報 TaiwanFuturesDaily](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesdaily)
- [先物 分足 TaiwanFuturesKBar](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfutureskbarsponsor)
- [オプション 日次取引情報 TaiwanOptionDaily](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptiondaily)
- [先物 ティック（約定明細） TaiwanFuturesTick](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturestickbackersponsor)
- [先物スプレッド ティック（約定明細） TaiwanFuturesSpreadTick](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesspreadticksponsor)
- [オプション ティック（約定明細） TaiwanOptionTick](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptiontickbackersponsor)
- [先物 三大機関投資家の売買 TaiwanFuturesInstitutionalInvestors](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesinstitutionalinvestors)
- [オプション 三大機関投資家の売買 TaiwanOptionInstitutionalInvestors](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptioninstitutionalinvestors)
- [先物 夜間取引の三大機関投資家売買 TaiwanFuturesInstitutionalInvestorsAfterHours](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesinstitutionalinvestorsafterhoursbackersponsor)
- [オプション 夜間取引の三大機関投資家売買 TaiwanOptionInstitutionalInvestorsAfterHours](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptioninstitutionalinvestorsafterhoursbackersponsor)
- [先物 業者別の日次取引 TaiwanFuturesDealerTradingVolumeDaily](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesdealertradingvolumedaily)
- [オプション 業者別の日次取引 TaiwanOptionDealerTradingVolumeDaily](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptiondealertradingvolumedaily)
- [先物 大口投資家の建玉 TaiwanFuturesOpenInterestLargeTraders](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesopeninterestlargetradersbackersponsor)
- [オプション 大口投資家の建玉 TaiwanOptionOpenInterestLargeTraders](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptionopeninterestlargetradersbackersponsor)
- [先物スプレッド 相場表 TaiwanFuturesSpreadTrading](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesspreadtradingbackersponsor)
- [先物 最終決済価格 TaiwanFuturesFinalSettlementPrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesfinalsettlementpricebackersponsor)
- [オプション 最終決済価格 TaiwanOptionFinalSettlementPrice](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptionfinalsettlementpricebackersponsor)
- [台湾加権指数オプション ボラティリティ指数 TaiwanOptionVix](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptionvixbackersponsor)
- [先物 大口取引（ブロックトレード）売買日報 TaiwanFuturesBlockTradingDailyReport](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesblocktradingdailyreportbackersponsor)
- [オプション 大口取引（ブロックトレード）売買日報 TaiwanOptionBlockTradingDailyReport](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanoptionblocktradingdailyreportbackersponsor)
- [先物の原資産価格とベーシス TaiwanFuturesBasis](https://finmind.github.io/ja/tutor/TaiwanMarket/Derivative/#taiwanfuturesbasisbackersponsor)

----------------------------------
#### 先物・オプション 日次取引情報の対象一覧 TaiwanFutOptDailyInfo

- データメンテナンス記録：[TaiwanFutOptDailyInfo の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFutOptDailyInfo)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futopt_daily_info()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFutOptDailyInfo",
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
                dataset="TaiwanFutOptDailyInfo"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | code   | type              | name             |
        |---:|:-------|:------------------|:-----------------|
        |  0 | AAA    | TaiwanOptionDaily | 南亞1000股選擇權 |
        |  1 | AAO    | TaiwanOptionDaily | 南亞選擇權       |
        |  2 | ABA    | TaiwanOptionDaily | 中鋼1000股選擇權 |
        |  3 | ABO    | TaiwanOptionDaily | 中鋼選擇權       |
        |  4 | ACA    | TaiwanOptionDaily | 聯電選擇權       |
    === "Schema"
        ```
        {
            code: str, # 商品コード
            type: str, # 種類
            name: str # 商品名
        }
        ```

----------------------------------
#### 先物 日次取引情報 TaiwanFuturesDaily

- データ期間：1998-07-01 ~ now
- データ更新時刻 **月〜金曜 16:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesDaily の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesDaily)

??? note "最終の最良気配値 `best_bid`、`best_ask` について"
    - `best_bid`、`best_ask` は、その取引時間帯（`trading_session`）の終了時点で最後に表示された最良買い気配値と最良売り気配値です。先物は 1999-04-23 から提供しています。1999-04-22 以前は台湾先物取引所（TAIFEX）が提供していないため、値は `0` です。
    - `0` は、その取引時間帯の終了時点で気配がなかったことを表します。買いと売りの片方だけに気配がある場合もあります。スプレッドや仲値を計算する前に、どちらかが `0` のデータを除外してください。
    - スプレッド契約（`contract_date` に 2 つの限月を含むもの。例：`202004/202005`）の気配値は 2 つの限月の価格差のため、負の値になることがありますが、正常な値です。価格差がちょうど 0 になることもあるため、スプレッド契約の `0` は、気配がない場合と気配値が 0 の場合があります。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_daily(
            futures_id='TX',
            start_date='2020-04-01',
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
            "dataset": "TaiwanFuturesDaily",
            "data_id":"TX",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesDaily",
                data_id="TX",
                start_date= "2020-04-01",
                end_date= "2020-04-12"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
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
        df = api.taiwan_futures_daily(
            futures_id_list=['TXF', 'MXF', 'EXF'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | date       | futures_id   |   contract_date |   open |   max |   min |   close |   spread |   spread_per |   volume |   settlement_price |   open_interest | trading_session   |   best_bid |   best_ask |
        |---:|:-----------|:-------------|----------------:|-------:|------:|------:|--------:|---------:|-------------:|---------:|-------------------:|----------------:|:------------------|-----------:|-----------:|
        |  0 | 2020-04-01 | TX           |          202004 |   9588 |  9650 |  9551 |    9552 |      -43 |        -0.45 |   116273 |               9555 |           83725 | position          |       9551 |       9552 |
        |  1 | 2020-04-01 | TX           |          202004 |   9630 |  9665 |  9551 |    9575 |      -20 |        -0.21 |    73771 |                  0 |               0 | after_market      |       9573 |       9576 |
        |  2 | 2020-04-01 | TX           |          202005 |   9523 |  9580 |  9484 |    9486 |      -43 |        -0.45 |     1266 |               9486 |            6435 | position          |       9483 |       9485 |
        |  3 | 2020-04-01 | TX           |          202005 |   9565 |  9595 |  9486 |    9526 |       -3 |        -0.03 |      452 |                  0 |               0 | after_market      |       9506 |       9511 |
        |  4 | 2020-04-01 | TX           |          202006 |   9452 |  9508 |  9415 |    9419 |      -36 |        -0.38 |      106 |               9419 |            5547 | position          |       9411 |       9414 |
    === "Schema"
        ```
        {
            date: str, # 日付
            futures_id: str, # 先物コード
            contract_date: str, # 限月
            open: float32, # 始値
            max: float32, # 高値
            min: float32, # 安値
            close: float32, # 終値
            spread: float32, # 騰落幅
            spread_per: float32, # 騰落率
            volume: float64, # 出来高
            settlement_price: float32, # 清算値
            open_interest: float64, # 未決済建玉
            trading_session: str, # 取引時間帯
            best_bid: float64, # 最終の最良買い気配値
            best_ask: float64 # 最終の最良売り気配値
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_daily(
            start_date='2020-04-01'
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
            "dataset": "TaiwanFuturesDaily",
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
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesDaily",
                start_date= "2020-04-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)

        ```
!!! output
    === "DataFrame"
        |    | date       | futures_id   |   contract_date |   open |   max |   min |   close |   spread |   spread_per |   volume |   settlement_price |   open_interest | trading_session   |   best_bid |   best_ask |
        |---:|:-----------|:-------------|----------------:|-------:|------:|------:|--------:|---------:|-------------:|---------:|-------------------:|----------------:|:------------------|-----------:|-----------:|
        |  0 | 2020-04-01 | BRF          |          202005 |      0 |     0 |   0   |     0   |        0 |         0    |        0 |              681   |             381 | position          |          0 |          0 |
        |  1 | 2020-04-01 | BRF          |          202005 |    690 |   704 | 681   |   681   |       -9 |        -1.3  |       45 |                0   |               0 | after_market      |        681 |        695 |
        |  2 | 2020-04-01 | BRF          |          202006 |    795 |   799 | 774   |   774   |      -30 |        -3.73 |       63 |              774   |             435 | position          |        772 |      774.5 |
        |  3 | 2020-04-01 | BRF          |          202006 |    818 |   833 | 789.5 |   791   |      -13 |        -1.62 |       77 |                0   |               0 | after_market      |      786.5 |        815 |
        |  4 | 2020-04-01 | BRF          |          202007 |    881 |   881 | 874.5 |   874.5 |        7 |         0.81 |        3 |              874.5 |               3 | position          |        868 |        874 |
    === "Schema"
        ```
        {
            date: str, # 日付
            futures_id: str, # 先物コード
            contract_date: str, # 限月
            open: float32, # 始値
            max: float32, # 高値
            min: float32, # 安値
            close: float32, # 終値
            spread: float32, # 騰落幅
            spread_per: float32, # 騰落率
            volume: float64, # 出来高
            settlement_price: float32, # 清算値
            open_interest: float64, # 未決済建玉
            trading_session: str, # 取引時間帯
            best_bid: float64, # 最終の最良買い気配値
            best_ask: float64 # 最終の最良売り気配値
        }
        ```

----------------------------------
#### 先物 分足 TaiwanFuturesKBar（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2011-01-03 ~ now
- データ更新時刻 **月〜金曜 16:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- 1 回の検索で取得できるのは 1 日分のデータのみです
- data_id（先物コード）の指定が必須です。当日の全先物商品を一括で取得する場合は、[特定日の全データを一括取得](#taiwanfutureskbar-sponsorpro)をご利用ください
- `period` パラメータを付けると 5 / 10 / 15 / 30 / 60 分足を取得できます。詳しくは[複数期間の分足](#taiwanfutureskbar-period)をご覧ください
- データメンテナンス記録：[TaiwanFuturesKBar の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesKBar)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_futures_kbar(
            futures_id='TX',
            date='2024-01-02',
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
            "dataset": "TaiwanFuturesKBar",
            "data_id": "TX",
            "start_date": "2024-01-02",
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
                dataset="TaiwanFuturesKBar",
                data_id="TX",
                start_date="2024-01-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>% data.table
        head(df)
        ```

!!! output
    === "DataFrame"
        |    | date       | futures_id | contract_date | minute   |  open |  high |   low | close | volume |
        |---:|:-----------|:-----------|:--------------|:---------|------:|------:|------:|------:|-------:|
        |  0 | 2024-01-02 | TX         | 202401        | 08:45:00 | 17800 | 17810 | 17795 | 17805 |    150 |
        |  1 | 2024-01-02 | TX         | 202401        | 08:46:00 | 17805 | 17815 | 17800 | 17812 |     98 |
        |  2 | 2024-01-02 | TX         | 202401        | 08:47:00 | 17812 | 17820 | 17810 | 17818 |     75 |
        |  3 | 2024-01-02 | TX         | 202402        | 08:45:00 | 17750 | 17760 | 17745 | 17755 |     12 |
        |  4 | 2024-01-02 | TX         | 202402        | 08:46:00 | 17755 | 17765 | 17750 | 17760 |      8 |
    === "Schema"
        ```
        {
            date: str, # 日付
            futures_id: str, # 先物コード
            contract_date: str, # 限月
            minute: str, # 分単位の時刻
            open: float32, # 始値
            high: float32, # 高値
            low: float32, # 安値
            close: float32, # 終値
            volume: int64, # 出来高
        }
        ```

#### 複数期間の分足：5 / 10 / 15 / 30 / 60 分足（period パラメータ）（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定） { #taiwanfutureskbar-period }

- `TaiwanFuturesKBar` の検索時に `period` パラメータを付けると、1 分足から合成した複数期間の足を直接取得できます。
- `period` に指定できる値：`1min`（デフォルト）、`5min`、`10min`、`15min`、`30min`、`60min`。`period` を指定しない場合や `1min` を指定した場合の結果は、従来の 1 分足とまったく同じです。
- 会員ランク、データ期間、使用回数の数え方は 1 分足と同じです（1 回の検索で 1 日分、data_id の指定が必須、1 request につき 1 回）。フィールドも 1 分足と同じです。
- `period` が上記以外の場合は 400 を返し、使用回数には数えません：`parameter period must be one of 1min, 5min, 10min, 15min, 30min, 60min.`

??? note "複数期間の足の合成ルール"
    - `minute` はその足の**開始時刻**です。`open` は期間内の最初の値、`high` は最高値、`low` は最安値、`close` は最後の値、`volume` は期間内の合計です。
    - 日、商品、限月（`contract_date`）をまたいで合成することはありません。期間内に約定がない場合、その足は生成しません（足の補完は行いません）。
    - 08:45 ~ 14:59 は 08:45 を起点に区切ります。たとえば指数先物の 60 分足では、通常取引時間帯は 08:45、09:45、10:45、11:45、12:45 の 5 本です。**13:45 の引けの 1 分は直前の足に含めます**。
    - 15:00 以降（夜間取引を含む）は 15:00 を起点に区切り、日付をまたいでも同じ区切りを継続します。**05:00 の引けの 1 分は直前の足に含めます**。
    - 通常取引時間帯が 16:15 までの商品（一部の為替先物・商品先物）には 13:45 のルールは適用されず、13:45 は通常の 1 分として扱います。

??? note "FinMind パッケージを使う場合（2.1.5 以上が必要）"
    `taiwan_futures_kbar` に `period` パラメータが追加されました（デフォルトは `"1min"` で、動作は従来と同じです）：

    - `5min` / `10min` / `15min` / `30min` / `60min`：合成済みの足を API から直接取得します。
    - その他の分数（例：`45` や `"2h"`）：パッケージが 1 分足を取得し、同じルールでローカルで合成します。
    - ダウンロード済みの 1 分足も、`resample_kbar` で期間を変換できます：

    ```python
    from FinMind.utility.kbar import resample_kbar

    df_1min = api.taiwan_futures_kbar(futures_id="TX", date="2026-12-11")
    df_30min = resample_kbar(df_1min, "30min")
    ```

    `period` が不正な場合（例：`0`、`"5s"`、`"1d"`）は、request を送る前に `ValueError` が発生します。パッケージは `pip install -U FinMind` で更新してください。旧バージョンは `period` に対応していません。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_kbar(
            futures_id="TX",
            date="2026-12-11",
            period="15min",
        )
        # 期近限月の通常取引時間帯を抽出
        df = df[
            (df["contract_date"] == "202612")
            & (df["minute"] >= "08:45:00")
            & (df["minute"] <= "13:45:00")
        ].sort_values("minute").reset_index(drop=True)
        print(df.head(3))
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesKBar",
            "data_id": "TX",
            "start_date": "2026-12-11",
            "period": "15min",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = pd.DataFrame(resp.json()["data"])
        # 期近限月の通常取引時間帯を抽出
        data = data[
            (data["contract_date"] == "202612")
            & (data["minute"] >= "08:45:00")
            & (data["minute"] <= "13:45:00")
        ].sort_values("minute").reset_index(drop=True)
        print(data.head(3))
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
                dataset="TaiwanFuturesKBar",
                data_id="TX",
                start_date="2026-12-11",
                period="15min"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind', lapply(data$data, as.data.frame)) %>% data.table
        df = df[contract_date == "202612" & minute >= "08:45:00" & minute <= "13:45:00"][order(minute)]
        head(df, 3)
        ```

!!! output
    === "DataFrame"
        |    | date       | futures_id | contract_date | minute   |  open |  high |   low | close | volume |
        |---:|:-----------|:-----------|:--------------|:---------|------:|------:|------:|------:|-------:|
        |  0 | 2026-12-11 | TX         | 202612        | 08:45:00 | 37500 | 37584 | 37321 | 37439 |   9546 |
        |  1 | 2026-12-11 | TX         | 202612        | 09:00:00 | 37442 | 37550 | 37117 | 37239 |  17824 |
        |  2 | 2026-12-11 | TX         | 202612        | 09:15:00 | 37238 | 37326 | 37026 | 37032 |   9656 |
    === "Schema"
        ```
        {
            date: str, # 日付
            futures_id: str, # 先物コード
            contract_date: str, # 限月
            minute: str, # 足の開始時刻
            open: float32, # 始値
            high: float32, # 高値
            low: float32, # 安値
            close: float32, # 終値
            volume: int64, # 出来高
        }
        ```

#### 特定日の全データを一括取得（[Sponsor Pro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定） { #taiwanfutureskbar-sponsorpro }
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：2011-01-03 ~ now。取引日ごとに提供します。
- dataset、date パラメータを指定すると、その日の全先物商品の分足を返します。
- signed URL で 1 日分の parquet をダウンロードするため、銘柄ごとの検索は不要です。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_futures_kbar(
            date='2024-01-02',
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
            "dataset": "TaiwanFuturesKBar",
            "date": '2024-01-02',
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
                dataset="TaiwanFuturesKBar",
                date= "2024-01-02"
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
        |    | date       | futures_id | contract_date | minute   |   open |   high |    low |  close | volume |
        |---:|:-----------|:-----------|:--------------|:---------|-------:|-------:|-------:|-------:|-------:|
        |  0 | 2024-01-02 | BRF        | 202403        | 09:01:00 | 2353.5 | 2353.5 | 2353.5 | 2353.5 |      2 |
        |  1 | 2024-01-02 | BRF        | 202403        | 09:03:00 | 2353.5 | 2353.5 | 2353.5 | 2353.5 |      2 |
        |  2 | 2024-01-02 | BRF        | 202403        | 09:32:00 | 2365.5 | 2365.5 | 2365.5 | 2365.5 |      2 |
        |  3 | 2024-01-02 | BRF        | 202403        | 09:37:00 |   2365 |   2365 |   2365 |   2365 |     22 |
        |  4 | 2024-01-02 | BRF        | 202403        | 09:50:00 |   2369 |   2369 |   2369 |   2369 |      2 |
    === "Schema"
        ```
        {
            date: str, # 日付
            futures_id: str, # 先物コード
            contract_date: str, # 限月
            minute: str, # 分単位の時刻
            open: float64, # 始値
            high: float64, # 高値
            low: float64, # 安値
            close: float64, # 終値
            volume: int64, # 出来高
        }
        ```

----------------------------------
#### オプション 日次取引情報 TaiwanOptionDaily

- データ期間：2001-12-01 ~ now
- データ更新時刻 **月〜金曜 16:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanOptionDaily の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionDaily)

??? note "最終の最良気配値 `best_bid`、`best_ask` について"
    - `best_bid`、`best_ask` は、その取引時間帯（`trading_session`）の終了時点で最後に表示された最良買い気配値と最良売り気配値です。データ期間は他の項目と同じです。
    - `0` は、その取引時間帯の終了時点で気配がなかったことを表します。買いと売りの片方だけに気配がある場合もあります。スプレッドや仲値を計算する前に、どちらかが `0` のデータを除外してください。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_daily(
            option_id='TXO',
            start_date='2020-04-01',
            end_date='2020-04-02',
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
            "dataset": "TaiwanOptionDaily",
            "data_id":"TXO",
            "start_date": "2020-04-01",
            "end_date": "2020-04-02",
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
                dataset="TaiwanOptionDaily",
                data_id="TXO",
                start_date= "2020-04-01",
                end_date= "2020-04-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table

        ```
    === "Package-Async"
        ```python
        from FinMind.data import DataLoader
        from loguru import logger
        import datetime

        api = DataLoader()
        api.login_by_token(api_token='token')

        start = datetime.datetime.now()
        df = api.taiwan_option_daily(
            option_id_list=['TXO', 'TEO'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | date       | option_id   |   contract_date |   strike_price | call_put   |   open |   max |   min |   close |   volume |   settlement_price |   open_interest | trading_session   |   best_bid |   best_ask |
        |---:|:-----------|:------------|----------------:|---------------:|:-----------|-------:|------:|------:|--------:|---------:|-------------------:|----------------:|:------------------|-----------:|-----------:|
        |  0 | 2020-04-01 | TXO         |        202004W1 |           8300 | call       |      0 |     0 |     0 |       0 |        0 |                  0 |               3 | position          |       1250 |       1450 |
        |  1 | 2020-04-01 | TXO         |        202004W1 |           8300 | call       |      0 |     0 |     0 |       0 |        0 |                  0 |               0 | after_market      |        411 |          0 |
        |  2 | 2020-04-01 | TXO         |        202004W1 |           8300 | put        |    0.1 |   0.2 |   0.1 |     0.1 |      325 |                  0 |            6253 | position          |          0 |        0.1 |
        |  3 | 2020-04-01 | TXO         |        202004W1 |           8300 | put        |    0.2 |   0.2 |   0.1 |     0.2 |      382 |                  0 |               0 | after_market      |        0.1 |        0.2 |
        |  4 | 2020-04-01 | TXO         |        202004W1 |           8400 | call       |      0 |     0 |     0 |       0 |        0 |                  0 |               3 | position          |       1150 |       1350 |
    === "Schema"
        ```
        {
            date: str, # 日付
            option_id: str, # オプションコード
            contract_date: str, # 限月
            strike_price:float32, # 権利行使価格
            call_put: str, # コール／プット
            open: float32, # 始値
            max: float32, # 高値
            min: float32, # 安値
            close: float32, # 終値
            volume: float64, # 出来高
            settlement_price: float32, # 清算値
            open_interest: float64, # 未決済建玉
            trading_session: str, # 取引時間帯
            best_bid: float64, # 最終の最良買い気配値
            best_ask: float64 # 最終の最良売り気配値
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_daily(
            start_date='2020-04-01'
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
            "dataset": "TaiwanOptionDaily",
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
                dataset="TaiwanOptionDaily",
                start_date= "2020-04-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       | option_id   |   contract_date |   strike_price | call_put   |   open |   max |   min |   close |   volume |   settlement_price |   open_interest | trading_session   |   best_bid |   best_ask |
        |---:|:-----------|:------------|----------------:|---------------:|:-----------|-------:|------:|------:|--------:|---------:|-------------------:|----------------:|:------------------|-----------:|-----------:|
        |  0 | 2020-04-01 | CAO         |          202004 |             40 | call       |      0 |     0 |     0 |       0 |        0 |               13.7 |               0 | position          |          0 |          0 |
        |  1 | 2020-04-01 | CAO         |          202004 |             40 | put        |      0 |     0 |     0 |       0 |        0 |               0.01 |               0 | position          |          0 |          0 |
        |  2 | 2020-04-01 | CAO         |          202004 |             41 | call       |      0 |     0 |     0 |       0 |        0 |               12.7 |               0 | position          |          0 |          0 |
        |  3 | 2020-04-01 | CAO         |          202004 |             41 | put        |      0 |     0 |     0 |       0 |        0 |               0.01 |               0 | position          |          0 |          0 |
        |  4 | 2020-04-01 | CAO         |          202004 |             42 | call       |      0 |     0 |     0 |       0 |        0 |               11.7 |               0 | position          |          0 |          0 |
    === "Schema"
        ```
        {
            date: str, # 日付
            option_id: str, # オプションコード
            contract_date: str, # 限月
            strike_price: float32, # 権利行使価格
            call_put: str, # コール／プット
            open: float32, # 始値
            max: float32, # 高値
            min: float32, # 安値
            close: float32, # 終値
            volume: float64, # 出来高
            settlement_price: float32, # 清算値
            open_interest: float64, # 未決済建玉
            trading_session: str, # 取引時間帯
            best_bid: float64, # 最終の最良買い気配値
            best_ask: float64 # 最終の最良売り気配値
        }
        ```

----------------------------------
#### 先物 ティック（約定明細） TaiwanFuturesTick（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです
- data_id（先物コード）の指定が必須です。当日の全先物商品を一括で取得する場合は、[特定日の全データを一括取得](#sponsor-pro)をご利用ください
- データ期間：2011-01-03 ~ now
- データ更新時刻 **月〜金曜 6:00（夜間取引）、15:15（日中取引）（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesTick の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesTick)

??? note "出来高（volume）の数え方"
    ティックの出来高は「双方向」で数えます。1 件の約定について、買い手と売り手をそれぞれ 1 回ずつ記録します。そのためティックの volume を合計すると、日次取引データ TaiwanFuturesDaily（片側の枚数）の約 **2 倍**になります。スプレッド／コンビネーション注文は 2 つのレッグ（leg）を含むため、ティックの数量は日次の約 **4 倍**です。ティックと日次の出来高を比較するときは、この比率で換算してください。

    **限月別の照合式**：ある限月（例：202606）について、同じ取引時間帯では、

    `単一限月の行（contract_date = 202606）の volume 合計 ＋ その限月を含むスプレッドの行（例：202606/202607）の volume 合計 ÷ 2 ＝ 2 × TaiwanFuturesDaily のその限月の volume − 2 × その限月の相対交渉申告による大口取引の枚数`

    - スプレッドの行の volume は、TaiwanFuturesDaily のそのスプレッド契約（contract_date に 2 つの限月を含む）の volume のちょうど 4 倍です。スプレッドの約定は 1 枚ごとに 2 つの限月の日次出来高へそれぞれ計上されるため、単一限月に換算するときは 2 で割る必要があり、全量をそのまま足すことはできません。
    - **相対交渉申告（議價申報）による大口取引はティックデータには現れませんが、日次の出来高には計上されます**。この種の約定は決済週の前のロールオーバー（期近と翌限月の枚数が同じ）で多く発生し、決済週の前後にティックの数量が日次の 2 倍を明らかに下回る主な原因です。ティックデータの欠落ではありません。約定明細は台湾先物取引所のウェブサイトの「交易資訊 > 鉅額交易 > 每日成交資訊 > 議價申報成交」で確認できます。取引時間帯が「一般」のものは通常取引時間帯（position）、「盤後」のものはその取引日の夜間取引（after_market）に計上されます。

??? note "夜間取引のティックがどの取引日に属するか"
    夜間取引（盤後交易）は台湾先物取引所の規則により「翌営業日を取引日」とします。ある取引日 D の夜間取引（after_market）とは、「前営業日の 15:00 から D 当日の 05:00 まで」の区間を指します。
    したがって、ティックファイルでは次のようになります：

    - **00:00–05:00** のティックは、TaiwanFuturesDaily の**取引日 D（当日）**の夜間取引（after_market）に属します。
    - **08:45–13:45** のティックは、取引日 D の通常取引時間帯（position）に属します。
    - **15:00–24:00** のティックは、**翌取引日**の夜間取引に属します。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_tick(
            futures_id='MTX',
            date='2020-04-01'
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
            "dataset": "TaiwanFuturesTick",
            "data_id": "MTX",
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
        url = 'https://api.finmindtrade.com/api/v4/data'
        token = "" # ログインのページを参照してキーを取得
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesTick",
                data_id="MTX",
                start_date= "2020-01-02",
                token = "" # ログインのページを参照してキーを取得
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
        |    |   contract_date | date                | futures_id   |   price |   volume |
        |---:|----------------:|:--------------------|:-------------|--------:|---------:|
        |  0 |          202004 | 2020-04-01 00:00:01 | MTX          |    9641 |        2 |
        |  1 |          202004 | 2020-04-01 00:00:01 | MTX          |    9641 |        2 |
        |  2 |          202004 | 2020-04-01 00:00:01 | MTX          |    9641 |        6 |
        |  3 |          202004 | 2020-04-01 00:00:02 | MTX          |    9640 |        2 |
        |  4 |          202004 | 2020-04-01 00:00:02 | MTX          |    9640 |        2 |
    === "Schema"
        ```
        {
            ExercisePrice: float32,
            PutCall: str, # コール／プット
            contract_date: str, # 限月
            date: str, # 日付
            futures_id: str, # 先物コード
            price: float32, # 約定価格
            volume: int32 # 出来高
        }
        ```

#### 特定日の全データを一括取得（[Sponsor Pro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：2011-01-03 ~ now。取引日ごとに提供します。
- dataset、date パラメータを指定すると、その日の市場全体のデータを返します。
- signed URL で 1 日分の parquet をダウンロードするため、銘柄ごとの検索は不要です。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_tick(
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
            "dataset": "TaiwanFuturesTick",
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
                dataset="TaiwanFuturesTick",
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
        |    |   contract_date | date                | futures_id   |   price |   volume |
        |---:|----------------:|:--------------------|:-------------|--------:|---------:|
        |  0 |          202601 | 2026-01-02 00:00:01 | MTX          |   23100 |        2 |
        |  1 |          202601 | 2026-01-02 00:00:01 | MTX          |   23100 |        2 |
        |  2 |          202601 | 2026-01-02 00:00:01 | MTX          |   23100 |        6 |
        |  3 |          202601 | 2026-01-02 00:00:02 | MTX          |   23098 |        2 |
        |  4 |          202601 | 2026-01-02 00:00:02 | MTX          |   23098 |        2 |
    === "Schema"
        ```
        {
            date: str, # 日付
            futures_id: str, # 先物コード
            contract_date: str, # 限月
            price: float32, # 約定価格
            volume: int32 # 出来高
        }
        ```

----------------------------------
#### 先物スプレッド ティック（約定明細） TaiwanFuturesSpreadTick（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです
- データ期間：2026-04-27 ~ now（提供開始後、取引日ごとに蓄積しています）
- :warning: 研究目的では **2026-06-12** 以降のデータの利用をおすすめします。2026-06-11 以前のデータには欠落があり、補完できません
- データ更新時刻 **月〜金曜 取引時間中、取引終了後**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesSpreadTick の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesSpreadTick)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_spread_tick(
            futures_id='CAF',
            date='2026-06-09'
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
            "dataset": "TaiwanFuturesSpreadTick",
            "data_id": "CAF",
            "start_date": "2026-06-09",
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
                dataset="TaiwanFuturesSpreadTick",
                data_id="CAF",
                start_date= "2026-06-09",
                token = "" # ログインのページを参照してキーを取得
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
        |    | contract_date   | date       | time     | futures_id   |   price |   volume |   near_price |   far_price |   spread_to_spread |
        |---:|:----------------|:-----------|:---------|:-------------|--------:|---------:|-------------:|------------:|-------------------:|
        |  0 | 202606/202607   | 2026-06-09 | 08:45:03 | CAF          |    0.5  |        4 |       100.5  |     101     |                  0 |
        |  1 | 202606/202607   | 2026-06-09 | 08:45:05 | CAF          |    0.5  |        4 |       101    |     101.5   |                  0 |
        |  2 | 202606/202607   | 2026-06-09 | 08:50:38 | CAF          |    0.6  |        4 |       100    |     100.6   |                  1 |
        |  3 | 202606/202607   | 2026-06-09 | 08:50:38 | CAF          |    0.61 |        4 |       100    |     100.61  |                  1 |
    === "Schema"
        ```
        {
            date: str, # 日付
            time: str, # 時刻
            futures_id: str, # 先物コード
            contract_date: str, # 限月（期近/期先）
            price: float32, # スプレッドの約定価格
            volume: int32, # 出来高
            near_price: float32, # 期近の価格
            far_price: float32, # 期先の価格
            spread_to_spread: int32 # スプレッド対スプレッドの約定かどうか（1 はい、0 いいえ）
        }
        ```

----------------------------------
#### オプション ティック（約定明細） TaiwanOptionTick（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです
- data_id（オプションコード）の指定が必須です。当日の全オプション商品を一括で取得する場合は、[特定日の全データを一括取得](#sponsor-pro_1)をご利用ください
- データ期間：2011-01-03 ~ now
- データ更新時刻 **月〜金曜 6:00（夜間取引）、15:15（日中取引）（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanOptionTick の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionTick)

??? note "出来高（volume）の数え方"
    ティックの出来高は「双方向」で数えます。1 件の約定について、買い手と売り手をそれぞれ 1 回ずつ記録するため、同じ時刻・同じ銘柄（限月／週、権利行使価格、コール／プット）・同じ価格のティックの volume 合計は必ず偶数になり、内容が同じ記録が 2 件並ぶことがよくあります。ティックの volume を合計すると、日次取引データ TaiwanOptionDaily（片側の枚数）の約 **2 倍**になりますが、重複した記録ではありません。ティックと日次の出来高を比較するときは、この比率で換算してください。

    **銘柄別の照合式**：ある銘柄（contract_date、権利行使価格、コール／プットが同じもの）について、同じ取引時間帯では、

    `その銘柄のティックの volume 合計 ＝ 2 × TaiwanOptionDaily のその銘柄の volume − 2 × その銘柄の相対交渉申告による大口取引の枚数`

    - **相対交渉申告（議價申報）による大口取引はティックデータには現れませんが、日次の出来高には計上されます**。これがティックの数量が日次の 2 倍をやや下回る理由であり、ティックデータの欠落ではありません。約定明細は台湾先物取引所のウェブサイトの「交易資訊 > 鉅額交易 > 每日成交資訊 > 議價申報成交」で確認できます。取引時間帯が「一般」のものは通常取引時間帯（position）、「盤後」のものはその取引日の夜間取引（after_market）に計上されます。
    - ティックデータに含まれるのは約定価格と出来高のみで、**買い手主導／売り手主導（約定の方向）を示すフィールドはありません**。

??? note "夜間取引のティックがどの取引日に属するか"
    夜間取引（盤後交易）は台湾先物取引所の規則により「翌営業日を取引日」とします。ある取引日 D の夜間取引（after_market）とは、「前営業日の 15:00 から D 当日の 05:00 まで」の区間を指します。
    したがって、ティックファイルでは次のようになります：

    - **00:00–05:00** のティックは、TaiwanOptionDaily の**取引日 D（当日）**の夜間取引（after_market）に属します。
    - **08:45–13:45** のティックは、取引日 D の通常取引時間帯（position）に属します。
    - **15:00–24:00** のティックは、**翌取引日**の夜間取引に属します。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_tick(
            option_id='OCO',
            date='2020-04-01'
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
            "dataset": "TaiwanOptionTick",
            "data_id": "OCO",
            "start_date": "2019-09-05",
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
                dataset="TaiwanOptionTick",
                data_id="OCO",
                start_date= "2019-09-05",
                token = "" # ログインのページを参照してキーを取得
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
        df = api.taiwan_option_tick(
            option_id_list=['TXO', 'TEO'],
            date=date,
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    |   ExercisePrice | PutCall   |   contract_date | date                | option_id   |   price |   volume |
        |---:|----------------:|:----------|----------------:|:--------------------|:------------|--------:|---------:|
        |  0 |            20.5 | P         |          202004 | 2020-04-01 10:26:58 | OCO         |    0.29 |        1 |
        |  1 |            20.5 | P         |          202004 | 2020-04-01 10:26:58 | OCO         |    0.29 |        1 |
        |  2 |            21   | P         |          202004 | 2020-04-01 10:26:58 | OCO         |    0.44 |        2 |
        |  3 |            21   | P         |          202004 | 2020-04-01 10:26:58 | OCO         |    0.44 |        2 |
        |  4 |            21   | P         |          202004 | 2020-04-01 10:26:58 | OCO         |    0.44 |        4 |
    === "Schema"
        ```
        {
            ExercisePrice: float32,
            PutCall: str, # コール／プット
            contract_date: str, # 限月
            date: str, # 日付
            option_id: str, # オプションコード
            price: float32, # 約定価格
            volume: int32 # 出来高
        }
        ```

#### 特定日の全データを一括取得（[Sponsor Pro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（データ量が大きいため、1 回のリクエストで取得できるのは 1 日分のみです）

- データ期間：2011-01-03 ~ now。取引日ごとに提供します。
- dataset、date パラメータを指定すると、その日の市場全体のデータを返します。
- signed URL で 1 日分の parquet をダウンロードするため、銘柄ごとの検索は不要です。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_tick(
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
            "dataset": "TaiwanOptionTick",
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
                dataset="TaiwanOptionTick",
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
        |    |   ExercisePrice | PutCall   |   contract_date | date                | option_id   |   price |   volume |
        |---:|----------------:|:----------|----------------:|:--------------------|:------------|--------:|---------:|
        |  0 |           22000 | C         |          202601 | 2026-01-02 10:00:01 | TXO         |    0.50 |        1 |
        |  1 |           22000 | C         |          202601 | 2026-01-02 10:00:02 | TXO         |    0.50 |        1 |
        |  2 |           22000 | P         |          202601 | 2026-01-02 10:00:03 | TXO         |    0.80 |        2 |
        |  3 |           22000 | P         |          202601 | 2026-01-02 10:00:04 | TXO         |    0.80 |        2 |
        |  4 |           22500 | C         |          202601 | 2026-01-02 10:00:05 | TXO         |    1.20 |        4 |
    === "Schema"
        ```
        {
            date: str, # 日付
            option_id: str, # オプションコード
            ExercisePrice: float32, # 権利行使価格
            contract_date: str, # 限月
            PutCall: str, # コール／プット
            price: float32, # 約定価格
            volume: int32 # 出来高
        }
        ```

----------------------------------
#### 先物 三大機関投資家の売買 TaiwanFuturesInstitutionalInvestors

- データ期間：2010-11-29 ~ now
- データ更新時刻 **月〜金曜 18:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesInstitutionalInvestors の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesInstitutionalInvestors)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_institutional_investors(
            data_id='TX',
            start_date='2020-04-01',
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
            "dataset": "TaiwanFuturesInstitutionalInvestors",
            "data_id": "TX",# "TXO"
            "start_date": "2020-04-01",
            "end_date": "2020-04-12",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df.head())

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
                dataset="TaiwanFuturesInstitutionalInvestors",
                data_id="TX",
                start_date= "2020-04-01",
                end_date= "2020-04-12",
                token = "" # ログインのページを参照してキーを取得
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
        df = api.taiwan_futures_institutional_investors(
            futures_id_list=['TXF', 'MXF', 'EXF'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | name   | date       | institutional_investors   |   long_deal_volume |   long_deal_amount |   short_deal_volume |   short_deal_amount |   long_open_interest_balance_volume |   long_open_interest_balance_amount |   short_open_interest_balance_volume |   short_open_interest_balance_amount |
        |---:|:-------|:-----------|:--------------------------|-------------------:|-------------------:|--------------------:|--------------------:|------------------------------------:|------------------------------------:|-------------------------------------:|-------------------------------------:|
        |  0 | TX     | 2020-04-01 | 自營商                    |              15050 |           28875620 |               15325 |            29415959 |                               19022 |                            36062632 |                                15962 |                             30209225 |
        |  1 | TX     | 2020-04-01 | 外資                      |              79042 |          151832089 |               75938 |           145876617 |                               65435 |                           124990394 |                                14318 |                             27292956 |
        |  2 | TX     | 2020-04-01 | 投信                      |                 30 |              57341 |                1313 |             2510881 |                                3770 |                             7204470 |                                37345 |                             71365191 |
        |  3 | TX     | 2020-04-06 | 自營商                    |              15412 |           29817592 |               14569 |            28153648 |                               19528 |                            38087211 |                                15628 |                             30423409 |
        |  4 | TX     | 2020-04-06 | 投信                      |               1135 |            2226831 |                  53 |              102477 |                                3800 |                             7465480 |                                36293 |                             71299930 |
    === "Schema"
        ```
        {
            name: str, # 商品名
            date: str, # 日付
            institutional_investors: str, # 投資主体の区分
            long_deal_volume: int32, # 買い方（ロング）の枚数
            long_deal_amount: int32, # 買い方（ロング）の契約金額
            short_deal_volume: int32, # 売り方（ショート）の枚数
            short_deal_amount: int32, # 売り方（ショート）の契約金額
            long_open_interest_balance_volume: int32, # 買い方（ロング）の未決済建玉の枚数
            long_open_interest_balance_amount: int32, # 買い方（ロング）の未決済建玉の契約金額
            short_open_interest_balance_volume: int32, # 売り方（ショート）の未決済建玉の枚数
            short_open_interest_balance_amount: int32 # 売り方（ショート）の未決済建玉の契約金額
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futopt_institutional_investors(
            start_date='2020-04-01'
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
            "dataset": "TaiwanFuturesInstitutionalInvestors",
            "start_date": "2019-04-03",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df)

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
                dataset="TaiwanFuturesInstitutionalInvestors",
                start_date= "2019-04-03"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | name   | date       | institutional_investors   |   long_deal_volume |   long_deal_amount |   short_deal_volume |   short_deal_amount |   long_open_interest_balance_volume |   long_open_interest_balance_amount |   short_open_interest_balance_volume |   short_open_interest_balance_amount |
        |---:|:-------|:-----------|:--------------------------|-------------------:|-------------------:|--------------------:|--------------------:|------------------------------------:|------------------------------------:|-------------------------------------:|-------------------------------------:|
        |  0 | ETF    | 2020-04-01 | 外資                      |                782 |             492994 |                 840 |              541759 |                                4462 |                             3167434 |                                 2552 |                               846756 |
        |  1 | ETF    | 2020-04-01 | 投信                      |                  0 |                  0 |                   0 |                   0 |                                2702 |                             1071881 |                                 4079 |                              2791150 |
        |  2 | ETF    | 2020-04-01 | 自營商                    |                405 |             151407 |                 431 |              161203 |                                4493 |                             2209637 |                                 4931 |                              2386376 |
        |  3 | ETO    | 2020-04-01 | 投信                      |                  0 |                  0 |                   0 |                   0 |                                   0 |                                   0 |                                    0 |                                    0 |
        |  4 | ETO    | 2020-04-01 | 外資                      |                  0 |                  0 |                   0 |                   0 |                                   0 |                                   0 |                                    0 |                                    0 |
    === "Schema"
        ```
        {
            name: str, # 商品名
            date: str, # 日付
            institutional_investors: str, # 投資主体の区分
            long_deal_volume: int32, # 買い方（ロング）の枚数
            long_deal_amount: int32, # 買い方（ロング）の契約金額
            short_deal_volume: int32, # 売り方（ショート）の枚数
            short_deal_amount: int32, # 売り方（ショート）の契約金額
            long_open_interest_balance_volume: int32, # 買い方（ロング）の未決済建玉の枚数
            long_open_interest_balance_amount: int32, # 買い方（ロング）の未決済建玉の契約金額
            short_open_interest_balance_volume: int32, # 売り方（ショート）の未決済建玉の枚数
            short_open_interest_balance_amount: int32 # 売り方（ショート）の未決済建玉の契約金額
        }
        ```

----------------------------------
#### オプション 三大機関投資家の売買 TaiwanOptionInstitutionalInvestors

- データ期間：2010-11-29 ~ now
- データ更新時刻 **月〜金曜 16:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanOptionInstitutionalInvestors の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionInstitutionalInvestors)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_institutional_investors(
            data_id='TXO',
            start_date='2020-04-01',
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
            "dataset": "TaiwanOptionInstitutionalInvestors",
            "data_id": "TXO",
            "start_date": "2020-04-01",
            "end_date": "2020-04-12",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df)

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
                dataset="TaiwanOptionInstitutionalInvestors",
                data_id="TX",# "TXO"
                start_date= "2020-04-01",
                end_date= "2020-04-12",
                token = "" # ログインのページを参照してキーを取得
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
        df = api.taiwan_option_institutional_investors(
            option_id_list=['TXO', 'TEO'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | name   | date       | call_put   |  institutional_investors   |   long_deal_volume |   long_deal_amount |   short_deal_volume |   short_deal_amount |   long_open_interest_balance_volume |   long_open_interest_balance_amount |   short_open_interest_balance_volume |   short_open_interest_balance_amount |
        |---:|:-------|:-----------|:-----------|:--------------------------|-------------------:|-------------------:|--------------------:|--------------------:|------------------------------------:|------------------------------------:|-------------------------------------:|-------------------------------------:|
        |  0 | TXO    | 2020-04-01 | 買權  | 自營商                    |             139973 |             370181 |              163094 |              356201 |                               58152 |                              504601 |                                81614 |                               517097 |
        |  1 | TXO    | 2020-04-01 | 買權  | 投信                      |                  0 |                  0 |                   0 |                   0 |                                   0 |                                   0 |                                    0 |                                    0 |
        |  2 | TXO    | 2020-04-01 | 買權  | 外資                      |              69409 |             214529 |               61586 |              224112 |                               75953 |                              630438 |                                55645 |                               586723 |
        |  3 | TXO    | 2020-04-06 | 買權  | 自營商                    |             124528 |             453602 |              132575 |              475720 |                               67677 |                              646018 |                                99186 |                               671818 |
        |  4 | TXO    | 2020-04-06 | 賣權  | 投信                      |                  0 |                  0 |                   0 |                   0 |                                   0 |                                   0 |                                    0 |                                    0 |
    === "Schema"
        ```
        {
            name: str, # 商品名
            date: str, # 日付
            call_put: str, # コール/プット
            institutional_investors: str, # 投資主体の区分
            long_deal_volume: int32, # 買い方（ロング）の枚数
            long_deal_amount: int32, # 買い方（ロング）の契約金額
            short_deal_volume: int32, # 売り方（ショート）の枚数
            short_deal_amount: int32, # 売り方（ショート）の契約金額
            long_open_interest_balance_volume: int32, # 買い方（ロング）の未決済建玉の枚数
            long_open_interest_balance_amount: int32, # 買い方（ロング）の未決済建玉の契約金額
            short_open_interest_balance_volume: int32, # 売り方（ショート）の未決済建玉の枚数
            short_open_interest_balance_amount: int32 # 売り方（ショート）の未決済建玉の契約金額
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futopt_institutional_investors(
            data_id='TXO',
            start_date='2020-04-01'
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
            "dataset": "TaiwanOptionInstitutionalInvestors",
            "start_date": "2019-04-03",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df)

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
                dataset="TaiwanOptionInstitutionalInvestors",
                start_date= "2019-04-03"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | name   | date       | institutional_investors   |   long_deal_volume |   long_deal_amount |   short_deal_volume |   short_deal_amount |   long_open_interest_balance_volume |   long_open_interest_balance_amount |   short_open_interest_balance_volume |   short_open_interest_balance_amount |
        |---:|:-------|:-----------|:--------------------------|-------------------:|-------------------:|--------------------:|--------------------:|------------------------------------:|------------------------------------:|-------------------------------------:|-------------------------------------:|
        |  0 | TXO    | 2020-04-01 | 自營商                    |             139973 |             370181 |              163094 |              356201 |                               58152 |                              504601 |                                81614 |                               517097 |
        |  1 | TXO    | 2020-04-01 | 投信                      |                  0 |                  0 |                   0 |                   0 |                                   0 |                                   0 |                                    0 |                                    0 |
        |  2 | TXO    | 2020-04-01 | 外資                      |              69409 |             214529 |               61586 |              224112 |                               75953 |                              630438 |                                55645 |                               586723 |
        |  3 | TXO    | 2020-04-06 | 自營商                    |             124528 |             453602 |              132575 |              475720 |                               67677 |                              646018 |                                99186 |                               671818 |
        |  4 | TXO    | 2020-04-06 | 投信                      |                  0 |                  0 |                   0 |                   0 |                                   0 |                                   0 |                                    0 |                                    0 |
    === "Schema"
        ```
        {
            name: str, # 商品名
            date: str, # 日付
            call_put: str, # コール/プット
            institutional_investors: str, # 投資主体の区分
            long_deal_volume: int32, # 買い方（ロング）の枚数
            long_deal_amount: int32, # 買い方（ロング）の契約金額
            short_deal_volume: int32, # 売り方（ショート）の枚数
            short_deal_amount: int32, # 売り方（ショート）の契約金額
            long_open_interest_balance_volume: int32, # 買い方（ロング）の未決済建玉の枚数
            long_open_interest_balance_amount: int32, # 買い方（ロング）の未決済建玉の契約金額
            short_open_interest_balance_volume: int32, # 売り方（ショート）の未決済建玉の枚数
            short_open_interest_balance_amount: int32 # 売り方（ショート）の未決済建玉の契約金額
        }
        ```

----------------------------------

#### 先物 夜間取引の三大機関投資家売買 TaiwanFuturesInstitutionalInvestorsAfterHours（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2021-10-12 ~ now
- データ更新時刻 **月〜土曜 05:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesInstitutionalInvestorsAfterHours の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesInstitutionalInvestorsAfterHours)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesInstitutionalInvestorsAfterHours",
            "data_id": "TX",
            "start_date": "2021-10-12",
            "end_date": "2024-04-12",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df.head())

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
                dataset="TaiwanFuturesInstitutionalInvestorsAfterHours",
                data_id="TX",
                start_date= "2021-10-12",
                end_date= "2024-04-12"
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
        df = api.taiwan_futures_institutional_investors_after_hours(
            futures_id_list=['TXF', 'MXF', 'EXF'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | futures_id   | date       | institutional_investors   |   long_deal_volume |   long_deal_amount |   short_deal_volume |   short_deal_amount |
        |---:|:-------------|:-----------|:--------------------------|-------------------:|-------------------:|--------------------:|--------------------:|
        |  0 | TX           | 2021-10-12 | 自營商                    |               1690 |            5615098 |                1516 |             5034732 |
        |  1 | TX           | 2021-10-12 | 投信                      |                  0 |                  0 |                   0 |                   0 |
        |  2 | TX           | 2021-10-12 | 外資                      |              16315 |           54215114 |               14737 |            48973486 |
        |  3 | TX           | 2021-10-13 | 自營商                    |               2307 |            7608759 |                2252 |             7427497 |
        |  4 | TX           | 2021-10-13 | 投信                      |                  0 |                  0 |                   0 |                   0 |
    === "Schema"
        ```
        {
            name: str, # 商品名
            date: str, # 日付
            institutional_investors: str, # 投資主体の区分
            long_deal_volume: int32, # 買い方（ロング）の枚数
            long_deal_amount: int32, # 買い方（ロング）の契約金額
            short_deal_volume: int32, # 売り方（ショート）の枚数
            short_deal_amount: int32 # 売り方（ショート）の契約金額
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
            "dataset": "TaiwanFuturesInstitutionalInvestorsAfterHours",
            "start_date": "2021-10-12",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df)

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
                dataset="TaiwanFuturesInstitutionalInvestorsAfterHours",
                start_date= "2021-10-12"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | futures_id   | date       | institutional_investors   |   long_deal_volume |   long_deal_amount |   short_deal_volume |   short_deal_amount |
        |---:|:-------------|:-----------|:--------------------------|-------------------:|-------------------:|--------------------:|--------------------:|
        |  0 | F1F          | 2021-10-12 | 自營商                    |                 39 |              13769 |                  41 |               14477 |
        |  1 | F1F          | 2021-10-12 | 投信                      |                  0 |                  0 |                   0 |                   0 |
        |  2 | F1F          | 2021-10-12 | 外資                      |                 83 |              29320 |                  35 |               12349 |
        |  3 | MTX          | 2021-10-12 | 自營商                    |               2454 |            2037796 |                2761 |             2292564 |
        |  4 | MTX          | 2021-10-12 | 投信                      |                  0 |                  0 |                   0 |                   0 |
    === "Schema"
        ```
        {
            name: str, # 商品名
            date: str, # 日付
            institutional_investors: str, # 投資主体の区分
            long_deal_volume: int32, # 買い方（ロング）の枚数
            long_deal_amount: int32, # 買い方（ロング）の契約金額
            short_deal_volume: int32, # 売り方（ショート）の枚数
            short_deal_amount: int32 # 売り方（ショート）の契約金額
        }
        ```

----------------------------------
#### オプション 夜間取引の三大機関投資家売買 TaiwanOptionInstitutionalInvestorsAfterHours（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2021-10-12 ~ now
- データ更新時刻 **月〜土曜 05:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanOptionInstitutionalInvestorsAfterHours の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionInstitutionalInvestorsAfterHours)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanOptionInstitutionalInvestorsAfterHours",
            "data_id": "TXO",
            "start_date": "2021-10-12",
            "end_date": "2024-04-12",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df)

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
                dataset="TaiwanOptionInstitutionalInvestorsAfterHours",
                data_id="TXO",
                start_date= "2021-10-12",
                end_date= "2024-04-12"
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
        df = api.taiwan_option_institutional_investors_after_hours(
            option_id_list=['TXO', 'TEO'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | option_id   | date       | call_put   | institutional_investors   |   long_deal_volume |   long_deal_amount |   short_deal_volume |   short_deal_amount |
        |---:|:------------|:-----------|:-----------|:--------------------------|-------------------:|-------------------:|--------------------:|--------------------:|
        |  0 | TXO         | 2021-10-12 | CALL       | 自營商                    |              14018 |              45608 |               14478 |               48062 |
        |  1 | TXO         | 2021-10-12 | CALL       | 投信                      |                  0 |                  0 |                   0 |                   0 |
        |  2 | TXO         | 2021-10-12 | CALL       | 外資                      |              16060 |              78585 |               14961 |               68018 |
        |  3 | TXO         | 2021-10-12 | PUT        | 自營商                    |              12802 |              50821 |               15570 |               66005 |
        |  4 | TXO         | 2021-10-12 | PUT        | 投信                      |                  0 |                  0 |                   0 |                   0 |
    === "Schema"
        ```
        {
            name: str, # 商品名
            date: str, # 日付
            call_put: str, # コール/プット
            institutional_investors: str, # 投資主体の区分
            long_deal_volume: int32, # 買い方（ロング）の枚数
            long_deal_amount: int32, # 買い方（ロング）の契約金額
            short_deal_volume: int32, # 売り方（ショート）の枚数
            short_deal_amount: int32, # 売り方（ショート）の契約金額
            long_open_interest_balance_volume: int32, # 買い方（ロング）の未決済建玉の枚数
            long_open_interest_balance_amount: int32, # 買い方（ロング）の未決済建玉の契約金額
            short_open_interest_balance_volume: int32, # 売り方（ショート）の未決済建玉の枚数
            short_open_interest_balance_amount: int32 # 売り方（ショート）の未決済建玉の契約金額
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
            "dataset": "TaiwanOptionInstitutionalInvestorsAfterHours",
            "start_date": "2021-10-12",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df)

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
                dataset="TaiwanOptionInstitutionalInvestorsAfterHours",
                start_date= "2021-10-12"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | option_id   | date       | call_put   | institutional_investors   |   long_deal_volume |   long_deal_amount |   short_deal_volume |   short_deal_amount |
        |---:|:------------|:-----------|:-----------|:--------------------------|-------------------:|-------------------:|--------------------:|--------------------:|
        |  0 | TXO         | 2021-10-12 | CALL       | 自營商                    |              14018 |              45608 |               14478 |               48062 |
        |  1 | TXO         | 2021-10-12 | CALL       | 投信                      |                  0 |                  0 |                   0 |                   0 |
        |  2 | TXO         | 2021-10-12 | CALL       | 外資                      |              16060 |              78585 |               14961 |               68018 |
        |  3 | TXO         | 2021-10-12 | PUT        | 自營商                    |              12802 |              50821 |               15570 |               66005 |
        |  4 | TXO         | 2021-10-12 | PUT        | 投信                      |                  0 |                  0 |                   0 |                   0 |
    === "Schema"
        ```
        {
            name: str, # 商品名
            date: str, # 日付
            call_put: str, # コール/プット
            institutional_investors: str, # 投資主体の区分
            long_deal_volume: int32, # 買い方（ロング）の枚数
            long_deal_amount: int32, # 買い方（ロング）の契約金額
            short_deal_volume: int32, # 売り方（ショート）の枚数
            short_deal_amount: int32 # 売り方（ショート）の契約金額
        }
        ```

----------------------------------
#### 先物 業者別の日次取引 TaiwanFuturesDealerTradingVolumeDaily

- データ期間：2021-04-01 ~ now
- データ更新時刻 **月〜金曜 19:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesDealerTradingVolumeDaily の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesDealerTradingVolumeDaily)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_dealer_trading_volume_daily(
            futures_id='TX',
            start_date='2020-07-01',
            end_date='2020-07-12',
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
            "dataset": "TaiwanFuturesDealerTradingVolumeDaily",
            "data_id": "TX",
            "start_date": "2020-07-01",
            "end_date": "2020-10-02",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        print(df.head())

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
                dataset="TaiwanFuturesDealerTradingVolumeDaily",
                data_id="TX",
                start_date="2020-07-01",
                end_date="2020-10-02"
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
        df = api.taiwan_futures_dealer_trading_volume_daily(
            futures_id_list=['TXF', 'MXF', 'EXF'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```


!!! output
    === "DataFrame"
        |    | date       | dealer_code   | dealer_name          | futures_id   |   volume | is_after_hour   |
        |---:|:-----------|:--------------|:---------------------|:-------------|---------:|:----------------|
        |  0 | 2020-07-01 | B224999       | 中國信託商業銀行自營 | TX           |     1500 | False           |
        |  1 | 2020-07-01 | F001000       | 國泰期貨             | TX           |     1789 | False           |
        |  2 | 2020-07-01 | F002000       | 永豐期貨             | TX           |     9664 | False           |
        |  3 | 2020-07-01 | F002999       | 永豐期貨自營         | TX           |        0 | False           |
        |  4 | 2020-07-01 | F004000       | 凱基期貨             | TX           |    43882 | False           |
    === "Schema"
        ```
        {
            date: str, # 日付
            dealer_code: str, # 先物業者コード
            dealer_name: str, # 先物業者名
            futures_id: str, # 先物コード
            volume: int32, # 出来高
            is_after_hour: int32 # 夜間取引
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_dealer_trading_volume_daily(
            start_date='2021-07-01'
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
            "dataset": "TaiwanFuturesDealerTradingVolumeDaily",
            "start_date": "2020-07-01",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        df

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
                dataset="TaiwanFuturesDealerTradingVolumeDaily",
                start_date="2020-07-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | date       | dealer_code   | dealer_name   | futures_id   |   volume | is_after_hour   |
        |---:|:-----------|:--------------|:--------------|:-------------|---------:|:----------------|
        |  0 | 2021-07-01 | F021000       | 元大期貨      | BRF          |        0 | True            |
        |  1 | 2021-07-01 | F004000       | 凱基期貨      | BRF          |        0 | True            |
        |  2 | 2021-07-01 | F020000       | 群益期貨      | BRF          |        0 | True            |
        |  3 | 2021-07-01 | F002000       | 永豐期貨      | BRF          |        0 | True            |
        |  4 | 2021-07-01 | F008000       | 統一期貨      | BRF          |        1 | True            |
    === "Schema"
        ```
        {
            date: str, # 日付
            dealer_code: str, # 先物業者コード
            dealer_name: str, # 先物業者名
            futures_id: str, # 先物コード
            volume: int32, # 出来高
            is_after_hour: int32 # 夜間取引
        }
        ```

----------------------------------
#### オプション 業者別の日次取引 TaiwanOptionDealerTradingVolumeDaily

- データ期間：2021-04-01 ~ now
- データ更新時刻 **月〜金曜 18:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanOptionDealerTradingVolumeDaily の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionDealerTradingVolumeDaily)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_dealer_trading_volume_daily(
            option_id='TXO',
            start_date='2020-07-01',
            end_date='2020-07-12',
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
            "dataset": "TaiwanOptionDealerTradingVolumeDaily",
            "data_id": "TXO",
            "start_date": "2020-07-01",
            "end_date": "2020-10-02",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        df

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
                dataset="TaiwanOptionDealerTradingVolumeDaily",
                data_id="TXO",
                start_date="2020-07-01",
                end_date="2020-10-02"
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
        df = api.taiwan_option_dealer_trading_volume_daily(
            option_id_list=['TXO', 'TEO'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | date       | dealer_code   | dealer_name          | option_id   |   volume | is_after_hour   |
        |---:|:-----------|:--------------|:---------------------|:------------|---------:|:----------------|
        |  0 | 2020-07-01 | B224999       | 中國信託商業銀行自營 | TXO         |    13390 | False           |
        |  1 | 2020-07-01 | F001000       | 國泰期貨             | TXO         |    17478 | False           |
        |  2 | 2020-07-01 | F002000       | 永豐期貨             | TXO         |    75395 | False           |
        |  3 | 2020-07-01 | F002999       | 永豐期貨自營         | TXO         |       98 | False           |
        |  4 | 2020-07-01 | F004000       | 凱基期貨             | TXO         |   159164 | False           |
    === "Schema"
        ```
        {
            date: str, # 日付
            dealer_code: str, # 先物業者コード
            dealer_name: str, # 先物業者名
            option_id: str, # オプションコード
            volume: int32, # 出来高
            is_after_hour: int32 # 夜間取引
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_dealer_trading_volume_daily(
            start_date='2021-07-01'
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
            "dataset": "TaiwanOptionDealerTradingVolumeDaily",
            "start_date": "2021-07-01",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        df = pd.DataFrame(data["data"])
        df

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
                dataset="TaiwanOptionDealerTradingVolumeDaily",
                start_date="2021-07-01"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       | dealer_code   | dealer_name      | option_id   |   volume | is_after_hour   |
        |---:|:-----------|:--------------|:-----------------|:------------|---------:|:----------------|
        |  0 | 2021-07-01 | F021000       | 元大期貨         | ETC         |        1 | False           |
        |  1 | 2021-07-01 | F034999       | 澳帝華期貨自營   | ETC         |       42 | False           |
        |  2 | 2021-07-01 | F004000       | 凱基期貨         | ETC         |        0 | False           |
        |  3 | 2021-07-01 | S890999       | 法銀巴黎證券自營 | ETC         |       83 | False           |
        |  4 | 2021-07-01 | F002000       | 永豐期貨         | ETC         |        0 | False           |
    === "Schema"
        ```
        {
            date: str, # 日付
            dealer_code: str, # 先物業者コード
            dealer_name: str, # 先物業者名
            option_id: str, # オプションコード
            volume: int32, # 出来高
            is_after_hour: int32 # 夜間取引
        }
        ```

#### 先物 大口投資家の建玉 TaiwanFuturesOpenInterestLargeTraders（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：1998-07-01 ~ now
- データ更新時刻 **月〜金曜 16:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesOpenInterestLargeTraders の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesOpenInterestLargeTraders)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_open_interest_large_traders(
            futures_id='TJF',
            start_date='2024-09-01',
            end_date='2024-09-02',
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
            "dataset": "TaiwanFuturesOpenInterestLargeTraders",
            "data_id":"TJF",
            "start_date": "2024-09-01",
            "end_date": "2024-09-02",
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
                dataset="TaiwanFuturesOpenInterestLargeTraders",
                data_id="TJF",
                start_date= "2024-09-01",
                end_date= "2024-09-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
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
        df = api.taiwan_futures_open_interest_large_traders(
            futures_id_list=['TXF', 'MXF', 'EXF'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | name       | contract_type   |   buy_top5_trader_open_interest |   buy_top5_trader_open_interest_per |   buy_top10_trader_open_interest |   buy_top10_trader_open_interest_per |   sell_top5_trader_open_interest |   sell_top5_trader_open_interest_per |   sell_top10_trader_open_interest |   sell_top10_trader_open_interest_per |   market_open_interest |   buy_top5_specific_open_interest | buy_top5_specific_open_interest_per   |    buy_top10_specific_open_interest | buy_top10_specific_open_interest_per   |   sell_top5_specific_open_interest | sell_top5_specific_open_interest_per   |   sell_top10_specific_open_interest | sell_top10_specific_open_interest_per   |   date | futures_id   |
        |---:|:-----------|:-------------|----------------:|-------:|------:|------:|--------:|---------:|-------------:|---------:|-------------------:|----------------:|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|
        |  0 | 東證期貨 | 202409  | 93 |   74.4 |  113 |  90.4 |    102 |     81.6 |  118 |   94.4 |  125 |  16 | 12.8     | 16 | 12.8 | 14 | 11.2 | 14 | 11.2 | 2024-09-02 | TJF |
        |  1 |  東證期貨 | 202409  | 133 |   62.7 |  170 |  80.2 |  172 |     81.1 |  194 |   91.5 |  212 |  16 | 7.5     | 16 | 7.5 | 42 | 19.8 | 42 | 19.5 | 2024-09-02 | TJF |
    === "Schema"
        ```
        {
            name: str, # 商品名
            contract_type: str, # 限月
            buy_top5_trader_open_interest: int32, # 買い方上位 5 者の建玉合計
            buy_top5_trader_open_interest_per: float32, # 買い方上位 5 者の建玉合計の比率
            buy_top10_trader_open_interest: int32, # 買い方上位 10 者の建玉合計
            buy_top10_trader_open_interest_per: float32, # 買い方上位 10 者の建玉合計の比率
            sell_top5_trader_open_interest: int32, # 売り方上位 5 者の建玉合計
            sell_top5_trader_open_interest_per: float32, # 売り方上位 5 者の建玉合計の比率
            sell_top10_trader_open_interest: int32, # 売り方上位 10 者の建玉合計
            sell_top10_trader_open_interest_per: float32, # 売り方上位 10 者の建玉合計の比率
            market_open_interest: int32, # 市場全体の未決済建玉数
            buy_top5_specific_open_interest: int32, # 買い方上位 5 特定機関投資家の建玉合計
            buy_top5_specific_open_interest_per: float32, # 買い方上位 5 特定機関投資家の建玉合計の比率
            buy_top10_specific_open_interest: int32, # 買い方上位 10 特定機関投資家の建玉合計
            buy_top10_specific_open_interest_per: float32, # 買い方上位 10 特定機関投資家の建玉合計の比率
            sell_top5_specific_open_interest: int32, # 売り方上位 5 特定機関投資家の建玉合計
            sell_top5_specific_open_interest_per: float32, # 売り方上位 5 特定機関投資家の建玉合計の比率
            sell_top10_specific_open_interest: int32, # 売り方上位 10 特定機関投資家の建玉合計
            sell_top10_specific_open_interest_per: float32, # 売り方上位 10 特定機関投資家の建玉合計の比率
            date: str, # 日付
            futures_id: str # 先物コード
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_open_interest_large_traders(
            start_date='2024-09-02'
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
            "dataset": "TaiwanFuturesOpenInterestLargeTraders",
            "start_date": "2024-09-02",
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
                dataset="TaiwanFuturesOpenInterestLargeTraders",
                start_date= "2024-09-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)

        ```
!!! output
    === "DataFrame"
        |    | name       | contract_type   |   buy_top5_trader_open_interest |   buy_top5_trader_open_interest_per |   buy_top10_trader_open_interest |   buy_top10_trader_open_interest_per |   sell_top5_trader_open_interest |   sell_top5_trader_open_interest_per |   sell_top10_trader_open_interest |   sell_top10_trader_open_interest_per |   market_open_interest |   buy_top5_specific_open_interest | buy_top5_specific_open_interest_per   |    buy_top10_specific_open_interest | buy_top10_specific_open_interest_per   |   sell_top5_specific_open_interest | sell_top5_specific_open_interest_per   |   sell_top10_specific_open_interest | sell_top10_specific_open_interest_per   |   date | futures_id   |
        |---:|:-----------|:-------------|----------------:|-------:|------:|------:|--------:|---------:|-------------:|---------:|-------------------:|----------------:|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|
        |  0 |  布蘭特原油期貨  | 202411  | 40  | 100 |  40 | 100 | 40 | 100 |  40 | 100 | 40 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | BRF |
        |  1 |  布蘭特原油期貨  | all  | 155  | 96.9 |  160 | 100 | 160 | 100 |  160 | 100 | 160 |  0 | 0  | 0 | 0 | 120 | 75 | 120 | 75 | 2024-09-02 | BRF |
        |  2 |  臺灣生技期貨  | 202409  | 15  | 78.9 |  19 | 100 | 19 | 100 |  19 | 100 | 19 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | BTF |
        |  3 |  臺灣生技期貨  | all  | 16  | 80 |  20 | 100 | 20 | 100 |  20 | 100 | 20 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | BTF |
        |  4 |  南亞期貨  | 202409  | 231  | 30.3 |  332 | 43.6 | 512 | 67.2 |  655 | 86 | 762 |  127 | 16.7  | 127 | 16.7 | 438 | 57.5 | 532 | 69.8 | 2024-09-02 | CA |
    === "Schema"
        ```
        {
            name: str, # 商品名
            contract_type: str, # 限月
            buy_top5_trader_open_interest: int32, # 買い方上位 5 者の建玉合計
            buy_top5_trader_open_interest_per: float32, # 買い方上位 5 者の建玉合計の比率
            buy_top10_trader_open_interest: int32, # 買い方上位 10 者の建玉合計
            buy_top10_trader_open_interest_per: float32, # 買い方上位 10 者の建玉合計の比率
            sell_top5_trader_open_interest: int32, # 売り方上位 5 者の建玉合計
            sell_top5_trader_open_interest_per: float32, # 売り方上位 5 者の建玉合計の比率
            sell_top10_trader_open_interest: int32, # 売り方上位 10 者の建玉合計
            sell_top10_trader_open_interest_per: float32, # 売り方上位 10 者の建玉合計の比率
            market_open_interest: int32, # 市場全体の未決済建玉数
            buy_top5_specific_open_interest: int32, # 買い方上位 5 特定機関投資家の建玉合計
            buy_top5_specific_open_interest_per: float32, # 買い方上位 5 特定機関投資家の建玉合計の比率
            buy_top10_specific_open_interest: int32, # 買い方上位 10 特定機関投資家の建玉合計
            buy_top10_specific_open_interest_per: float32, # 買い方上位 10 特定機関投資家の建玉合計の比率
            sell_top5_specific_open_interest: int32, # 売り方上位 5 特定機関投資家の建玉合計
            sell_top5_specific_open_interest_per: float32, # 売り方上位 5 特定機関投資家の建玉合計の比率
            sell_top10_specific_open_interest: int32, # 売り方上位 10 特定機関投資家の建玉合計
            sell_top10_specific_open_interest_per: float32, # 売り方上位 10 特定機関投資家の建玉合計の比率
            date: str, # 日付
            futures_id: str # 先物コード
        }
        ```

----------------------------------

#### オプション 大口投資家の建玉 TaiwanOptionOpenInterestLargeTraders（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：1998-07-01 ~ now
- データ更新時刻 **月〜金曜 16:30（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanOptionOpenInterestLargeTraders の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionOpenInterestLargeTraders)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_open_interest_large_traders(
            futures_id='CA',
            start_date='2024-09-01',
            end_date='2024-09-02',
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
            "dataset": "TaiwanOptionOpenInterestLargeTraders",
            "data_id":"CA",
            "start_date": "2024-09-01",
            "end_date": "2024-09-02",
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
                dataset="TaiwanOptionOpenInterestLargeTraders",
                data_id="CA",
                start_date= "2024-09-01",
                end_date= "2024-09-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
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
        df = api.taiwan_option_open_interest_large_traders(
            option_id_list=['TXO', 'TEO'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | contract_type   |   buy_top5_trader_open_interest |   buy_top5_trader_open_interest_per |   buy_top10_trader_open_interest |   buy_top10_trader_open_interest_per |   sell_top5_trader_open_interest |   sell_top5_trader_open_interest_per |   sell_top10_trader_open_interest |   sell_top10_trader_open_interest_per |   market_open_interest |   buy_top5_specific_open_interest | buy_top5_specific_open_interest_per   |    buy_top10_specific_open_interest | buy_top10_specific_open_interest_per   |   sell_top5_specific_open_interest | sell_top5_specific_open_interest_per   |   sell_top10_specific_open_interest | sell_top10_specific_open_interest_per   |   date | put_call | name   | option_id |
        |---:|:-----------|:-------------|----------------:|-------:|------:|------:|--------:|---------:|-------------:|---------:|-------------------:|----------------:|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|
        |  0 | 202409  | 0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | call  | 南亞 | CA |
        |  1 | all  | 0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | call  | 南亞 | CA |
        |  2 | 202409  |  0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | put  | 南亞 | CA |
        |  3 | all  | 0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | put  | 南亞 | CA |
    === "Schema"
        ```
        {
            contract_type: str, # 限月
            buy_top5_trader_open_interest: int32, # 買い方上位 5 者の建玉合計
            buy_top5_trader_open_interest_per: float32, # 買い方上位 5 者の建玉合計の比率
            buy_top10_trader_open_interest: int32, # 買い方上位 10 者の建玉合計
            buy_top10_trader_open_interest_per: float32, # 買い方上位 10 者の建玉合計の比率
            sell_top5_trader_open_interest: int32, # 売り方上位 5 者の建玉合計
            sell_top5_trader_open_interest_per: float32, # 売り方上位 5 者の建玉合計の比率
            sell_top10_trader_open_interest: int32, # 売り方上位 10 者の建玉合計
            sell_top10_trader_open_interest_per: float32, # 売り方上位 10 者の建玉合計の比率
            market_open_interest: int32, # 市場全体の未決済建玉数
            buy_top5_specific_open_interest: int32, # 買い方上位 5 特定機関投資家の建玉合計
            buy_top5_specific_open_interest_per: float32, # 買い方上位 5 特定機関投資家の建玉合計の比率
            buy_top10_specific_open_interest: int32, # 買い方上位 10 特定機関投資家の建玉合計
            buy_top10_specific_open_interest_per: float32, # 買い方上位 10 特定機関投資家の建玉合計の比率
            sell_top5_specific_open_interest: int32, # 売り方上位 5 特定機関投資家の建玉合計
            sell_top5_specific_open_interest_per: float32, # 売り方上位 5 特定機関投資家の建玉合計の比率
            sell_top10_specific_open_interest: int32, # 売り方上位 10 特定機関投資家の建玉合計
            sell_top10_specific_open_interest_per: float32, # 売り方上位 10 特定機関投資家の建玉合計の比率
            date: str, # 日付
            put_call: str, # コール／プット
            name: str, # 商品名
            option_id: str # オプションコード
        }
        ```

#### 特定日の全データを一括取得（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_option_open_interest_large_traders(
            start_date='2024-09-02'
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
            "dataset": "TaiwanOptionOpenInterestLargeTraders",
            "start_date": "2024-09-02",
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
                dataset="TaiwanOptionOpenInterestLargeTraders",
                start_date= "2024-09-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('rbind',data$data) %>%data.table
        head(df)

        ```
!!! output
    === "DataFrame"
        |    | contract_type   |   buy_top5_trader_open_interest |   buy_top5_trader_open_interest_per |   buy_top10_trader_open_interest |   buy_top10_trader_open_interest_per |   sell_top5_trader_open_interest |   sell_top5_trader_open_interest_per |   sell_top10_trader_open_interest |   sell_top10_trader_open_interest_per |   market_open_interest |   buy_top5_specific_open_interest | buy_top5_specific_open_interest_per   |    buy_top10_specific_open_interest | buy_top10_specific_open_interest_per   |   sell_top5_specific_open_interest | sell_top5_specific_open_interest_per   |   sell_top10_specific_open_interest | sell_top10_specific_open_interest_per   |   date | put_call | name   | option_id |
        |---:|:-----------|:-------------|----------------:|-------:|------:|------:|--------:|---------:|-------------:|---------:|-------------------:|----------------:|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|:------------------|
        |  0 | 202409  | 0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | call  | 南亞 | CA |
        |  1 | all  | 0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | call  | 南亞 | CA |
        |  2 | 202409  |  0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | put  | 南亞 | CA |
        |  3 | all  | 0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | put  | 南亞 | CA |
        |  4 | 202409  | 0  | 0 |  0 | 0 | 0 | 0 |  0 | 0 | 0 |  0 | 0  | 0 | 0 | 0 | 0 | 0 | 0 | 2024-09-02 | call  | 中鋼 | CB |
    === "Schema"
        ```
        {
            contract_type: str, # 限月
            buy_top5_trader_open_interest: int32, # 買い方上位 5 者の建玉合計
            buy_top5_trader_open_interest_per: float32, # 買い方上位 5 者の建玉合計の比率
            buy_top10_trader_open_interest: int32, # 買い方上位 10 者の建玉合計
            buy_top10_trader_open_interest_per: float32, # 買い方上位 10 者の建玉合計の比率
            sell_top5_trader_open_interest: int32, # 売り方上位 5 者の建玉合計
            sell_top5_trader_open_interest_per: float32, # 売り方上位 5 者の建玉合計の比率
            sell_top10_trader_open_interest: int32, # 売り方上位 10 者の建玉合計
            sell_top10_trader_open_interest_per: float32, # 売り方上位 10 者の建玉合計の比率
            market_open_interest: int32, # 市場全体の未決済建玉数
            buy_top5_specific_open_interest: int32, # 買い方上位 5 特定機関投資家の建玉合計
            buy_top5_specific_open_interest_per: float32, # 買い方上位 5 特定機関投資家の建玉合計の比率
            buy_top10_specific_open_interest: int32, # 買い方上位 10 特定機関投資家の建玉合計
            buy_top10_specific_open_interest_per: float32, # 買い方上位 10 特定機関投資家の建玉合計の比率
            sell_top5_specific_open_interest: int32, # 売り方上位 5 特定機関投資家の建玉合計
            sell_top5_specific_open_interest_per: float32, # 売り方上位 5 特定機関投資家の建玉合計の比率
            sell_top10_specific_open_interest: int32, # 売り方上位 10 特定機関投資家の建玉合計
            sell_top10_specific_open_interest_per: float32, # 売り方上位 10 特定機関投資家の建玉合計の比率
            date: str, # 日付
            put_call: str, # コール／プット
            name: str, # 商品名
            option_id: str # オプションコード
        }
        ```

----------------------------------
#### 先物スプレッド 相場表 TaiwanFuturesSpreadTrading（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2007-10-08 ~ now
- データ更新時刻 **月〜金曜 每3小時（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesSpreadTrading の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesSpreadTrading)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesSpreadTrading",
            "data_id": "TX",
            "start_date": "2024-01-01",
            "end_date": "2024-12-31",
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
                dataset="TaiwanFuturesSpreadTrading",
                data_id="TX",
                start_date= "2024-01-01",
                end_date= "2024-12-31"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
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
        df = api.taiwan_futures_spread_trading(
            futures_id_list=['TXF', 'MXF', 'EXF'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | date       | futures_id | contract_date   | open  | max   | min   | close | best_bid | best_ask | historical_max | historical_min | spread_to_spread_volume | spread_to_single_volume | trading_session |
        |---:|:-----------|:-----------|:----------------|:------|:------|:------|:------|:---------|:---------|:---------------|:---------------|:------------------------|:------------------------|:----------------|
        |  0 | 2024-01-02 | TX         | 202401/202402   | -85.0 | -72.0 | -98.0 | -78.0 | -80.0    | -77.0    | 565.0          | -418.0         | 1234.0                  | 567.0                   | position        |
        |  1 | 2024-01-02 | TX         | 202401/202403   | -90.0 | -80.0 | -105.0| -85.0 | -88.0    | -82.0    | 600.0          | -450.0         | 234.0                   | 123.0                   | position        |
    === "Schema"
        ```
        {
            date: str, # 日付
            futures_id: str, # 先物コード
            contract_date: str, # 限月
            open: float64, # 始値
            max: float64, # 高値
            min: float64, # 安値
            close: float64, # 終値
            best_bid: float64, # 最良買い気配
            best_ask: float64, # 最良売り気配
            historical_max: float64, # 上場来高値
            historical_min: float64, # 上場来安値
            spread_to_spread_volume: float64, # スプレッド対スプレッドの出来高
            spread_to_single_volume: float64, # スプレッド対単一限月の出来高
            trading_session: str # 取引時間帯
        }
        ```

----------------------------------
#### 先物 最終決済価格 TaiwanFuturesFinalSettlementPrice（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：1998-09-17 ~ now
- データ更新時刻 **月〜金曜 每3小時（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanFuturesFinalSettlementPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesFinalSettlementPrice)

??? note "先物の種類 `futures_type` と種類別のデータ期間"
    - `index`：株価指数先物（例：TX）
    - `stock`：株式先物。2010-01 から（最初の限月は 2010-02）
    - `commodity`：商品先物
    - `fx`：為替先物。RHF、RTF は 2015-08-19 から、XEF、XJF は 2016-12-21 から、XBF、XAF は 2018-03-21 から
    - `interest_rate`：金利先物。CPF（30 日物コマーシャルペーパー金利先物）2003-01-16 ~ 2013-06-19、GBF（10 年物国債先物）2004-03-10 ~ 2019-09-11

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesFinalSettlementPrice",
            "data_id": "TX",
            "start_date": "2024-01-01",
            "end_date": "2024-12-31",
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
                dataset="TaiwanFuturesFinalSettlementPrice",
                data_id="TX",
                start_date= "2024-01-01",
                end_date= "2024-12-31"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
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
        df = api.taiwan_futures_final_settlement_price(
            futures_id_list=['TXF', 'MXF', 'EXF'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | date       | contract_month | futures_type | futures_id | futures_name | settlement_price | underlying_code | notional_value |
        |---:|:-----------|:---------------|:-------------|:-----------|:-------------|:-----------------|:----------------|:---------------|
        |  0 | 2024-01-17 | 202401         | index        | TX         | 臺股期貨     | 17881.0          |                 | 0.0            |
        |  1 | 2024-02-21 | 202402         | index        | TX         | 臺股期貨     | 18658.0          |                 | 0.0            |
        |  2 | 2024-03-20 | 202403         | index        | TX         | 臺股期貨     | 20199.0          |                 | 0.0            |
    === "Schema"
        ```
        {
            date: str, # 満期日
            contract_month: str, # 限月
            futures_type: str, # 先物の種類 (index/stock/commodity/fx/interest_rate)
            futures_id: str, # 先物コード
            futures_name: str, # 先物名
            settlement_price: float64, # 最終決済価格
            underlying_code: str, # 原資産の証券コード
            notional_value: float64 # 契約上の原資産の価値
        }
        ```

----------------------------------

#### オプション 最終決済価格 TaiwanOptionFinalSettlementPrice（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2001-01-01 ~ now
- データ更新時刻 **月〜金曜 每3小時（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanOptionFinalSettlementPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionFinalSettlementPrice)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanOptionFinalSettlementPrice",
            "data_id": "TXO",
            "start_date": "2024-01-01",
            "end_date": "2024-12-31",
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
                dataset="TaiwanOptionFinalSettlementPrice",
                data_id="TXO",
                start_date= "2024-01-01",
                end_date= "2024-12-31"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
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
        df = api.taiwan_option_final_settlement_price(
            option_id_list=['TXO', 'TEO'],
            start_date='2024-01-01',
            end_date='2024-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | date       | contract_month | option_type | option_id | option_name      | settlement_price | underlying_code | notional_value |
        |---:|:-----------|:---------------|:------------|:----------|:-----------------|:-----------------|:----------------|:---------------|
        |  0 | 2024-01-17 | 202401         | index       | TXO       | 臺指選擇權       | 17881.0          |                 | 0.0            |
        |  1 | 2024-02-21 | 202402         | index       | TXO       | 臺指選擇權       | 18658.0          |                 | 0.0            |
        |  2 | 2024-03-20 | 202403         | index       | TXO       | 臺指選擇權       | 20199.0          |                 | 0.0            |
    === "Schema"
        ```
        {
            date: str, # 満期日
            contract_month: str, # 限月
            option_type: str, # オプションの種類 (index/stock)
            option_id: str, # オプションコード
            option_name: str, # オプション名
            settlement_price: float64, # 最終決済価格
            underlying_code: str, # 原資産の証券コード
            notional_value: float64 # 契約上の原資産の価値
        }
        ```

----------------------------------
#### 台湾加権指数オプション ボラティリティ指数 TaiwanOptionVix（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- データ期間：2026-03-01 ~ now
- データ更新時刻 **月〜土曜 18:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- データメンテナンス記録：[TaiwanOptionVix の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionVix)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_option_vix(
            start_date='2026-06-01',
            end_date='2026-06-02',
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
            "dataset": "TaiwanOptionVix",
            "start_date": "2026-06-01",
            "end_date": "2026-06-02",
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
                dataset="TaiwanOptionVix",
                start_date= "2026-06-01",
                end_date= "2026-06-02"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date       | time     | vix   |
        |---:|:-----------|:---------|:------|
        |  0 | 2026-06-01 | 09:00:00 | 37.12 |
        |  1 | 2026-06-01 | 12:07:45 | 36.05 |
        |  2 | 2026-06-01 | 12:08:00 | 36.04 |
    === "Schema"
        ```
        {
            date: str, # 日付
            time: str, # 時刻
            vix: float64 # ボラティリティ指数
        }
        ```

----------------------------------
#### 先物 大口取引（ブロックトレード）売買日報 TaiwanFuturesBlockTradingDailyReport（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- 先物の大口取引について、各先物業者の限月・価格ごとの買付枚数と売付枚数を提供します
- データ期間：2026-12-24 ~ now
- 1 回のリクエストで 1 日分のデータを返します。`start_date` のみを指定し、`end_date` は不要です
- `data_id` は先物コード（例：`TX`）で、省略できます。省略すると当日の全商品を返します

??? note "データを読む際の注意事項"
    - 各行は「1 社の先物業者の、1 つの限月・1 つの価格」の合計であり、約定ごとのデータではありません。同じ価格に複数の買い手または売り手がいる場合、誰と誰の約定かはわかりません。
    - `dealer_code` の末尾が `999` で、`dealer_name` に「自營」が付くものは先物業者の自己勘定です。それ以外は先物業者自身のポジションとはみなせません。
    - 大口取引がなかった日にはデータがありません。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_futures_block_trading_daily_report(
            futures_id='TX', # 省略可。省略すると当日の全商品を返します
            date='2026-12-24',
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
            "dataset": "TaiwanFuturesBlockTradingDailyReport",
            "data_id": "TX", # 省略可。省略すると当日の全商品を返します
            "start_date": "2026-12-24",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesBlockTradingDailyReport",
                data_id="TX", # 省略可。省略すると当日の全商品を返します
                start_date="2026-12-24"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = do.call('rbind', lapply(data$data, as.data.frame))
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date | futures_id | contract_date | price | dealer_code | dealer_name | buy | sell | trading_session |
        |---:|:---|:---|:---|---:|:---|:---|---:|---:|:---|
        |  0 | 2026-12-24 | TX | 202701 | 38200 | F002000 | 永豐期貨 | 0 | 1 | position |
        |  1 | 2026-12-24 | TX | 202701 | 38200 | F034999 | 澳帝華期貨自營 | 1 | 0 | position |
    === "Schema"
        ```
        {
            date: str, # 取引日
            futures_id: str, # 先物コード。例：TX
            contract_date: str, # 限月。例：202701
            price: float64, # 約定価格
            dealer_code: str, # 先物業者コード、7 桁。例：F002000
            dealer_name: str, # 先物業者名
            buy: int64, # 買付枚数
            sell: int64, # 売付枚数
            trading_session: str # 取引時間帯。position は通常取引、after_market は夜間取引
        }
        ```
    === "フィールド説明"
        | 欄位 | 型別 | 說明 |
        |:---|:---|:---|
        | `date` | str | 交易日期 |
        | `futures_id` | str | 期貨代碼，如 TX |
        | `contract_date` | str | 契約月份，如 202701 |
        | `price` | float64 | 成交價 |
        | `dealer_code` | str | 期貨商代號，7 碼，如 F002000 |
        | `dealer_name` | str | 期貨商名稱 |
        | `buy` | int64 | 買進口數 |
        | `sell` | int64 | 賣出口數 |
        | `trading_session` | str | 交易時段，`position` 一般時段、`after_market` 盤後時段 |

----------------------------------
#### オプション 大口取引（ブロックトレード）売買日報 TaiwanOptionBlockTradingDailyReport（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- オプションの大口取引について、各先物業者の銘柄・価格ごとの買付枚数と売付枚数を提供します
- データ期間：2026-12-24 ~ now
- 1 回のリクエストで 1 日分のデータを返します。`start_date` のみを指定し、`end_date` は不要です
- `data_id` はオプションコード（例：`TXO`）で、省略できます。省略すると当日の全商品を返します

??? note "データを読む際の注意事項"
    - 各行は「1 社の先物業者の、1 つの限月・1 つの価格」の合計であり、約定ごとのデータではありません。同じ価格に複数の買い手または売り手がいる場合、誰と誰の約定かはわかりません。
    - `dealer_code` の末尾が `999` で、`dealer_name` に「自營」が付くものは先物業者の自己勘定です。それ以外は先物業者自身のポジションとはみなせません。
    - 大口取引がなかった日にはデータがありません。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_option_block_trading_daily_report(
            option_id='TXO', # 省略可。省略すると当日の全商品を返します
            date='2026-12-24',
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
            "dataset": "TaiwanOptionBlockTradingDailyReport",
            "data_id": "TXO", # 省略可。省略すると当日の全商品を返します
            "start_date": "2026-12-24",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanOptionBlockTradingDailyReport",
                data_id="TXO", # 省略可。省略すると当日の全商品を返します
                start_date="2026-12-24"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = do.call('rbind', lapply(data$data, as.data.frame))
        head(df)

        ```

!!! output
    === "DataFrame"
        |    | date | option_id | contract_date | strike_price | call_put | price | dealer_code | dealer_name | buy | sell | trading_session |
        |---:|:---|:---|:---|---:|:---|---:|:---|:---|---:|---:|:---|
        |  0 | 2026-12-24 | TXO | 202701 | 39300 | call | 965 | F002000 | 永豐期貨 | 433 | 0 | position |
        |  1 | 2026-12-24 | TXO | 202701 | 39500 | call | 885 | F002000 | 永豐期貨 | 0 | 436 | position |
        |  2 | 2026-12-24 | TXO | 202701 | 39300 | call | 965 | F034999 | 澳帝華期貨自營 | 0 | 433 | position |
        |  3 | 2026-12-24 | TXO | 202701 | 39500 | call | 885 | F034999 | 澳帝華期貨自營 | 436 | 0 | position |
    === "Schema"
        ```
        {
            date: str, # 取引日
            option_id: str, # オプションコード。例：TXO
            contract_date: str, # 限月。例：202701
            strike_price: float64, # 権利行使価格
            call_put: str, # コール／プット。call はコール、put はプット
            price: float64, # 約定価格
            dealer_code: str, # 先物業者コード、7 桁。例：F002000
            dealer_name: str, # 先物業者名
            buy: int64, # 買付枚数
            sell: int64, # 売付枚数
            trading_session: str # 取引時間帯。position は通常取引、after_market は夜間取引
        }
        ```
    === "フィールド説明"
        | 欄位 | 型別 | 說明 |
        |:---|:---|:---|
        | `date` | str | 交易日期 |
        | `option_id` | str | 選擇權代碼，如 TXO |
        | `contract_date` | str | 契約月份，如 202701 |
        | `strike_price` | float64 | 履約價 |
        | `call_put` | str | 買賣權，`call` 買權、`put` 賣權 |
        | `price` | float64 | 成交價 |
        | `dealer_code` | str | 期貨商代號，7 碼，如 F002000 |
        | `dealer_name` | str | 期貨商名稱 |
        | `buy` | int64 | 買進口數 |
        | `sell` | int64 | 賣出口數 |
        | `trading_session` | str | 交易時段，`position` 一般時段、`after_market` 盤後時段 |

----------------------------------
#### 先物の原資産価格とベーシス TaiwanFuturesBasis（[Backer／Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）

- 先物の限月ごとに、対応する現物（原資産）の終値、先物の清算値、両者の差であるベーシスとベーシス率を提供します
- ベーシス `basis` = 原資産終値 − 先物の清算値、ベーシス率 `basis_per` = ベーシス ÷ 原資産終値 × 100（%）
- データ期間：1999-01-05 ~ now（商品ごとの開始日は下記を参照）
- データ更新時刻 **月〜金曜 22:00（台湾時間）**。実際の更新時刻は API のデータに準じます
- `data_id` は先物コード（例：`TX`、`CDF`）で、省略できます。省略すると `start_date` 当日の全先物のみを返します
- 価格とベーシスの単位は、指数先物がポイント、株式先物が台湾ドルです

??? note "ベーシスの符号と計算方法"
    - 先物が現物より高い状態（台湾市場でいう「正價差」）では、`basis` は**マイナス**になります。先物が現物より低い状態（「逆價差」）ではプラスになります。
    - 先物の価格には清算値を使用します。満期日は最終決済価格を使用します。
    - 現物は 13:30、先物は 13:45 に取引を終えるため、ベーシスにはこの間の価格変動が含まれます。同じ時点で比較したい場合は、分足データから計算してください。
    - 原資産または先物に価格がない日は、該当する行がありません。

??? note "対象商品と開始日"
    | 先物コード | 原資産 | 原資産コード `underlying_id` | 開始日 |
    |:---|:---|:---|:---|
    | `TX`、`MTX`、`TMF` | 加権指数 | `TAIEX` | 1999-01-05 |
    | `TE`、`ZEF` | 電子類指数 | `Electronic` | 2005-01-03 |
    | `TF`、`ZFF` | 金融保険類指数 | `FinancialInsurance` | 2005-01-03 |
    | `GTF` | TPEx 指数 | `TPEx` | 2007-10-08 |
    | `XIF` | 非金融・非電子類指数 | `NonFinanceNonElectronicsSubIndex` | 2007-10-08 |
    | 株式先物（ETF を含む。例：`CDF`） | 個別株、ETF | 銘柄コード（例：`2330`） | 2010-01-25 |

    - 1 行に複数のコードがある場合、開始日は先頭のコードのものです。その他のコード（例：`MTX`）と個々の株式先物は、それぞれの上場日から始まります。
    - 月次限月と週次限月を含み、日中取引のみを提供します。
    - 対象外：調整後の契約（例：`CD1`）、スプレッドの組み合わせ、夜間取引、海外指数・為替・商品の先物。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_futures_basis(
            futures_id='TX',
            start_date='2026-12-01',
            end_date='2026-12-31',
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
            "dataset": "TaiwanFuturesBasis",
            "data_id": "TX", # 省略可。省略すると start_date 当日の全先物のみを返します
            "start_date": "2026-12-30",
            "end_date": "2026-12-31",
        }
        data = requests.get(url, headers=headers, params=parameter)
        data = data.json()
        data = pd.DataFrame(data['data'])
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        token = "" # ログインのページを参照してキーを取得
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesBasis",
                data_id="TX", # 省略可。省略すると start_date 当日の全先物のみを返します
                start_date="2026-12-30",
                end_date="2026-12-31"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = content(response)
        df = do.call('rbind', lapply(data$data, as.data.frame))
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
        df = api.taiwan_futures_basis(
            futures_id_list=['TX', 'MTX', 'TE'],
            start_date='2026-12-01',
            end_date='2026-12-31',
            use_async=True,
        )
        cost = datetime.datetime.now() - start
        logger.info(cost)
        ```

!!! output
    === "DataFrame"
        |    | date | futures_id | contract_date | underlying_id | underlying_price | settlement_price | basis | basis_per |
        |---:|:---|:---|:---|:---|---:|---:|---:|---:|
        |  0 | 2026-12-30 | TX | 202701 | TAIEX | 39075.91 | 39190 | -114.09 | -0.292 |
        |  1 | 2026-12-30 | TX | 202702 | TAIEX | 39075.91 | 39344 | -268.09 | -0.6861 |
        |  2 | 2026-12-30 | TX | 202703 | TAIEX | 39075.91 | 39457 | -381.09 | -0.9753 |
        |  3 | 2026-12-30 | TX | 202706 | TAIEX | 39075.91 | 39807 | -731.09 | -1.8709 |
        |  4 | 2026-12-30 | TX | 202709 | TAIEX | 39075.91 | 39752 | -676.09 | -1.7302 |
    === "Schema"
        ```
        {
            date: str, # 取引日
            futures_id: str, # 先物コード。例：TX、CDF
            contract_date: str, # 限月。例：202701、202701W1
            underlying_id: str, # 原資産コード。例：TAIEX、2330
            underlying_price: float64, # 原資産終値（現物の当日終値）
            settlement_price: float64, # 清算値。満期日は最終決済価格
            basis: float64, # ベーシス。原資産終値 − 先物の清算値
            basis_per: float64 # ベーシス率（%）。ベーシス ÷ 原資産終値 × 100
        }
        ```
    === "フィールド説明"
        | フィールド | 型 | 説明 |
        |:---|:---|:---|
        | `date` | str | 取引日 |
        | `futures_id` | str | 先物コード。例：TX、CDF |
        | `contract_date` | str | 限月。例：202701、202701W1 |
        | `underlying_id` | str | 原資産コード。例：TAIEX、2330 |
        | `underlying_price` | float64 | 原資産終値（現物の当日終値） |
        | `settlement_price` | float64 | 清算値。満期日は最終決済価格 |
        | `basis` | float64 | ベーシス。原資産終値 − 先物の清算値 |
        | `basis_per` | float64 | ベーシス率（%）。ベーシス ÷ 原資産終値 × 100 |

----------------------------------
