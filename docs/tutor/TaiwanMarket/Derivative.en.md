
In Taiwan stock derivatives data, we have 22 datasets, as follows:

- [Futures and Options Daily Trading Information Overview TaiwanFutOptDailyInfo](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-and-options-daily-trading-information-overview-taiwanfutoptdailyinfo)
- [Futures Daily Trading Information TaiwanFuturesDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-daily-trading-information-taiwanfuturesdaily)
- [Futures Minute KBar TaiwanFuturesKBar](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-minute-kbar-taiwanfutureskbar-available-only-to-sponsor-members)
- [Options Daily Trading Information TaiwanOptionDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-daily-trading-information-taiwanoptiondaily)
- [Futures Trading Detail Table TaiwanFuturesTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-trading-detail-table-taiwanfuturestick-available-only-to-backer-sponsor-members)
- [Futures Spread Tick Table TaiwanFuturesSpreadTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-spread-tick-table-taiwanfuturesspreadtick-available-only-to-sponsor-members)
- [Options Trading Detail Table TaiwanOptionTick](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-trading-detail-table-taiwanoptiontick-available-only-to-backer-sponsor-members)
- [Futures Top Three Institutional Investors Trading TaiwanFuturesInstitutionalInvestors](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-top-three-institutional-investors-trading-taiwanfuturesinstitutionalinvestors)
- [Options Top Three Institutional Investors Trading TaiwanOptionInstitutionalInvestors](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-top-three-institutional-investors-trading-taiwanoptioninstitutionalinvestors)
- [Futures After-Hours Top Three Institutional Investors Trading TaiwanFuturesInstitutionalInvestorsAfterHours](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-after-hours-top-three-institutional-investors-trading-taiwanfuturesinstitutionalinvestorsafterhours-available-only-to-backer-sponsor-members)
- [Options After-Hours Top Three Institutional Investors Trading TaiwanOptionInstitutionalInvestorsAfterHours](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-after-hours-top-three-institutional-investors-trading-taiwanoptioninstitutionalinvestorsafterhours-available-only-to-backer-sponsor-members)
- [Futures Daily Trading Volume by Dealer TaiwanFuturesDealerTradingVolumeDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-daily-trading-volume-by-dealer-taiwanfuturesdealertradingvolumedaily)
- [Options Daily Trading Volume by Dealer TaiwanOptionDealerTradingVolumeDaily](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-daily-trading-volume-by-dealer-taiwanoptiondealertradingvolumedaily)
- [Futures Open Interest of Large Traders TaiwanFuturesOpenInterestLargeTraders](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-open-interest-of-large-traders-taiwanfuturesopeninterestlargetraders-available-only-to-backer-sponsor-members)
- [Options Open Interest of Large Traders TaiwanOptionOpenInterestLargeTraders](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-open-interest-of-large-traders-taiwanoptionopeninterestlargetraders-available-only-to-backer-sponsor-members)
- [Futures Spread Trading Quotes TaiwanFuturesSpreadTrading](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-spread-trading-quote-table-taiwanfuturesspreadtrading-available-only-to-backer-sponsor-members)
- [Futures Final Settlement Price TaiwanFuturesFinalSettlementPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-final-settlement-price-taiwanfuturesfinalsettlementprice-available-only-to-backer-sponsor-members)
- [Options Final Settlement Price TaiwanOptionFinalSettlementPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-final-settlement-price-taiwanoptionfinalsettlementprice-available-only-to-backer-sponsor-members)
- [TAIEX Options Volatility Index TaiwanOptionVix](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#taiex-options-volatility-index-taiwanoptionvix-available-only-to-backer-sponsor-members)
- [Futures Block Trading Daily Report TaiwanFuturesBlockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-block-trading-daily-report-taiwanfuturesblocktradingdailyreport-available-only-to-backer-sponsor-members)
- [Options Block Trading Daily Report TaiwanOptionBlockTradingDailyReport](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#options-block-trading-daily-report-taiwanoptionblocktradingdailyreport-available-only-to-backer-sponsor-members)
- [Futures Underlying Price and Basis TaiwanFuturesBasis](https://finmind.github.io/en/tutor/TaiwanMarket/Derivative/#futures-underlying-price-and-basis-taiwanfuturesbasis-available-only-to-backer-sponsor-members)

----------------------------------
#### Futures and Options Daily Trading Information Overview TaiwanFutOptDailyInfo

- Data maintenance log: [View past TaiwanFutOptDailyInfo corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFutOptDailyInfo)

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
        token = "" # Refer to login to obtain the token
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

        token = "" # Refer to login to obtain the token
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
            code: str, # product code
            type: str, # type
            name: str # product name
        }
        ```

----------------------------------
#### Futures Daily Trading Information TaiwanFuturesDaily

- Data range: 1998-07-01 ~ now
- Data update time: **Monday to Friday 16:30**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanFuturesDaily corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesDaily)

??? note "About the last best bid / ask prices `best_bid` and `best_ask`"
    - `best_bid` and `best_ask` are the last best bid and best ask prices displayed at the close of the trading session (`trading_session`). For futures they are available from 1999-04-23; TAIFEX did not provide them on or before 1999-04-22, so the value is `0`.
    - `0` means there was no quote at the close of that session; one side may have a quote while the other does not. Exclude rows where either side is `0` before calculating the bid-ask spread or mid price.
    - For spread contracts (`contract_date` with two months, e.g. `202004/202005`), the quote is the price difference between the two months, so negative values are normal. The difference can also be exactly 0, so for spread contracts `0` can mean either no quote or a quote of 0.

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            futures_id: str, # futures code
            contract_date: str, # contract month
            open: float32, # open price
            max: float32, # max price
            min: float32, # min price
            close: float32, # close price
            spread: float32, # price change
            spread_per: float32, # price change percentage
            volume: float64, # trading volume
            settlement_price: float32, # settlement price
            open_interest: float64, # open interest
            trading_session: str, # trading session
            best_bid: float64, # last best bid price
            best_ask: float64 # last best ask price
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            futures_id: str, # futures code
            contract_date: str, # contract month
            open: float32, # open price
            max: float32, # max price
            min: float32, # min price
            close: float32, # close price
            spread: float32, # price change
            spread_per: float32, # price change percentage
            volume: float64, # trading volume
            settlement_price: float32, # settlement price
            open_interest: float64, # open interest
            trading_session: str, # trading session
            best_bid: float64, # last best bid price
            best_ask: float64 # last best ask price
        }
        ```

----------------------------------
#### Futures Minute KBar TaiwanFuturesKBar (available only to [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 2011-01-03 ~ now
- Data update time: **Monday to Friday 16:30**. The actual update time is based on the API data.
- Only one day of data can be queried at a time.
- data_id (futures code) is required. To get all futures products for a day at once, use [Fetch all data for a specific date at once](#taiwanfutureskbar-sponsorpro).
- Add the `period` parameter to get 5 / 10 / 15 / 30 / 60-minute K; see [Multi-period minute K](#taiwanfutureskbar-period).
- Data maintenance log: [View past TaiwanFuturesKBar corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesKBar)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            futures_id: str, # futures code
            contract_date: str, # contract month
            minute: str, # minute time
            open: float32, # open price
            high: float32, # high price
            low: float32, # low price
            close: float32, # close price
            volume: int64, # trading volume
        }
        ```

#### Multi-period minute K: 5 / 10 / 15 / 30 / 60-minute K (`period` parameter) (available only to [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members) { #taiwanfutureskbar-period }

- Add the `period` parameter when querying `TaiwanFuturesKBar` to get multi-period K bars built from the 1-minute K.
- Allowed values of `period`: `1min` (default), `5min`, `10min`, `15min`, `30min`, `60min`. Without `period`, or with `1min`, the result is exactly the same as the original 1-minute K.
- Membership tier, data range and request counting are the same as the 1-minute K (one day per request, data_id required, each request counts as 1); the columns are the same as the 1-minute K.
- A `period` value outside the list above returns 400 and is not counted: `parameter period must be one of 1min, 5min, 10min, 15min, 30min, 60min.`

??? note "How multi-period K bars are built"
    - `minute` is the **start time** of the bar; `open` is the first trade in the interval, `high` the highest, `low` the lowest, `close` the last, and `volume` the sum over the interval.
    - Bars never span days, products or contract months (`contract_date`); an interval without trades produces no bar (no filler bars).
    - From 08:45 to 14:59 intervals are aligned from 08:45, e.g. the 60-minute K of index futures has five bars in the regular session: 08:45, 09:45, 10:45, 11:45 and 12:45; **the 13:45 closing minute is merged into the previous bar**.
    - From 15:00 (including the night session) intervals are aligned from 15:00 and the same grid continues past midnight; **the 05:00 closing minute is merged into the previous bar**.
    - For products whose regular session runs until 16:15 (some FX and commodity futures), the 13:45 rule does not apply and 13:45 is an ordinary minute.

??? note "Using the FinMind package (2.1.5 or later)"
    `taiwan_futures_kbar` has a new `period` argument (default `"1min"`, same behavior as before):

    - `5min` / `10min` / `15min` / `30min` / `60min`: the bars are fetched already built by the API.
    - Any other number of minutes (e.g. `45` or `"2h"`): the package fetches the 1-minute K and builds the bars locally with the same rules.
    - 1-minute K you already downloaded can be converted with `resample_kbar`:

    ```python
    from FinMind.utility.kbar import resample_kbar

    df_1min = api.taiwan_futures_kbar(futures_id="TX", date="2026-12-11")
    df_30min = resample_kbar(df_1min, "30min")
    ```

    An invalid `period` (e.g. `0`, `"5s"`, `"1d"`) raises `ValueError` before any request is sent. Upgrade with `pip install -U FinMind`; older versions do not recognize `period`.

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
        # Nearest-month contract, regular session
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
        token = "" # Refer to login to obtain the token
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesKBar",
            "data_id": "TX",
            "start_date": "2026-12-11",
            "period": "15min",
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = pd.DataFrame(resp.json()["data"])
        # Keep the regular session of the nearest contract month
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            futures_id: str, # futures code
            contract_date: str, # contract month
            minute: str, # bar start time
            open: float32, # open price
            high: float32, # high price
            low: float32, # low price
            close: float32, # close price
            volume: int64, # trading volume
        }
        ```

#### Fetch all data for a specific date at once (available only to [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members) { #taiwanfutureskbar-sponsorpro }
(Due to the large data volume, each request only provides one day's data.)

- Data range: 2011-01-03 ~ now, one trading day at a time.
- Providing the dataset and date parameters returns the minute KBars of all futures products for that day.
- Downloads the whole-day parquet via a signed URL — no need to query contract by contract.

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            futures_id: str, # futures code
            contract_date: str, # contract month
            minute: str, # minute time
            open: float64, # open price
            high: float64, # high price
            low: float64, # low price
            close: float64, # close price
            volume: int64, # trading volume
        }
        ```

----------------------------------
#### Options Daily Trading Information TaiwanOptionDaily

- Data range: 2001-12-01 ~ now
- Data update time: **Monday to Friday 16:30**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanOptionDaily corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionDaily)

??? note "About the last best bid / ask prices `best_bid` and `best_ask`"
    - `best_bid` and `best_ask` are the last best bid and best ask prices displayed at the close of the trading session (`trading_session`). They cover the same data range as the other columns.
    - `0` means there was no quote at the close of that session; one side may have a quote while the other does not. Exclude rows where either side is `0` before calculating the bid-ask spread or mid price.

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            option_id: str, # option code
            contract_date: str, # contract month
            strike_price:float32, # strike price
            call_put: str, # call/put
            open: float32, # open price
            max: float32, # max price
            min: float32, # min price
            close: float32, # close price
            volume: float64, # trading volume
            settlement_price: float32, # settlement price
            open_interest: float64, # open interest
            trading_session: str, # trading session
            best_bid: float64, # last best bid price
            best_ask: float64 # last best ask price
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            option_id: str, # option code
            contract_date: str, # contract month
            strike_price: float32, # strike price
            call_put: str, # call/put
            open: float32, # open price
            max: float32, # max price
            min: float32, # min price
            close: float32, # close price
            volume: float64, # trading volume
            settlement_price: float32, # settlement price
            open_interest: float64, # open interest
            trading_session: str, # trading session
            best_bid: float64, # last best bid price
            best_ask: float64 # last best ask price
        }
        ```

----------------------------------
#### Futures Trading Detail Table TaiwanFuturesTick (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Due to the large data volume, each request only provides one day's data.
- data_id (futures code) is required. To get all futures products for a day at once, use [Fetch all data for a specific date at once](#fetch-all-data-for-a-specific-date-at-once-available-only-to-sponsorpro-members).
- Data range: 2011-01-03 ~ now
- Data update time: **Monday to Friday 6:00 (night session), 15:15 (day session)**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanFuturesTick corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesTick)

??? note "How volume is counted"
    Tick volume is counted on a **double-sided** basis: each matched trade records both the buy side and the sell side once. As a result, the summed tick volume is about **2×** the (single-side) volume in the daily data TaiwanFuturesDaily; for spread / combination orders, which contain two legs, the tick volume is about **4×** the daily volume. Convert accordingly when reconciling tick volume against daily volume.

    **Per-contract-month reconciliation**: for a given contract month (e.g. 202606) within the same trading session,

    `sum of volume of outright rows (contract_date = 202606) + sum of volume of spread rows containing that month (e.g. 202606/202607) ÷ 2 = 2 × TaiwanFuturesDaily volume of that month − 2 × negotiated block-trade lots of that month`

    - The volume of a spread row is exactly 4× the volume of the corresponding spread contract (contract_date with two months) in TaiwanFuturesDaily. Each spread lot counts toward the daily volume of both legs, so divide spread volume by 2 when attributing it to a single month; do not add it in full.
    - **Negotiated block trades are not included in tick data, but are included in daily volume.** They occur mostly as rollovers ahead of settlement (equal lots in the near and next months) and are the main reason tick volume falls noticeably short of 2× daily volume around settlement week; this is not missing tick data. Details are published on the TAIFEX website under "Market Data > Daily Market Report > Block Trade > Negotiation": trades in the regular trading session count toward the regular session (position), and after-hours trades count toward that trading day's after-hours session (after_market).

??? note "Trading-day attribution of after-hours ticks"
    The after-hours (night) session follows the TAIFEX rule of being attributed to the **next business day**. The after-hours session for trading day D is the segment running from 15:00 on the previous business day until 05:00 on day D. Therefore, within a tick file:

    - **00:00–05:00** ticks belong to the after-hours (after_market) session of **trading day D** in TaiwanFuturesDaily.
    - **08:45–13:45** ticks belong to the regular session (position) of trading day D.
    - **15:00–24:00** ticks belong to the after-hours session of the **next trading day**.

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesTick",
                data_id="MTX",
                start_date= "2020-01-02",
                token = "" # Refer to login to obtain the token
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
            PutCall: str, # call/put
            contract_date: str, # contract month
            date: str, # date
            futures_id: str, # futures code
            price: float32, # deal price
            volume: int32 # volume
        }
        ```

#### Fetch all data for a specific date at once (available only to [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)
(Due to the large data volume, each request only provides one day's data.)

- Data range: 2011-01-03 ~ now, one trading day at a time.
- Providing the dataset and date parameters returns all market data for that day.
- Downloads the whole-day parquet via a signed URL — no need to query contract by contract.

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            futures_id: str, # futures code
            contract_date: str, # contract month
            price: float32, # deal price
            volume: int32 # volume
        }
        ```

----------------------------------
#### Futures Spread Tick Table TaiwanFuturesSpreadTick (available only to [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Due to the large amount of data, only one day of data is provided per request
- Data range: 2026-04-27 ~ now (accumulated daily since launch)
- :warning: For research purposes, we recommend using data from **2026-06-12** onward; data before 2026-06-11 has gaps that cannot be backfilled
- Data update time **Monday to Friday, intraday and after market close**, actual update time is based on the API data
- Data maintenance log: [View past TaiwanFuturesSpreadTick corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesSpreadTick)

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
        token = "" # login to get the token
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
        token = "" # login to get the token
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesSpreadTick",
                data_id="CAF",
                start_date= "2026-06-09",
                token = "" # login to get the token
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
            date: str, # date
            time: str, # time
            futures_id: str, # futures code
            contract_date: str, # contract months (near/far)
            price: float32, # spread deal price
            volume: int32, # volume
            near_price: float32, # near month price
            far_price: float32, # far month price
            spread_to_spread: int32 # spread-to-spread deal flag (1 yes, 0 no)
        }
        ```

----------------------------------
#### Options Trading Detail Table TaiwanOptionTick (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Due to the large data volume, each request only provides one day's data.
- data_id (option code) is required. To get all option products for a day at once, use [Fetch all data for a specific date at once](#fetch-all-data-for-a-specific-date-at-once-available-only-to-sponsorpro-members_1).
- Data range: 2011-01-03 ~ now.
- Data update time: **Monday to Friday 6:00 (night session), 15:15 (day session)**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanOptionTick corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionTick)

??? note "How volume is counted"
    Tick volume is counted on a **double-sided** basis: each matched trade records both the buy side and the sell side once, so for the same time, same series (contract month / week, strike, call/put) and same price, the summed tick volume is always even, typically appearing as two identical rows. As a result, the summed tick volume is about **2×** the (single-side) volume in the daily data TaiwanOptionDaily; these are not duplicate records. Convert accordingly when reconciling tick volume against daily volume.

    **Per-series reconciliation**: for a given series (same contract_date, strike and call/put) within the same trading session,

    `sum of tick volume of that series = 2 × TaiwanOptionDaily volume of that series − 2 × negotiated block-trade lots of that series`

    - **Negotiated block trades are not included in tick data, but are included in daily volume.** They are why tick volume falls slightly short of 2× daily volume; this is not missing tick data. Details are published on the TAIFEX website under "Market Data > Daily Market Report > Block Trade > Negotiation": trades in the regular trading session count toward the regular session (position), and after-hours trades count toward that trading day's after-hours session (after_market).
    - Tick data contains only trade price and volume; there is **no buy/sell-initiated (aggressor side) field**.

??? note "Trading-day attribution of after-hours ticks"
    The after-hours (night) session follows the TAIFEX rule of being attributed to the **next business day**. The after-hours session for trading day D is the segment running from 15:00 on the previous business day until 05:00 on day D. Therefore, within a tick file:

    - **00:00–05:00** ticks belong to the after-hours (after_market) session of **trading day D** in TaiwanOptionDaily.
    - **08:45–13:45** ticks belong to the regular session (position) of trading day D.
    - **15:00–24:00** ticks belong to the after-hours session of the **next trading day**.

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanOptionTick",
                data_id="OCO",
                start_date= "2019-09-05",
                token = "" # Refer to login to obtain the token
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
            PutCall: str, # call/put
            contract_date: str, # contract month
            date: str, # date
            option_id: str, # option code
            price: float32, # deal price
            volume: int32 # volume
        }
        ```

#### Fetch all data for a specific date at once (available only to [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)
(Due to the large data volume, each request only provides one day's data.)

- Data range: 2011-01-03 ~ now, one trading day at a time.
- Providing the dataset and date parameters returns all market data for that day.
- Downloads the whole-day parquet via a signed URL — no need to query contract by contract.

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            option_id: str, # option code
            ExercisePrice: float32, # exercise price
            contract_date: str, # contract month
            PutCall: str, # call/put
            price: float32, # deal price
            volume: int32 # volume
        }
        ```

----------------------------------
#### Futures Top Three Institutional Investors Trading TaiwanFuturesInstitutionalInvestors

- Data range: 2010-11-29 ~ now
- Data update time: **Monday to Friday 18:00**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanFuturesInstitutionalInvestors corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesInstitutionalInvestors)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesInstitutionalInvestors",
                data_id="TX",
                start_date= "2020-04-01",
                end_date= "2020-04-12",
                token = "" # Refer to login to obtain the token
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
            name: str, # product name
            date: str, # date
            institutional_investors: str, # investor type
            long_deal_volume: int32, # long-side trading volume (lots)
            long_deal_amount: int32, # long-side contract amount
            short_deal_volume: int32, # short-side trading volume (lots)
            short_deal_amount: int32, # short-side contract amount
            long_open_interest_balance_volume: int32, # long-side open interest (lots)
            long_open_interest_balance_amount: int32, # long-side open interest contract amount
            short_open_interest_balance_volume: int32, # short-side open interest (lots)
            short_open_interest_balance_amount: int32 # short-side open interest contract amount
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            name: str, # product name
            date: str, # date
            institutional_investors: str, # investor type
            long_deal_volume: int32, # long-side trading volume (lots)
            long_deal_amount: int32, # long-side contract amount
            short_deal_volume: int32, # short-side trading volume (lots)
            short_deal_amount: int32, # short-side contract amount
            long_open_interest_balance_volume: int32, # long-side open interest (lots)
            long_open_interest_balance_amount: int32, # long-side open interest contract amount
            short_open_interest_balance_volume: int32, # short-side open interest (lots)
            short_open_interest_balance_amount: int32 # short-side open interest contract amount
        }
        ```

----------------------------------
#### Options Top Three Institutional Investors Trading TaiwanOptionInstitutionalInvestors

- Data range: 2010-11-29 ~ now
- Data update time: **Monday to Friday 16:00**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanOptionInstitutionalInvestors corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionInstitutionalInvestors)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanOptionInstitutionalInvestors",
                data_id="TX",# "TXO"
                start_date= "2020-04-01",
                end_date= "2020-04-12",
                token = "" # Refer to login to obtain the token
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
            name: str, # product name
            date: str, # date
            call_put: str, # call/put
            institutional_investors: str, # investor type
            long_deal_volume: int32, # long-side trading volume (lots)
            long_deal_amount: int32, # long-side contract amount
            short_deal_volume: int32, # short-side trading volume (lots)
            short_deal_amount: int32, # short-side contract amount
            long_open_interest_balance_volume: int32, # long-side open interest (lots)
            long_open_interest_balance_amount: int32, # long-side open interest contract amount
            short_open_interest_balance_volume: int32, # short-side open interest (lots)
            short_open_interest_balance_amount: int32 # short-side open interest contract amount
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            name: str, # product name
            date: str, # date
            call_put: str, # call/put
            institutional_investors: str, # investor type
            long_deal_volume: int32, # long-side trading volume (lots)
            long_deal_amount: int32, # long-side contract amount
            short_deal_volume: int32, # short-side trading volume (lots)
            short_deal_amount: int32, # short-side contract amount
            long_open_interest_balance_volume: int32, # long-side open interest (lots)
            long_open_interest_balance_amount: int32, # long-side open interest contract amount
            short_open_interest_balance_volume: int32, # short-side open interest (lots)
            short_open_interest_balance_amount: int32 # short-side open interest contract amount
        }
        ```

----------------------------------

#### Futures After-Hours Top Three Institutional Investors Trading TaiwanFuturesInstitutionalInvestorsAfterHours (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 2021-10-12 ~ now
- Data update time: **Monday to Saturday 05:00**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanFuturesInstitutionalInvestorsAfterHours corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesInstitutionalInvestorsAfterHours)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            name: str, # product name
            date: str, # date
            institutional_investors: str, # investor type
            long_deal_volume: int32, # long-side trading volume (lots)
            long_deal_amount: int32, # long-side contract amount
            short_deal_volume: int32, # short-side trading volume (lots)
            short_deal_amount: int32 # short-side contract amount
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            name: str, # product name
            date: str, # date
            institutional_investors: str, # investor type
            long_deal_volume: int32, # long-side trading volume (lots)
            long_deal_amount: int32, # long-side contract amount
            short_deal_volume: int32, # short-side trading volume (lots)
            short_deal_amount: int32 # short-side contract amount
        }
        ```

----------------------------------
#### Options After-Hours Top Three Institutional Investors Trading TaiwanOptionInstitutionalInvestorsAfterHours (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 2021-10-12 ~ now
- Data update time: **Monday to Saturday 05:00**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanOptionInstitutionalInvestorsAfterHours corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionInstitutionalInvestorsAfterHours)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            name: str, # product name
            date: str, # date
            call_put: str, # call/put
            institutional_investors: str, # investor type
            long_deal_volume: int32, # long-side trading volume (lots)
            long_deal_amount: int32, # long-side contract amount
            short_deal_volume: int32, # short-side trading volume (lots)
            short_deal_amount: int32, # short-side contract amount
            long_open_interest_balance_volume: int32, # long-side open interest (lots)
            long_open_interest_balance_amount: int32, # long-side open interest contract amount
            short_open_interest_balance_volume: int32, # short-side open interest (lots)
            short_open_interest_balance_amount: int32 # short-side open interest contract amount
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            name: str, # product name
            date: str, # date
            call_put: str, # call/put
            institutional_investors: str, # investor type
            long_deal_volume: int32, # long-side trading volume (lots)
            long_deal_amount: int32, # long-side contract amount
            short_deal_volume: int32, # short-side trading volume (lots)
            short_deal_amount: int32 # short-side contract amount
        }
        ```

----------------------------------
#### Futures Daily Trading Volume by Dealer TaiwanFuturesDealerTradingVolumeDaily

- Data range: 2021-04-01 ~ now
- Data update time: **Monday to Friday 19:00**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanFuturesDealerTradingVolumeDaily corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesDealerTradingVolumeDaily)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            dealer_code: str, # dealer code
            dealer_name: str, # dealer name
            futures_id: str, # futures code
            volume: int32, # trading volume
            is_after_hour: int32 # after-hours trading
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            dealer_code: str, # dealer code
            dealer_name: str, # dealer name
            futures_id: str, # futures code
            volume: int32, # trading volume
            is_after_hour: int32 # after-hours trading
        }
        ```

----------------------------------
#### Options Daily Trading Volume by Dealer TaiwanOptionDealerTradingVolumeDaily

- Data range: 2021-04-01 ~ now
- Data update time: **Monday to Friday 18:00**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanOptionDealerTradingVolumeDaily corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionDealerTradingVolumeDaily)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            dealer_code: str, # dealer code
            dealer_name: str, # dealer name
            option_id: str, # option code
            volume: int32, # trading volume
            is_after_hour: int32 # after-hours trading
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            dealer_code: str, # dealer code
            dealer_name: str, # dealer name
            option_id: str, # option code
            volume: int32, # trading volume
            is_after_hour: int32 # after-hours trading
        }
        ```

#### Futures Open Interest of Large Traders TaiwanFuturesOpenInterestLargeTraders (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 1998-07-01 ~ now
- Data update time: **Monday to Friday 16:30**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanFuturesOpenInterestLargeTraders corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesOpenInterestLargeTraders)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            name: str, # product name
            contract_type: str, # contract month
            buy_top5_trader_open_interest: int32, # total open interest of top 5 buy-side traders
            buy_top5_trader_open_interest_per: float32, # percentage of top 5 buy-side traders
            buy_top10_trader_open_interest: int32, # total open interest of top 10 buy-side traders
            buy_top10_trader_open_interest_per: float32, # percentage of top 10 buy-side traders
            sell_top5_trader_open_interest: int32, # total open interest of top 5 sell-side traders
            sell_top5_trader_open_interest_per: float32, # percentage of top 5 sell-side traders
            sell_top10_trader_open_interest: int32, # total open interest of top 10 sell-side traders
            sell_top10_trader_open_interest_per: float32, # percentage of top 10 sell-side traders
            market_open_interest: int32, # total market open interest
            buy_top5_specific_open_interest: int32, # total open interest of top 5 buy-side specific institutions
            buy_top5_specific_open_interest_per: float32, # percentage of top 5 buy-side specific institutions
            buy_top10_specific_open_interest: int32, # total open interest of top 10 buy-side specific institutions
            buy_top10_specific_open_interest_per: float32, # percentage of top 10 buy-side specific institutions
            sell_top5_specific_open_interest: int32, # total open interest of top 5 sell-side specific institutions
            sell_top5_specific_open_interest_per: float32, # percentage of top 5 sell-side specific institutions
            sell_top10_specific_open_interest: int32, # total open interest of top 10 sell-side specific institutions
            sell_top10_specific_open_interest_per: float32, # percentage of top 10 sell-side specific institutions
            date: str, # date
            futures_id: str # futures code
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            name: str, # product name
            contract_type: str, # contract month
            buy_top5_trader_open_interest: int32, # total open interest of top 5 buy-side traders
            buy_top5_trader_open_interest_per: float32, # percentage of top 5 buy-side traders
            buy_top10_trader_open_interest: int32, # total open interest of top 10 buy-side traders
            buy_top10_trader_open_interest_per: float32, # percentage of top 10 buy-side traders
            sell_top5_trader_open_interest: int32, # total open interest of top 5 sell-side traders
            sell_top5_trader_open_interest_per: float32, # percentage of top 5 sell-side traders
            sell_top10_trader_open_interest: int32, # total open interest of top 10 sell-side traders
            sell_top10_trader_open_interest_per: float32, # percentage of top 10 sell-side traders
            market_open_interest: int32, # total market open interest
            buy_top5_specific_open_interest: int32, # total open interest of top 5 buy-side specific institutions
            buy_top5_specific_open_interest_per: float32, # percentage of top 5 buy-side specific institutions
            buy_top10_specific_open_interest: int32, # total open interest of top 10 buy-side specific institutions
            buy_top10_specific_open_interest_per: float32, # percentage of top 10 buy-side specific institutions
            sell_top5_specific_open_interest: int32, # total open interest of top 5 sell-side specific institutions
            sell_top5_specific_open_interest_per: float32, # percentage of top 5 sell-side specific institutions
            sell_top10_specific_open_interest: int32, # total open interest of top 10 sell-side specific institutions
            sell_top10_specific_open_interest_per: float32, # percentage of top 10 sell-side specific institutions
            date: str, # date
            futures_id: str # futures code
        }
        ```

----------------------------------

#### Options Open Interest of Large Traders TaiwanOptionOpenInterestLargeTraders (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 1998-07-01 ~ now
- Data update time: **Monday to Friday 16:30**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanOptionOpenInterestLargeTraders corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionOpenInterestLargeTraders)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            contract_type: str, # contract month
            buy_top5_trader_open_interest: int32, # total open interest of top 5 buy-side traders
            buy_top5_trader_open_interest_per: float32, # percentage of top 5 buy-side traders
            buy_top10_trader_open_interest: int32, # total open interest of top 10 buy-side traders
            buy_top10_trader_open_interest_per: float32, # percentage of top 10 buy-side traders
            sell_top5_trader_open_interest: int32, # total open interest of top 5 sell-side traders
            sell_top5_trader_open_interest_per: float32, # percentage of top 5 sell-side traders
            sell_top10_trader_open_interest: int32, # total open interest of top 10 sell-side traders
            sell_top10_trader_open_interest_per: float32, # percentage of top 10 sell-side traders
            market_open_interest: int32, # total market open interest
            buy_top5_specific_open_interest: int32, # total open interest of top 5 buy-side specific institutions
            buy_top5_specific_open_interest_per: float32, # percentage of top 5 buy-side specific institutions
            buy_top10_specific_open_interest: int32, # total open interest of top 10 buy-side specific institutions
            buy_top10_specific_open_interest_per: float32, # percentage of top 10 buy-side specific institutions
            sell_top5_specific_open_interest: int32, # total open interest of top 5 sell-side specific institutions
            sell_top5_specific_open_interest_per: float32, # percentage of top 5 sell-side specific institutions
            sell_top10_specific_open_interest: int32, # total open interest of top 10 sell-side specific institutions
            sell_top10_specific_open_interest_per: float32, # percentage of top 10 sell-side specific institutions
            date: str, # date
            put_call: str, # call/put
            name: str, # product name
            option_id: str # option code
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            contract_type: str, # contract month
            buy_top5_trader_open_interest: int32, # total open interest of top 5 buy-side traders
            buy_top5_trader_open_interest_per: float32, # percentage of top 5 buy-side traders
            buy_top10_trader_open_interest: int32, # total open interest of top 10 buy-side traders
            buy_top10_trader_open_interest_per: float32, # percentage of top 10 buy-side traders
            sell_top5_trader_open_interest: int32, # total open interest of top 5 sell-side traders
            sell_top5_trader_open_interest_per: float32, # percentage of top 5 sell-side traders
            sell_top10_trader_open_interest: int32, # total open interest of top 10 sell-side traders
            sell_top10_trader_open_interest_per: float32, # percentage of top 10 sell-side traders
            market_open_interest: int32, # total market open interest
            buy_top5_specific_open_interest: int32, # total open interest of top 5 buy-side specific institutions
            buy_top5_specific_open_interest_per: float32, # percentage of top 5 buy-side specific institutions
            buy_top10_specific_open_interest: int32, # total open interest of top 10 buy-side specific institutions
            buy_top10_specific_open_interest_per: float32, # percentage of top 10 buy-side specific institutions
            sell_top5_specific_open_interest: int32, # total open interest of top 5 sell-side specific institutions
            sell_top5_specific_open_interest_per: float32, # percentage of top 5 sell-side specific institutions
            sell_top10_specific_open_interest: int32, # total open interest of top 10 sell-side specific institutions
            sell_top10_specific_open_interest_per: float32, # percentage of top 10 sell-side specific institutions
            date: str, # date
            put_call: str, # call/put
            name: str, # product name
            option_id: str # option code
        }
        ```

----------------------------------
#### Futures Spread Trading Quote Table TaiwanFuturesSpreadTrading (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 2007-10-08 ~ now
- Data update time: **Monday to Friday every 3 hours**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanFuturesSpreadTrading corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesSpreadTrading)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            futures_id: str, # futures code
            contract_date: str, # contract month
            open: float64, # open price
            max: float64, # max price
            min: float64, # min price
            close: float64, # close price
            best_bid: float64, # best bid price
            best_ask: float64, # best ask price
            historical_max: float64, # historical max price
            historical_min: float64, # historical min price
            spread_to_spread_volume: float64, # spread-to-spread trading volume
            spread_to_single_volume: float64, # spread-to-single trading volume
            trading_session: str # trading session
        }
        ```

----------------------------------
#### Futures Final Settlement Price TaiwanFuturesFinalSettlementPrice (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 1998-09-17 ~ now
- Data update time: **Monday to Friday every 3 hours**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanFuturesFinalSettlementPrice corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanFuturesFinalSettlementPrice)

??? note "Futures type `futures_type` and data range by futures category"
    - `index`: stock index futures (e.g. TX)
    - `stock`: single stock futures, from 2010-01 (the first contract month is 2010-02)
    - `commodity`: commodity futures
    - `fx`: currency futures — RHF and RTF from 2015-08-19; XEF and XJF from 2016-12-21; XBF and XAF from 2018-03-21
    - `interest_rate`: interest rate futures — CPF (30-day commercial paper interest rate futures) 2003-01-16 ~ 2013-06-19, GBF (10-year government bond futures) 2004-03-10 ~ 2019-09-11

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # expiration date
            contract_month: str, # contract month
            futures_type: str, # futures type (index/stock/commodity/fx/interest_rate)
            futures_id: str, # futures code
            futures_name: str, # futures name
            settlement_price: float64, # final settlement price
            underlying_code: str, # underlying security code
            notional_value: float64 # notional contract value
        }
        ```

----------------------------------

#### Options Final Settlement Price TaiwanOptionFinalSettlementPrice (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 2001-01-01 ~ now
- Data update time: **Monday to Friday every 3 hours**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanOptionFinalSettlementPrice corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionFinalSettlementPrice)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # expiration date
            contract_month: str, # contract month
            option_type: str, # option type (index/stock)
            option_id: str, # option code
            option_name: str, # option name
            settlement_price: float64, # final settlement price
            underlying_code: str, # underlying security code
            notional_value: float64 # notional contract value
        }
        ```

----------------------------------
#### TAIEX Options Volatility Index TaiwanOptionVix (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 2026-03-01 ~ now
- Data update time: **Monday to Saturday, 18:00**. The actual update time is based on the API data.
- Data maintenance log: [View past TaiwanOptionVix corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanOptionVix)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
        |  0 | 2024-06-01 | 09:00:00 | 37.12 |
        |  1 | 2024-06-01 | 12:07:45 | 36.05 |
        |  2 | 2024-06-01 | 12:08:00 | 36.04 |
    === "Schema"
        ```
        {
            date: str, # date
            time: str, # time
            vix: float64 # volatility index
        }
        ```

----------------------------------
#### Futures Block Trading Daily Report TaiwanFuturesBlockTradingDailyReport (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Buy and sell volume of futures block trades by futures dealer, for each contract and price
- Data range: 2026-12-24 ~ now
- Each request returns one day of data: only `start_date` is required, and `end_date` is not needed
- `data_id` is the futures code (e.g. `TX`) and is optional; omit it to get all products for that day

??? note "How to read this data"
    - Each row is one futures dealer's total for one contract at one price, not an individual trade. When several dealers buy or sell at the same price, the data does not show who traded with whom.
    - Rows whose `dealer_code` ends in `999` and whose `dealer_name` contains 「自營」 are the futures dealer's proprietary trades. Other rows should not be treated as the dealer's own positions.
    - Days without block trades have no data.

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_futures_block_trading_daily_report(
            futures_id='TX', # optional; omit it to get all products for that day
            date='2026-12-24',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesBlockTradingDailyReport",
            "data_id": "TX", # optional; omit it to get all products for that day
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
        token = "" # Refer to login to obtain the token
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesBlockTradingDailyReport",
                data_id="TX", # optional; omit it to get all products for that day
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
            date: str, # trading date
            futures_id: str, # futures code, e.g. TX
            contract_date: str, # contract month, e.g. 202701
            price: float64, # trade price
            dealer_code: str, # futures dealer code, 7 characters, e.g. F002000
            dealer_name: str, # futures dealer name (in Chinese)
            buy: int64, # buy volume (contracts)
            sell: int64, # sell volume (contracts)
            trading_session: str # trading session: position = regular session, after_market = after-hours session
        }
        ```
    === "Fields"
        | Field | Type | Description |
        |:---|:---|:---|
        | `date` | str | trading date |
        | `futures_id` | str | futures code, e.g. TX |
        | `contract_date` | str | contract month, e.g. 202701 |
        | `price` | float64 | trade price |
        | `dealer_code` | str | futures dealer code, 7 characters, e.g. F002000 |
        | `dealer_name` | str | futures dealer name (in Chinese) |
        | `buy` | int64 | buy volume (contracts) |
        | `sell` | int64 | sell volume (contracts) |
        | `trading_session` | str | trading session: `position` = regular session, `after_market` = after-hours session |

----------------------------------
#### Options Block Trading Daily Report TaiwanOptionBlockTradingDailyReport (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Buy and sell volume of options block trades by futures dealer, for each contract and price
- Data range: 2026-12-24 ~ now
- Each request returns one day of data: only `start_date` is required, and `end_date` is not needed
- `data_id` is the option code (e.g. `TXO`) and is optional; omit it to get all products for that day

??? note "How to read this data"
    - Each row is one futures dealer's total for one contract at one price, not an individual trade. When several dealers buy or sell at the same price, the data does not show who traded with whom.
    - Rows whose `dealer_code` ends in `999` and whose `dealer_name` contains 「自營」 are the futures dealer's proprietary trades. Other rows should not be treated as the dealer's own positions.
    - Days without block trades have no data.

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_option_block_trading_daily_report(
            option_id='TXO', # optional; omit it to get all products for that day
            date='2026-12-24',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to login to obtain the token
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanOptionBlockTradingDailyReport",
            "data_id": "TXO", # optional; omit it to get all products for that day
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
        token = "" # Refer to login to obtain the token
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanOptionBlockTradingDailyReport",
                data_id="TXO", # optional; omit it to get all products for that day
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
            date: str, # trading date
            option_id: str, # option code, e.g. TXO
            contract_date: str, # contract month, e.g. 202701
            strike_price: float64, # strike price
            call_put: str, # call or put
            price: float64, # trade price
            dealer_code: str, # futures dealer code, 7 characters, e.g. F002000
            dealer_name: str, # futures dealer name (in Chinese)
            buy: int64, # buy volume (contracts)
            sell: int64, # sell volume (contracts)
            trading_session: str # trading session: position = regular session, after_market = after-hours session
        }
        ```
    === "Fields"
        | Field | Type | Description |
        |:---|:---|:---|
        | `date` | str | trading date |
        | `option_id` | str | option code, e.g. TXO |
        | `contract_date` | str | contract month, e.g. 202701 |
        | `strike_price` | float64 | strike price |
        | `call_put` | str | `call` or `put` |
        | `price` | float64 | trade price |
        | `dealer_code` | str | futures dealer code, 7 characters, e.g. F002000 |
        | `dealer_name` | str | futures dealer name (in Chinese) |
        | `buy` | int64 | buy volume (contracts) |
        | `sell` | int64 | sell volume (contracts) |
        | `trading_session` | str | trading session: `position` = regular session, `after_market` = after-hours session |

----------------------------------
#### Futures Underlying Price and Basis TaiwanFuturesBasis (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- For each futures contract: the closing price of its underlying (spot), the futures settlement price, and the basis between them in price and percentage terms
- `basis` = underlying closing price − futures settlement price; `basis_per` = basis ÷ underlying closing price × 100 (%)
- Data range: 1999-01-05 ~ now (see below for the start date of each product)
- Data update time: **Monday to Friday 22:00**. The actual update time is based on the API data.
- `data_id` is the futures code (e.g. `TX`, `CDF`) and is optional; omit it to get all futures for `start_date` only
- Prices and basis are in index points (index futures) or TWD (single stock futures)

??? note "Sign of the basis and how it is calculated"
    - When futures trade above spot (a premium, called 「正價差」 in the Taiwan market), `basis` is **negative**. When futures trade below spot (a discount, 「逆價差」), it is positive.
    - The futures price is the settlement price; on the expiration day it is the final settlement price.
    - The spot market closes at 13:30 and futures close at 13:45, so the basis includes price changes between the two. To compare prices at the same moment, calculate it from minute K data.
    - There is no row for a day on which the underlying or the futures contract has no price.

??? note "Products covered and start dates"
    | Futures code | Underlying | Underlying code `underlying_id` | Start date |
    |:---|:---|:---|:---|
    | `TX`, `MTX`, `TMF` | TAIEX | `TAIEX` | 1999-01-05 |
    | `TE`, `ZEF` | Electronics index | `Electronic` | 2005-01-03 |
    | `TF`, `ZFF` | Finance and insurance index | `FinancialInsurance` | 2005-01-03 |
    | `GTF` | TPEx index | `TPEx` | 2007-10-08 |
    | `XIF` | Non-finance non-electronics index | `NonFinanceNonElectronicsSubIndex` | 2007-10-08 |
    | Single stock futures (including ETFs, e.g. `CDF`) | Stock or ETF | Stock code (e.g. `2330`) | 2010-01-25 |

    - Where a row lists several codes, the start date is for the first one. The others (e.g. `MTX`) and individual single stock futures start from their own listing dates.
    - Monthly and weekly contracts are included, for the regular session only.
    - Not included: adjusted contracts (e.g. `CD1`), spread combinations, the after-hours session, and futures on foreign indices, currencies and commodities.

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
        token = "" # Refer to login to obtain the token
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFuturesBasis",
            "data_id": "TX", # optional; omit it to get all futures for start_date only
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
        token = "" # Refer to login to obtain the token
        url = 'https://api.finmindtrade.com/api/v4/data'
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanFuturesBasis",
                data_id="TX", # optional; omit it to get all futures for start_date only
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
            date: str, # trading date
            futures_id: str, # futures code, e.g. TX, CDF
            contract_date: str, # contract month, e.g. 202701, 202701W1
            underlying_id: str, # underlying code, e.g. TAIEX, 2330
            underlying_price: float64, # underlying closing price (spot close of the day)
            settlement_price: float64, # futures settlement price; final settlement price on the expiration day
            basis: float64, # basis: underlying closing price − futures settlement price
            basis_per: float64 # basis percentage (%): basis ÷ underlying closing price × 100
        }
        ```
    === "Fields"
        | Column | Type | Description |
        |:---|:---|:---|
        | `date` | str | trading date |
        | `futures_id` | str | futures code, e.g. TX, CDF |
        | `contract_date` | str | contract month, e.g. 202701, 202701W1 |
        | `underlying_id` | str | underlying code, e.g. TAIEX, 2330 |
        | `underlying_price` | float64 | underlying closing price (spot close of the day) |
        | `settlement_price` | float64 | futures settlement price; final settlement price on the expiration day |
        | `basis` | float64 | basis: underlying closing price − futures settlement price |
        | `basis_per` | float64 | basis percentage (%): basis ÷ underlying closing price × 100 |

----------------------------------
