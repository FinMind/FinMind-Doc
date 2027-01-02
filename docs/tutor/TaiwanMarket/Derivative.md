
在台股衍生性商品資料，我們擁有 22 種資料集，如下:

- [期貨、選擇權日成交資訊總覽 TaiwanFutOptDailyInfo](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfutoptdailyinfo)
- [期貨日成交資訊 TaiwanFuturesDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesdaily)
- [期貨分K TaiwanFuturesKBar](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#k-taiwanfutureskbar-sponsor)
- [選擇權日成交資訊 TaiwanOptionDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiondaily)
- [期貨交易明細表 TaiwanFuturesTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturestick-backersponsor)
- [期貨價差每筆成交資料 TaiwanFuturesSpreadTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesspreadtick-sponsor)
- [選擇權交易明細表 TaiwanOptionTick](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiontick-backersponsor)
- [期貨三大法人買賣 TaiwanFuturesInstitutionalInvestors](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesinstitutionalinvestors)
- [選擇權三大法人買賣 TaiwanOptionInstitutionalInvestors](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptioninstitutionalinvestors)
- [期貨夜盤三大法人買賣 TaiwanFuturesInstitutionalInvestorsAfterHours](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesinstitutionalinvestorsafterhours-backersponsor)
- [選擇權夜盤三大法人買賣 TaiwanOptionInstitutionalInvestorsAfterHours](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptioninstitutionalinvestorsafterhours-backersponsor)
- [期貨各券商每日交易 TaiwanFuturesDealerTradingVolumeDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesdealertradingvolumedaily)
- [選擇權各券商每日交易 TaiwanOptionDealerTradingVolumeDaily](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptiondealertradingvolumedaily)
- [期貨大額交易人未沖銷部位 TaiwanFuturesOpenInterestLargeTraders](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesopeninterestlargetraders-backersponsor)
- [選擇權大額交易人未沖銷部位 TaiwanOptionOpenInterestLargeTraders](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionopeninterestlargetraders-backersponsor)
- [期貨價差行情表 TaiwanFuturesSpreadTrading](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesspreadtrading-backersponsor)
- [期貨最後結算價 TaiwanFuturesFinalSettlementPrice](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesfinalsettlementprice-backersponsor)
- [選擇權最後結算價 TaiwanOptionFinalSettlementPrice](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionfinalsettlementprice-backersponsor)
- [臺指選擇權波動率指數 TaiwanOptionVix](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionvix-backersponsor)
- [期貨鉅額交易買賣日報表 TaiwanFuturesBlockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesblocktradingdailyreport-backersponsor)
- [選擇權鉅額交易買賣日報表 TaiwanOptionBlockTradingDailyReport](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanoptionblocktradingdailyreport-backersponsor)
- [期貨標的價與基差 TaiwanFuturesBasis](https://finmind.github.io/tutor/TaiwanMarket/Derivative/#taiwanfuturesbasis-backersponsor)

----------------------------------
#### 期貨、選擇權日成交資訊總覽 TaiwanFutOptDailyInfo

- 資料維護紀錄：[查看 TaiwanFutOptDailyInfo 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFutOptDailyInfo)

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
        token = "" # 參考登入，獲取金鑰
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

        token = "" # 參考登入，獲取金鑰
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
            code: str, # 商品代碼
            type: str, # 種類
            name: str # 商品名稱
        }
        ```

----------------------------------
#### 期貨日成交資訊 TaiwanFuturesDaily

- 資料區間：1998-07-01 ~ now
- 資料更新時間 **星期一至五 16:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesDaily 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesDaily)

??? note "最後最佳買賣價 `best_bid`、`best_ask` 說明"
    - `best_bid`、`best_ask` 為該交易時段（`trading_session`）收盤時最後揭示的最佳買價與最佳賣價。期貨自 1999-04-23 起提供；1999-04-22 以前期交所未提供，值為 `0`。
    - `0` 代表該時段收盤時沒有報價，買方與賣方可能只有一邊有報價。計算買賣價差或中間價前，請先排除任一邊為 `0` 的資料。
    - 價差合約（`contract_date` 含兩個月份，例如 `202004/202005`）的報價是兩個月份的價差，可能是負數，屬正常值；價差也可能剛好為 0，因此價差合約的 `0` 可能是沒有報價，也可能是報價 0。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            futures_id: str, # 期貨代碼
            contract_date: str, # 到期月份
            open: float32, # 開盤價
            max: float32, # 最高價
            min: float32, # 最低價
            close: float32, # 收盤價
            spread: float32, # 漲跌幅
            spread_per: float32, # 漲跌幅比例
            volume: float64, # 成交量
            settlement_price: float32, # 結算價
            open_interest: float64, # 未沖銷契約量
            trading_session: str, # 交易時段
            best_bid: float64, # 最後最佳買價
            best_ask: float64 # 最後最佳賣價
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            futures_id: str, # 期貨代碼
            contract_date: str, # 到期月份
            open: float32, # 開盤價
            max: float32, # 最高價
            min: float32, # 最低價
            close: float32, # 收盤價
            spread: float32, # 漲跌幅
            spread_per: float32, # 漲跌幅比例
            volume: float64, # 成交量
            settlement_price: float32, # 結算價
            open_interest: float64, # 未沖銷契約量
            trading_session: str, # 交易時段
            best_bid: float64, # 最後最佳買價
            best_ask: float64 # 最後最佳賣價
        }
        ```

----------------------------------
#### 期貨分K TaiwanFuturesKBar (只限 [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2011-01-03 ~ now
- 資料更新時間 **星期一至五 16:30**，實際更新時間以 API 資料為主
- 一次只能查詢一天的資料
- 必須帶 data_id（期貨代碼）；如需一次取得當日所有期貨商品，請使用 [一次拿特定日期，所有資料](#taiwanfutureskbar-sponsorpro)
- 可加 `period` 參數取得 5 / 10 / 15 / 30 / 60 分 K，請見 [多週期分 K](#taiwanfutureskbar-period)
- 資料維護紀錄：[查看 TaiwanFuturesKBar 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesKBar)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            futures_id: str, # 期貨代碼
            contract_date: str, # 到期月份
            minute: str, # 分鐘時間
            open: float32, # 開盤價
            high: float32, # 最高價
            low: float32, # 最低價
            close: float32, # 收盤價
            volume: int64, # 成交量
        }
        ```

#### 多週期分 K：5 / 10 / 15 / 30 / 60 分 K（period 參數） (只限 [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用) { #taiwanfutureskbar-period }

- 查詢 `TaiwanFuturesKBar` 時加上 `period` 參數，即可直接取得由 1 分 K 合成的多週期 K 棒。
- `period` 可用值：`1min`（預設）、`5min`、`10min`、`15min`、`30min`、`60min`；不帶 `period` 或帶 `1min` 時，回傳結果與原本的 1 分 K 完全相同。
- 會員等級、資料區間與計次方式同 1 分 K（一次查詢一天、必須帶 data_id、每個 request 計 1 次）；欄位與 1 分 K 相同。
- `period` 不在上述清單時回傳 400 且不計次：`parameter period must be one of 1min, 5min, 10min, 15min, 30min, 60min.`

??? note "多週期 K 棒的合成規則"
    - `minute` 為該根 K 棒的**起始時間**；`open` 為區間內第一筆、`high` 為最高、`low` 為最低、`close` 為最後一筆，`volume` 為區間加總。
    - 不跨日、不跨商品、不跨合約月份（`contract_date`）；區間內沒有成交就不產生該根 K 棒（不補棒）。
    - 08:45 ~ 14:59 從 08:45 起對齊切分，例如指數期貨 60 分 K 的一般交易時段為 08:45、09:45、10:45、11:45、12:45 五根；**13:45 收盤那一分鐘併入前一根**。
    - 15:00 起（含夜盤）從 15:00 起對齊切分，跨午夜接續同一網格；**05:00 收盤那一分鐘併入前一根**。
    - 一般交易時段到 16:15 的商品（部分匯率、商品期貨）不受 13:45 規則影響，13:45 視為一般分鐘。

??? note "使用 FinMind 套件（需 2.1.5 以上）"
    `taiwan_futures_kbar` 新增 `period` 參數（預設 `"1min"`，行為與原本相同）：

    - `5min` / `10min` / `15min` / `30min` / `60min`：直接向 API 取得合成好的 K 棒。
    - 其他分鐘數（例如 `45` 或 `"2h"`）：套件會抓 1 分 K，在本機依相同規則合成。
    - 已下載的 1 分 K 也可以用 `resample_kbar` 自行轉換週期：

    ```python
    from FinMind.utility.kbar import resample_kbar

    df_1min = api.taiwan_futures_kbar(futures_id="TX", date="2026-12-11")
    df_30min = resample_kbar(df_1min, "30min")
    ```

    `period` 不合法（例如 `0`、`"5s"`、`"1d"`）時，會在送出 request 前就丟出 `ValueError`。請以 `pip install -U FinMind` 更新套件；舊版套件不認得 `period`。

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
        # 取近月合約的一般交易時段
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
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesKBar",
            "data_id": "TX",
            "start_date": "2026-12-11",
            "period": "15min",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = pd.DataFrame(resp.json()["data"])
        # 取近月合約的一般交易時段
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            futures_id: str, # 期貨代碼
            contract_date: str, # 到期月份
            minute: str, # K 棒起始時間
            open: float32, # 開盤價
            high: float32, # 最高價
            low: float32, # 最低價
            close: float32, # 收盤價
            volume: int64, # 成交量
        }
        ```

#### 一次拿特定日期，所有資料 (只限 [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用) { #taiwanfutureskbar-sponsorpro }
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：2011-01-03 ~ now，逐交易日提供。
- 輸入 dataset、date 參數，回傳該日所有期貨商品的分K。
- 透過 signed URL 下載整日 parquet，免逐檔查詢。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            futures_id: str, # 期貨代碼
            contract_date: str, # 到期月份
            minute: str, # 分鐘時間
            open: float64, # 開盤價
            high: float64, # 最高價
            low: float64, # 最低價
            close: float64, # 收盤價
            volume: int64, # 成交量
        }
        ```

----------------------------------
#### 選擇權日成交資訊 TaiwanOptionDaily

- 資料區間：2001-12-01 ~ now
- 資料更新時間 **星期一至五 16:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanOptionDaily 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionDaily)

??? note "最後最佳買賣價 `best_bid`、`best_ask` 說明"
    - `best_bid`、`best_ask` 為該交易時段（`trading_session`）收盤時最後揭示的最佳買價與最佳賣價，資料區間與其他欄位相同。
    - `0` 代表該時段收盤時沒有報價，買方與賣方可能只有一邊有報價。計算買賣價差或中間價前，請先排除任一邊為 `0` 的資料。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            option_id: str, # 選擇權代碼
            contract_date: str, # 到期月份
            strike_price:float32, # 履約價
            call_put: str, # 買賣權
            open: float32, # 開盤價
            max: float32, # 最高價
            min: float32, # 最低價
            close: float32, # 收盤價
            volume: float64, # 成交量
            settlement_price: float32, # 結算價
            open_interest: float64, # 未平倉合約
            trading_session: str, # 交易時段
            best_bid: float64, # 最後最佳買價
            best_ask: float64 # 最後最佳賣價
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            option_id: str, # 選擇權代碼
            contract_date: str, # 到期月份
            strike_price: float32, # 履約價
            call_put: str, # 買賣權
            open: float32, # 開盤價
            max: float32, # 最高價
            min: float32, # 最低價
            close: float32, # 收盤價
            volume: float64, # 成交量
            settlement_price: float32, # 結算價
            open_interest: float64, # 未平倉合約
            trading_session: str, # 交易時段
            best_bid: float64, # 最後最佳買價
            best_ask: float64 # 最後最佳賣價
        }
        ```

----------------------------------
#### 期貨交易明細表 TaiwanFuturesTick (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 由於資料量過大，單次請求只提供一天資料
- 必須帶 data_id（期貨代碼）；如需一次取得當日所有期貨商品，請使用 [一次拿特定日期，所有資料](#sponsorpro)
- 資料區間：2011-01-03 ~ now
- 資料更新時間 **星期一至五 6:00（夜盤）、15:15（日盤）**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesTick 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesTick)

??? note "成交量（volume）計量方式"
    逐筆成交量採「雙邊」計量：每一筆撮合成交會同時記錄買方與賣方各一次。因此將逐筆 volume 加總後，約為日成交資料 TaiwanFuturesDaily（單邊口數）的 **2 倍**；若為價差／組合單，因同時含兩個腳（leg），逐筆量約為日線的 **4 倍**。比對逐筆與日線成交量時，請依此換算。

    **逐月份核對公式**：某到期月份（例如 202606）在同一交易時段內，

    `單式列（contract_date = 202606）volume 加總 ＋ 含該月份的價差列（如 202606/202607）volume 加總 ÷ 2 ＝ 2 × TaiwanFuturesDaily 該月份 volume − 2 × 該月份議價申報鉅額交易口數`

    - 價差列的 volume 恰為 TaiwanFuturesDaily 中該價差合約（contract_date 含兩個月份）volume 的 4 倍；每一口價差成交會分別計入兩個月份的日成交量，因此換算到單一月份時要除以 2，不能整筆加總。
    - **議價申報的鉅額交易不會出現在逐筆成交資料中，但會計入日成交量**。這類成交多發生在結算週前的轉倉（近月、次月口數相同），是結算週前後逐筆量明顯少於日線 2 倍的主要原因，並非逐筆資料缺漏。成交明細可至期交所網站「交易資訊 > 鉅額交易 > 每日成交資訊 > 議價申報成交」查詢：交易時段為「一般」者計入一般交易時段（position），「盤後」者計入該交易日的夜盤（after_market）。

??? note "夜盤逐筆的交易日歸屬"
    夜盤（盤後交易）依期交所規則「以次一營業日為交易日」。某交易日 D 的夜盤（after_market），是指「前一營業日 15:00 起、至 D 當日 05:00 止」的那一段。
    因此逐筆檔案中：

    - **00:00–05:00** 的逐筆，歸屬於 TaiwanFuturesDaily 中**交易日 D（當日）**的夜盤（after_market）。
    - **08:45–13:45** 的逐筆，歸屬於交易日 D 的一般交易時段（position）。
    - **15:00–24:00** 的逐筆，屬於**次一交易日**的夜盤。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesTick",
                data_id="MTX",
                start_date= "2020-01-02",
                token = "" # 參考登入，獲取金鑰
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
            PutCall: str, # 買賣權
            contract_date: str, # 到期月份
            date: str, # 日期
            futures_id: str, # 期貨代碼
            price: float32, # 成交價
            volume: int32 # 成交量
        }
        ```

#### 一次拿特定日期，所有資料 (只限 [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：2011-01-03 ~ now，逐交易日提供。
- 輸入 dataset、date 參數，回傳該日全市場資料。
- 透過 signed URL 下載整日 parquet，免逐檔查詢。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            futures_id: str, # 期貨代碼
            contract_date: str, # 到期月份
            price: float32, # 成交價
            volume: int32 # 成交量
        }
        ```

----------------------------------
#### 期貨價差每筆成交資料 TaiwanFuturesSpreadTick (只限 [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 由於資料量過大，單次請求只提供一天資料
- 資料區間：2026-04-27 ~ now（自上線後逐交易日累積）
- :warning: 建議研究用途以 **2026-06-12** 起的資料為準；2026-06-11 以前的資料存在缺漏，無法補齊
- 資料更新時間 **星期一至五 盤中、盤後**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesSpreadTick 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesSpreadTick)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesSpreadTick",
                data_id="CAF",
                start_date= "2026-06-09",
                token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            time: str, # 時間
            futures_id: str, # 期貨代碼
            contract_date: str, # 到期月份（近月/遠月）
            price: float32, # 價差成交價
            volume: int32, # 成交量
            near_price: float32, # 近月價格
            far_price: float32, # 遠月價格
            spread_to_spread: int32 # 是否價差對價差成交（1 是、0 否）
        }
        ```

----------------------------------
#### 選擇權交易明細表 TaiwanOptionTick (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 由於資料量過大，單次請求只提供一天資料
- 必須帶 data_id（選擇權代碼）；如需一次取得當日所有選擇權商品，請使用 [一次拿特定日期，所有資料](#sponsorpro_1)
- 資料區間：2011-01-03 ~ now
- 資料更新時間 **星期一至五 6:00（夜盤）、15:15（日盤）**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanOptionTick 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionTick)

??? note "成交量（volume）計量方式"
    逐筆成交量採「雙邊」計量：每一筆撮合成交會同時記錄買方與賣方各一次，因此同一時間、同一序列（到期月份／週別、履約價、買賣權）、同一價格的逐筆 volume 加總必為偶數，常見為兩筆內容相同的紀錄。將逐筆 volume 加總後，約為日成交資料 TaiwanOptionDaily（單邊口數）的 **2 倍**，並非重複紀錄。比對逐筆與日線成交量時，請依此換算。

    **逐序列核對公式**：某一序列（contract_date、履約價、買賣權相同）在同一交易時段內，

    `該序列逐筆 volume 加總 ＝ 2 × TaiwanOptionDaily 該序列 volume − 2 × 該序列議價申報鉅額交易口數`

    - **議價申報的鉅額交易不會出現在逐筆成交資料中，但會計入日成交量**，是逐筆量略少於日線 2 倍的原因，並非逐筆資料缺漏。成交明細可至期交所網站「交易資訊 > 鉅額交易 > 每日成交資訊 > 議價申報成交」查詢：交易時段為「一般」者計入一般交易時段（position），「盤後」者計入該交易日的夜盤（after_market）。
    - 逐筆資料只有成交價與成交量，**沒有內外盤（主動買／賣方向）欄位**。

??? note "夜盤逐筆的交易日歸屬"
    夜盤（盤後交易）依期交所規則「以次一營業日為交易日」。某交易日 D 的夜盤（after_market），是指「前一營業日 15:00 起、至 D 當日 05:00 止」的那一段。
    因此逐筆檔案中：

    - **00:00–05:00** 的逐筆，歸屬於 TaiwanOptionDaily 中**交易日 D（當日）**的夜盤（after_market）。
    - **08:45–13:45** 的逐筆，歸屬於交易日 D 的一般交易時段（position）。
    - **15:00–24:00** 的逐筆，屬於**次一交易日**的夜盤。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanOptionTick",
                data_id="OCO",
                start_date= "2019-09-05",
                token = "" # 參考登入，獲取金鑰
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
            PutCall: str, # 買賣權
            contract_date: str, # 到期月份
            date: str, # 日期
            option_id: str, # 選擇權代碼
            price: float32, # 成交價
            volume: int32 # 成交量
        }
        ```

#### 一次拿特定日期，所有資料 (只限 [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：2011-01-03 ~ now，逐交易日提供。
- 輸入 dataset、date 參數，回傳該日全市場資料。
- 透過 signed URL 下載整日 parquet，免逐檔查詢。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            option_id: str, # 選擇權代碼
            ExercisePrice: float32, # 履約價
            contract_date: str, # 到期月份
            PutCall: str, # 買賣權
            price: float32, # 成交價
            volume: int32 # 成交量
        }
        ```

----------------------------------
#### 期貨三大法人買賣 TaiwanFuturesInstitutionalInvestors

- 資料區間：2010-11-29 ~ now
- 資料更新時間 **星期一至五 18:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesInstitutionalInvestors 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesInstitutionalInvestors)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesInstitutionalInvestors",
                data_id="TX",
                start_date= "2020-04-01",
                end_date= "2020-04-12",
                token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            date: str, # 日期
            institutional_investors: str, # 身分別
            long_deal_volume: int32, # 多方口數
            long_deal_amount: int32, # 多方契約金額
            short_deal_volume: int32, # 空方口數
            short_deal_amount: int32, # 空方契約金額
            long_open_interest_balance_volume: int32, # 多方未平倉口數
            long_open_interest_balance_amount: int32, # 多方未平倉契約金額
            short_open_interest_balance_volume: int32, # 空方未平倉口數
            short_open_interest_balance_amount: int32 # 空方未平倉契約金額
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            date: str, # 日期
            institutional_investors: str, # 身分別
            long_deal_volume: int32, # 多方口數
            long_deal_amount: int32, # 多方契約金額
            short_deal_volume: int32, # 空方口數
            short_deal_amount: int32, # 空方契約金額
            long_open_interest_balance_volume: int32, # 多方未平倉口數
            long_open_interest_balance_amount: int32, # 多方未平倉契約金額
            short_open_interest_balance_volume: int32, # 空方未平倉口數
            short_open_interest_balance_amount: int32 # 空方未平倉契約金額
        }
        ```

----------------------------------
#### 選擇權三大法人買賣 TaiwanOptionInstitutionalInvestors

- 資料區間：2010-11-29 ~ now
- 資料更新時間 **星期一至五 16:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanOptionInstitutionalInvestors 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionInstitutionalInvestors)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanOptionInstitutionalInvestors",
                data_id="TX",# "TXO"
                start_date= "2020-04-01",
                end_date= "2020-04-12",
                token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            date: str, # 日期
            call_put: str, # 買權/賣權
            institutional_investors: str, # 身分別
            long_deal_volume: int32, # 多方口數
            long_deal_amount: int32, # 多方契約金額
            short_deal_volume: int32, # 空方口數
            short_deal_amount: int32, # 空方契約金額
            long_open_interest_balance_volume: int32, # 多方未平倉口數
            long_open_interest_balance_amount: int32, # 多方未平倉契約金額
            short_open_interest_balance_volume: int32, # 空方未平倉口數
            short_open_interest_balance_amount: int32 # 空方未平倉契約金額
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            date: str, # 日期
            call_put: str, # 買權/賣權
            institutional_investors: str, # 身分別
            long_deal_volume: int32, # 多方口數
            long_deal_amount: int32, # 多方契約金額
            short_deal_volume: int32, # 空方口數
            short_deal_amount: int32, # 空方契約金額
            long_open_interest_balance_volume: int32, # 多方未平倉口數
            long_open_interest_balance_amount: int32, # 多方未平倉契約金額
            short_open_interest_balance_volume: int32, # 空方未平倉口數
            short_open_interest_balance_amount: int32 # 空方未平倉契約金額
        }
        ```

----------------------------------

#### 期貨夜盤三大法人買賣 TaiwanFuturesInstitutionalInvestorsAfterHours(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2021-10-12 ~ now
- 資料更新時間 **星期一至六 05:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesInstitutionalInvestorsAfterHours 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesInstitutionalInvestorsAfterHours)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            date: str, # 日期
            institutional_investors: str, # 身分別
            long_deal_volume: int32, # 多方口數
            long_deal_amount: int32, # 多方契約金額
            short_deal_volume: int32, # 空方口數
            short_deal_amount: int32 # 空方契約金額
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            date: str, # 日期
            institutional_investors: str, # 身分別
            long_deal_volume: int32, # 多方口數
            long_deal_amount: int32, # 多方契約金額
            short_deal_volume: int32, # 空方口數
            short_deal_amount: int32 # 空方契約金額
        }
        ```

----------------------------------
#### 選擇權夜盤三大法人買賣 TaiwanOptionInstitutionalInvestorsAfterHours(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2021-10-12 ~ now
- 資料更新時間 **星期一至六 05:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanOptionInstitutionalInvestorsAfterHours 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionInstitutionalInvestorsAfterHours)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            date: str, # 日期
            call_put: str, # 買權/賣權
            institutional_investors: str, # 身分別
            long_deal_volume: int32, # 多方口數
            long_deal_amount: int32, # 多方契約金額
            short_deal_volume: int32, # 空方口數
            short_deal_amount: int32, # 空方契約金額
            long_open_interest_balance_volume: int32, # 多方未平倉口數
            long_open_interest_balance_amount: int32, # 多方未平倉契約金額
            short_open_interest_balance_volume: int32, # 空方未平倉口數
            short_open_interest_balance_amount: int32 # 空方未平倉契約金額
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            date: str, # 日期
            call_put: str, # 買權/賣權
            institutional_investors: str, # 身分別
            long_deal_volume: int32, # 多方口數
            long_deal_amount: int32, # 多方契約金額
            short_deal_volume: int32, # 空方口數
            short_deal_amount: int32 # 空方契約金額
        }
        ```

----------------------------------
#### 期貨各券商每日交易 TaiwanFuturesDealerTradingVolumeDaily

- 資料區間：2021-04-01 ~ now
- 資料更新時間 **星期一至五 19:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesDealerTradingVolumeDaily 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesDealerTradingVolumeDaily)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            dealer_code: str, # 期貨商代碼
            dealer_name: str, # 期貨商名稱
            futures_id: str, # 期貨代碼
            volume: int32, # 成交量
            is_after_hour: int32 # 盤後交易
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            dealer_code: str, # 期貨商代碼
            dealer_name: str, # 期貨商名稱
            futures_id: str, # 期貨代碼
            volume: int32, # 成交量
            is_after_hour: int32 # 盤後交易
        }
        ```

----------------------------------
#### 選擇權各券商每日交易 TaiwanOptionDealerTradingVolumeDaily

- 資料區間：2021-04-01 ~ now
- 資料更新時間 **星期一至五 18:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanOptionDealerTradingVolumeDaily 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionDealerTradingVolumeDaily)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            dealer_code: str, # 期貨商代碼
            dealer_name: str, # 期貨商名稱
            option_id: str, # 選擇權代碼
            volume: int32, # 成交量
            is_after_hour: int32 # 盤後交易
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            dealer_code: str, # 期貨商代碼
            dealer_name: str, # 期貨商名稱
            option_id: str, # 選擇權代碼
            volume: int32, # 成交量
            is_after_hour: int32 # 盤後交易
        }
        ```

#### 期貨大額交易人未沖銷部位 TaiwanFuturesOpenInterestLargeTraders(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：1998-07-01 ~ now
- 資料更新時間 **星期一至五 16:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesOpenInterestLargeTraders 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesOpenInterestLargeTraders)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            contract_type: str, # 到期月份
            buy_top5_trader_open_interest: int32, # 買方前五大交易人合計部位數
            buy_top5_trader_open_interest_per: float32, # 買方前五大交易人合計百分比
            buy_top10_trader_open_interest: int32, # 買方前十大交易人合計部位數
            buy_top10_trader_open_interest_per: float32, # 買方前十大交易人合計百分比
            sell_top5_trader_open_interest: int32, # 賣方前五大交易人合計部位數
            sell_top5_trader_open_interest_per: float32, # 賣方前五大交易人合計百分比
            sell_top10_trader_open_interest: int32, # 賣方前十大交易人合計部位數
            sell_top10_trader_open_interest_per: float32, # 賣方前十大交易人合計百分比
            market_open_interest: int32, # 全市場未沖銷部位數
            buy_top5_specific_open_interest: int32, # 買方前五大特定法人合計部位數
            buy_top5_specific_open_interest_per: float32, # 買方前五大特定法人合計百分比
            buy_top10_specific_open_interest: int32, # 買方前十大特定法人合計部位數
            buy_top10_specific_open_interest_per: float32, # 買方前十大特定法人合計百分比
            sell_top5_specific_open_interest: int32, # 賣方前五大特定法人合計部位數
            sell_top5_specific_open_interest_per: float32, # 賣方前五大特定法人合計百分比
            sell_top10_specific_open_interest: int32, # 賣方前十大特定法人合計部位數
            sell_top10_specific_open_interest_per: float32, # 賣方前十大特定法人合計百分比
            date: str, # 日期
            futures_id: str # 期貨代碼
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            name: str, # 商品名稱
            contract_type: str, # 到期月份
            buy_top5_trader_open_interest: int32, # 買方前五大交易人合計部位數
            buy_top5_trader_open_interest_per: float32, # 買方前五大交易人合計百分比
            buy_top10_trader_open_interest: int32, # 買方前十大交易人合計部位數
            buy_top10_trader_open_interest_per: float32, # 買方前十大交易人合計百分比
            sell_top5_trader_open_interest: int32, # 賣方前五大交易人合計部位數
            sell_top5_trader_open_interest_per: float32, # 賣方前五大交易人合計百分比
            sell_top10_trader_open_interest: int32, # 賣方前十大交易人合計部位數
            sell_top10_trader_open_interest_per: float32, # 賣方前十大交易人合計百分比
            market_open_interest: int32, # 全市場未沖銷部位數
            buy_top5_specific_open_interest: int32, # 買方前五大特定法人合計部位數
            buy_top5_specific_open_interest_per: float32, # 買方前五大特定法人合計百分比
            buy_top10_specific_open_interest: int32, # 買方前十大特定法人合計部位數
            buy_top10_specific_open_interest_per: float32, # 買方前十大特定法人合計百分比
            sell_top5_specific_open_interest: int32, # 賣方前五大特定法人合計部位數
            sell_top5_specific_open_interest_per: float32, # 賣方前五大特定法人合計百分比
            sell_top10_specific_open_interest: int32, # 賣方前十大特定法人合計部位數
            sell_top10_specific_open_interest_per: float32, # 賣方前十大特定法人合計百分比
            date: str, # 日期
            futures_id: str # 期貨代碼
        }
        ```

----------------------------------

#### 選擇權大額交易人未沖銷部位 TaiwanOptionOpenInterestLargeTraders(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：1998-07-01 ~ now
- 資料更新時間 **星期一至五 16:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanOptionOpenInterestLargeTraders 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionOpenInterestLargeTraders)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            contract_type: str, # 到期月份
            buy_top5_trader_open_interest: int32, # 買方前五大交易人合計部位數
            buy_top5_trader_open_interest_per: float32, # 買方前五大交易人合計百分比
            buy_top10_trader_open_interest: int32, # 買方前十大交易人合計部位數
            buy_top10_trader_open_interest_per: float32, # 買方前十大交易人合計百分比
            sell_top5_trader_open_interest: int32, # 賣方前五大交易人合計部位數
            sell_top5_trader_open_interest_per: float32, # 賣方前五大交易人合計百分比
            sell_top10_trader_open_interest: int32, # 賣方前十大交易人合計部位數
            sell_top10_trader_open_interest_per: float32, # 賣方前十大交易人合計百分比
            market_open_interest: int32, # 全市場未沖銷部位數
            buy_top5_specific_open_interest: int32, # 買方前五大特定法人合計部位數
            buy_top5_specific_open_interest_per: float32, # 買方前五大特定法人合計百分比
            buy_top10_specific_open_interest: int32, # 買方前十大特定法人合計部位數
            buy_top10_specific_open_interest_per: float32, # 買方前十大特定法人合計百分比
            sell_top5_specific_open_interest: int32, # 賣方前五大特定法人合計部位數
            sell_top5_specific_open_interest_per: float32, # 賣方前五大特定法人合計百分比
            sell_top10_specific_open_interest: int32, # 賣方前十大特定法人合計部位數
            sell_top10_specific_open_interest_per: float32, # 賣方前十大特定法人合計百分比
            date: str, # 日期
            put_call: str, # 買賣權
            name: str, # 商品名稱
            option_id: str # 選擇權代碼
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            contract_type: str, # 到期月份
            buy_top5_trader_open_interest: int32, # 買方前五大交易人合計部位數
            buy_top5_trader_open_interest_per: float32, # 買方前五大交易人合計百分比
            buy_top10_trader_open_interest: int32, # 買方前十大交易人合計部位數
            buy_top10_trader_open_interest_per: float32, # 買方前十大交易人合計百分比
            sell_top5_trader_open_interest: int32, # 賣方前五大交易人合計部位數
            sell_top5_trader_open_interest_per: float32, # 賣方前五大交易人合計百分比
            sell_top10_trader_open_interest: int32, # 賣方前十大交易人合計部位數
            sell_top10_trader_open_interest_per: float32, # 賣方前十大交易人合計百分比
            market_open_interest: int32, # 全市場未沖銷部位數
            buy_top5_specific_open_interest: int32, # 買方前五大特定法人合計部位數
            buy_top5_specific_open_interest_per: float32, # 買方前五大特定法人合計百分比
            buy_top10_specific_open_interest: int32, # 買方前十大特定法人合計部位數
            buy_top10_specific_open_interest_per: float32, # 買方前十大特定法人合計百分比
            sell_top5_specific_open_interest: int32, # 賣方前五大特定法人合計部位數
            sell_top5_specific_open_interest_per: float32, # 賣方前五大特定法人合計百分比
            sell_top10_specific_open_interest: int32, # 賣方前十大特定法人合計部位數
            sell_top10_specific_open_interest_per: float32, # 賣方前十大特定法人合計百分比
            date: str, # 日期
            put_call: str, # 買賣權
            name: str, # 商品名稱
            option_id: str # 選擇權代碼
        }
        ```

----------------------------------
#### 期貨價差行情表 TaiwanFuturesSpreadTrading(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2007-10-08 ~ now
- 資料更新時間 **星期一至五 每3小時**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesSpreadTrading 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesSpreadTrading)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            futures_id: str, # 期貨代碼
            contract_date: str, # 到期月份
            open: float64, # 開盤價
            max: float64, # 最高價
            min: float64, # 最低價
            close: float64, # 收盤價
            best_bid: float64, # 最佳買價
            best_ask: float64, # 最佳賣價
            historical_max: float64, # 歷史最高價
            historical_min: float64, # 歷史最低價
            spread_to_spread_volume: float64, # 價差對價差成交量
            spread_to_single_volume: float64, # 價差對單式成交量
            trading_session: str # 交易時段
        }
        ```

----------------------------------
#### 期貨最後結算價 TaiwanFuturesFinalSettlementPrice(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：1998-09-17 ~ now
- 資料更新時間 **星期一至五 每3小時**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanFuturesFinalSettlementPrice 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesFinalSettlementPrice)

??? note "期貨類型 `futures_type` 與各類期貨的資料區間"
    - `index`：股價指數期貨（例：TX）
    - `stock`：股票期貨，2010-01 起（第一個到期月份為 2010-02）
    - `commodity`：商品期貨
    - `fx`：匯率期貨，RHF、RTF 2015-08-19 起；XEF、XJF 2016-12-21 起；XBF、XAF 2018-03-21 起
    - `interest_rate`：利率期貨，CPF（30 天期商業本票利率期貨）2003-01-16 ~ 2013-06-19、GBF（10 年期政府公債期貨）2004-03-10 ~ 2019-09-11

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 到期日
            contract_month: str, # 契約月份
            futures_type: str, # 期貨類型 (index/stock/commodity/fx/interest_rate)
            futures_id: str, # 期貨代碼
            futures_name: str, # 期貨名稱
            settlement_price: float64, # 最後結算價
            underlying_code: str, # 標的證券代號
            notional_value: float64 # 約定標的物價值
        }
        ```

----------------------------------

#### 選擇權最後結算價 TaiwanOptionFinalSettlementPrice(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2001-01-01 ~ now
- 資料更新時間 **星期一至五 每3小時**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanOptionFinalSettlementPrice 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionFinalSettlementPrice)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 到期日
            contract_month: str, # 契約月份
            option_type: str, # 選擇權類型 (index/stock)
            option_id: str, # 選擇權代碼
            option_name: str, # 選擇權名稱
            settlement_price: float64, # 最後結算價
            underlying_code: str, # 標的證券代號
            notional_value: float64 # 約定標的物價值
        }
        ```

----------------------------------
#### 臺指選擇權波動率指數 TaiwanOptionVix (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2026-03-01 ~ now
- 資料更新時間 **星期一至六 18:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanOptionVix 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionVix)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            time: str, # 時間
            vix: float64 # 波動率指數
        }
        ```

----------------------------------
#### 期貨鉅額交易買賣日報表 TaiwanFuturesBlockTradingDailyReport(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 提供期貨鉅額交易中，各期貨商在每個契約、每個價位的買進與賣出口數
- 資料區間：2026-12-24 ~ now
- 單次請求回傳一天資料：只需輸入 `start_date`，不需輸入 `end_date`
- `data_id` 為期貨代碼（例：`TX`），可省略；省略時回傳當日全部商品

??? note "資料解讀注意事項"
    - 每列是「一家期貨商在一個契約、一個價位」的合計，不是逐筆成交；同價位有多家買方或賣方時，無法得知誰和誰成交。
    - `dealer_code` 以 `999` 結尾、`dealer_name` 帶「自營」的是期貨商自營；其餘不能視為期貨商自己的部位。
    - 沒有鉅額交易的日子沒有資料。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_futures_block_trading_daily_report(
            futures_id='TX', # 可省略，省略時回傳當日全部商品
            date='2026-12-24',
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
            "dataset": "TaiwanFuturesBlockTradingDailyReport",
            "data_id": "TX", # 可省略，省略時回傳當日全部商品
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
        token = "" # 參考登入，獲取金鑰
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesBlockTradingDailyReport",
                data_id="TX", # 可省略，省略時回傳當日全部商品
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
            date: str, # 交易日期
            futures_id: str, # 期貨代碼，如 TX
            contract_date: str, # 契約月份，如 202701
            price: float64, # 成交價
            dealer_code: str, # 期貨商代號，7 碼，如 F002000
            dealer_name: str, # 期貨商名稱
            buy: int64, # 買進口數
            sell: int64, # 賣出口數
            trading_session: str # 交易時段，position 一般時段、after_market 盤後時段
        }
        ```
    === "欄位說明"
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
#### 選擇權鉅額交易買賣日報表 TaiwanOptionBlockTradingDailyReport(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 提供選擇權鉅額交易中，各期貨商在每個契約、每個價位的買進與賣出口數
- 資料區間：2026-12-24 ~ now
- 單次請求回傳一天資料：只需輸入 `start_date`，不需輸入 `end_date`
- `data_id` 為選擇權代碼（例：`TXO`），可省略；省略時回傳當日全部商品

??? note "資料解讀注意事項"
    - 每列是「一家期貨商在一個契約、一個價位」的合計，不是逐筆成交；同價位有多家買方或賣方時，無法得知誰和誰成交。
    - `dealer_code` 以 `999` 結尾、`dealer_name` 帶「自營」的是期貨商自營；其餘不能視為期貨商自己的部位。
    - 沒有鉅額交易的日子沒有資料。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_option_block_trading_daily_report(
            option_id='TXO', # 可省略，省略時回傳當日全部商品
            date='2026-12-24',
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
            "dataset": "TaiwanOptionBlockTradingDailyReport",
            "data_id": "TXO", # 可省略，省略時回傳當日全部商品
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
        token = "" # 參考登入，獲取金鑰
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanOptionBlockTradingDailyReport",
                data_id="TXO", # 可省略，省略時回傳當日全部商品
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
            date: str, # 交易日期
            option_id: str, # 選擇權代碼，如 TXO
            contract_date: str, # 契約月份，如 202701
            strike_price: float64, # 履約價
            call_put: str, # 買賣權，call 買權、put 賣權
            price: float64, # 成交價
            dealer_code: str, # 期貨商代號，7 碼，如 F002000
            dealer_name: str, # 期貨商名稱
            buy: int64, # 買進口數
            sell: int64, # 賣出口數
            trading_session: str # 交易時段，position 一般時段、after_market 盤後時段
        }
        ```
    === "欄位說明"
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
#### 期貨標的價與基差 TaiwanFuturesBasis(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 提供每個期貨契約對應的現貨（標的）收盤價、期貨結算價，以及兩者相減的基差與基差率
- 基差 `basis` = 標的收盤價 − 期貨結算價；基差率 `basis_per` = 基差 ÷ 標的收盤價 × 100（%）
- 資料區間：1999-01-05 ~ now（各商品起始日見下方說明）
- 資料更新時間 **星期一至五 22:00**，實際更新時間以 API 資料為主
- `data_id` 為期貨代號（例：`TX`、`CDF`），可省略；省略時只回傳 `start_date` 當日全部期貨
- 價格與基差的單位為點（指數期貨）或新台幣元（股票期貨）

??? note "基差的正負號與計算方式"
    - 市場口語的「正價差」（期貨高於現貨），在這裡 `basis` 是**負數**；「逆價差」（期貨低於現貨）則是正數。
    - 期貨價格使用結算價；到期日使用最後結算價。
    - 現貨 13:30 收盤、期貨 13:45 收盤，基差包含這段時間的價格變動；需要同一時點比較時，可用分 K 自行計算。
    - 標的或期貨沒有價格的日子，沒有該列資料。

??? note "涵蓋商品與起始日"
    | 期貨代號 | 標的 | 標的代號 `underlying_id` | 起始日 |
    |:---|:---|:---|:---|
    | `TX`、`MTX`、`TMF` | 加權指數 | `TAIEX` | 1999-01-05 |
    | `TE`、`ZEF` | 電子類指數 | `Electronic` | 2005-01-03 |
    | `TF`、`ZFF` | 金融保險類指數 | `FinancialInsurance` | 2005-01-03 |
    | `GTF` | 櫃買指數 | `TPEx` | 2007-10-08 |
    | `XIF` | 非金融非電子類指數 | `NonFinanceNonElectronicsSubIndex` | 2007-10-08 |
    | 股票期貨（含 ETF，例：`CDF`） | 個股、ETF | 股票代號（例：`2330`） | 2010-01-25 |

    - 同一列有多個代號時，起始日是第一個代號的；其餘代號（例：`MTX`）與個別股票期貨依各自的上市日起算。
    - 包含月契約與週契約，只提供日盤。
    - 不包含：調整契約（例：`CD1`）、價差組合、夜盤，以及國外指數、匯率、商品期貨。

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
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesBasis",
            "data_id": "TX", # 可省略，省略時只回傳 start_date 當日全部期貨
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
        token = "" # 參考登入，獲取金鑰
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesBasis",
                data_id="TX", # 可省略，省略時只回傳 start_date 當日全部期貨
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
            date: str, # 交易日
            futures_id: str, # 期貨代號，如 TX、CDF
            contract_date: str, # 契約月份，如 202701、202701W1
            underlying_id: str, # 標的代號，如 TAIEX、2330
            underlying_price: float64, # 標的收盤價（現貨當日收盤價）
            settlement_price: float64, # 期貨結算價，到期日為最後結算價
            basis: float64, # 基差，標的收盤價 − 期貨結算價
            basis_per: float64 # 基差率（%），基差 ÷ 標的收盤價 × 100
        }
        ```
    === "欄位說明"
        | 欄位 | 型別 | 說明 |
        |:---|:---|:---|
        | `date` | str | 交易日 |
        | `futures_id` | str | 期貨代號，如 TX、CDF |
        | `contract_date` | str | 契約月份，如 202701、202701W1 |
        | `underlying_id` | str | 標的代號，如 TAIEX、2330 |
        | `underlying_price` | float64 | 標的收盤價（現貨當日收盤價） |
        | `settlement_price` | float64 | 期貨結算價，到期日為最後結算價 |
        | `basis` | float64 | 基差，標的收盤價 − 期貨結算價 |
        | `basis_per` | float64 | 基差率（%），基差 ÷ 標的收盤價 × 100 |

----------------------------------
