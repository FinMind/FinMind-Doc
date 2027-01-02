
For other Taiwan data, we have 4 datasets, as listed below:

- [Related News Table TaiwanStockNews](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#related-news-table-taiwanstocknews)
- [Taiwan Monthly Business Indicator Table TaiwanBusinessIndicator](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#taiwan-monthly-business-indicator-table-taiwanbusinessindicator-only-available-to-backersponsor-members)
- [Per-Company Industry Chain TaiwanStockIndustryChain](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#per-company-industry-chain-taiwanstockindustrychain-only-available-to-backersponsor-members)
- [Taiwan Gold Spot Daily Price TaiwanGoldSpotPrice](https://finmind.github.io/en/tutor/TaiwanMarket/Others/#taiwan-gold-spot-daily-price-taiwangoldspotprice)


#### Related News Table TaiwanStockNews

(Because the data volume is large, only one day's worth of data is returned per request.)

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
        token = "" # See login section to obtain a token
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
        token = "" # See login section to obtain a token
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
            date: str, # date
            stock_id: str, # stock code
            link: str, # link
            source: str, # source
            title: str # title
        }
        ```

#### Taiwan Monthly Business Indicator Table TaiwanBusinessIndicator (only available to [backer/sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 1982-01-01 ~ now
- Data maintenance log: [View past TaiwanBusinessIndicator corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanBusinessIndicator)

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
        token = "" # See login section to obtain a token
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
        token = "" # See login section to obtain a token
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
            date: str, # date
            leading: float32, # leading composite indicator
            leading_notrend: float32, # leading indicator excluding trend
            coincident: float32, # coincident composite indicator
            coincident_notrend: float32, # coincident indicator excluding trend
            lagging: float32, # lagging composite indicator
            lagging_notrend: float32, # lagging indicator excluding trend
            monitoring: float32, # business indicator composite score
            monitoring_color: str # business indicator signal
        }
        ```

#### Per-Company Industry Chain TaiwanStockIndustryChain (only available to [backer/sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)


- Data maintenance log: [View past TaiwanStockIndustryChain corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockIndustryChain)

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
        token = "" # See login section to obtain a token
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
        token = "" # See login section to obtain a token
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
            stock_id: str, # stock code
            industry: str, # industry
            sub_industry: str, # sub-industry
            date: str # update date
        }
        ```


----------------------------------
#### Taiwan Gold Spot Daily Price TaiwanGoldSpotPrice

- Provides daily quotes of gold spot traded on the Taipei Exchange (TPEx), including the highest, lowest and average traded prices, trading volume, and number of trades
- Gold spot codes (`data_id`): `AU9901` (Bank of Taiwan gold), `AU9902` (First Bank gold)
- Data range: 2015-01-05 ~ now
- Data update time: **Monday to Friday 17:30**. The actual update time is based on the API data.
- Data source: Securities and Futures Bureau, Financial Supervisory Commission (Taipei Exchange), under the [Open Government Data License, version 1.0](https://data.gov.tw/en/license)

??? note "Prices are in TWD per mace, and volume is in mace"
    - All price columns (`max`, `min`, `average_price`) are in **TWD per mace (台錢)**, where 1 mace = 3.75 grams. Divide by 3.75 to get the price per gram
    - `Trading_Volume` is in **mace**. Multiply by 3.75 to get grams
    - The trading unit of gold spot changed from tael (台兩) to mace on 2025-10-01. Volumes before 2025-10-01 have been converted to mace (1 tael = 10 mace), so the unit is consistent over the whole period

    This differs from the unit used in [GoldPrice](https://finmind.github.io/en/tutor/Materials/) (international gold price), so convert before comparing.

??? note "No closing price; days without trades are 0"
    - The source does not provide opening or closing prices, so this dataset presents each day with the highest, lowest and average traded prices. Trading value is not provided either
    - When there is no trade on the day, `max`, `min`, `average_price`, `Trading_Volume` and `Trading_turnover` are all `0`. If you only need rows with trades, filter with `Trading_Volume > 0`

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            stock_id: str, # gold spot code: AU9901 (Bank of Taiwan gold), AU9902 (First Bank gold)
            max: float64, # highest trade price of the day (TWD per mace); 0 if no trade
            min: float64, # lowest trade price of the day (TWD per mace); 0 if no trade
            average_price: float64, # average trade price of the day (TWD per mace); 0 if no trade
            Trading_Volume: int64, # trading volume in mace (1 mace = 3.75 g); volumes before 2025-10-01 converted to mace
            Trading_turnover: int64 # number of trades
        }
        ```

#### Fetch all data for a specific date at once (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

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
        token = "" # Refer to login to obtain the token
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
        token = "" # Refer to login to obtain the token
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
            date: str, # date
            stock_id: str, # gold spot code: AU9901 (Bank of Taiwan gold), AU9902 (First Bank gold)
            max: float64, # highest trade price of the day (TWD per mace); 0 if no trade
            min: float64, # lowest trade price of the day (TWD per mace); 0 if no trade
            average_price: float64, # average trade price of the day (TWD per mace); 0 if no trade
            Trading_Volume: int64, # trading volume in mace (1 mace = 3.75 g); volumes before 2025-10-01 converted to mace
            Trading_turnover: int64 # number of trades
        }
        ```
