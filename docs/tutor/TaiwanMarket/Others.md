
在台灣其他資料，我們擁有 5 種資料集，如下:

- [相關新聞表 TaiwanStockNews](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwanstocknews)
- [台灣每月景氣對策信號表 TaiwanBusinessIndicator](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwanbusinessindicator-backersponsor)
- [個體公司所屬產業鏈 TaiwanStockIndustryChain](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwanstockindustrychain-backersponsor)
- [台灣黃金現貨日成交資訊 TaiwanGoldSpotPrice](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwangoldspotprice)
- [台灣利率 TaiwanInterestRate](https://finmind.github.io/tutor/TaiwanMarket/Others/#taiwaninterestrate)


#### 相關新聞表 TaiwanStockNews

(由於資料量過大，單次請求只提供一天資料)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            link: str, # 連結
            source: str, # 來源
            title: str # 標題
        }
        ```

#### 台灣每月景氣對策信號表 TaiwanBusinessIndicator (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：1982-01-01 ~ now
- 資料維護紀錄：[查看 TaiwanBusinessIndicator 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanBusinessIndicator)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            leading: float32, # 領先指標綜合指數
            leading_notrend: float32, # 領先指標不含趨勢指數
            coincident: float32, # 同時指標綜合指數
            coincident_notrend: float32, # 同時指標不含趨勢指數
            lagging: float32, # 落後指標綜合指數
            lagging_notrend: float32, # 落後指標不含趨勢指數
            monitoring: float32, # 景氣對策信號綜合分數
            monitoring_color: str # 景氣對策信號
        }
        ```

#### 個體公司所屬產業鏈 TaiwanStockIndustryChain (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)


- 資料維護紀錄：[查看 TaiwanStockIndustryChain 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockIndustryChain)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            industry: str, # 所屬產業
            sub_industry: str, # 子類別
            date: str # 更新日期
        }
        ```


----------------------------------
#### 台灣黃金現貨日成交資訊 TaiwanGoldSpotPrice

- 提供櫃買中心黃金現貨每日行情，包含最高價、最低價、成交均價、成交量、成交筆數
- 黃金現貨代號（`data_id`）：`AU9901` 臺銀金、`AU9902` 一銀金
- 資料區間：2015-01-05 ~ now
- 資料更新時間 **星期一至五 17:30**，實際更新時間以 API 資料為主
- 資料來源：金融監督管理委員會證券期貨局（櫃買中心），依[政府資料開放授權條款第 1 版](https://data.gov.tw/license)

??? note "價格單位是「元／台錢」，成交量單位是「台錢」"
    - 所有價格欄位（`max`、`min`、`average_price`）皆為**新臺幣元／台錢**，1 台錢 = 3.75 公克。換算每公克價格請除以 3.75
    - `Trading_Volume`（成交量）單位為**台錢**，換算公克請乘以 3.75
    - 黃金現貨交易單位自 2025-10-01 起由台兩改為台錢，2025-10-01 以前的成交量已換算成台錢（1 台兩 = 10 台錢），全期單位一致

    這與[黃金價格 GoldPrice](https://finmind.github.io/tutor/Materials/)（國際金價）的計價單位不同，比對時請先換算。

??? note "不提供收盤價；無成交日為 0"
    - 資料來源未提供開盤價與收盤價，本資料集以最高價、最低價、成交均價呈現當日行情；亦不提供成交金額
    - 當日無成交時，`max`、`min`、`average_price`、`Trading_Volume`、`Trading_turnover` 皆為 `0`。若只需要有成交的資料，請以 `Trading_Volume > 0` 篩選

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 黃金現貨代號，AU9901 臺銀金、AU9902 一銀金
            max: float64, # 最高價，當日成交最高價（元／台錢），當日無成交為 0
            min: float64, # 最低價，當日成交最低價（元／台錢），當日無成交為 0
            average_price: float64, # 成交均價（元／台錢），當日無成交為 0
            Trading_Volume: int64, # 成交量，單位：台錢（1 台錢 = 3.75 公克），2025-10-01 以前已換算為台錢
            Trading_turnover: int64 # 成交筆數
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 黃金現貨代號，AU9901 臺銀金、AU9902 一銀金
            max: float64, # 最高價，當日成交最高價（元／台錢），當日無成交為 0
            min: float64, # 最低價，當日成交最低價（元／台錢），當日無成交為 0
            average_price: float64, # 成交均價（元／台錢），當日無成交為 0
            Trading_Volume: int64, # 成交量，單位：台錢（1 台錢 = 3.75 公克），2025-10-01 以前已換算為台錢
            Trading_turnover: int64 # 成交筆數
        }
        ```

----------------------------------
#### 台灣利率 TaiwanInterestRate

- 提供台灣的銀行定期存款利率與貨幣市場利率，共 9 種，單位為年利率（%）
- `data_id` 為利率種類 `rate_type`（例：`TimeDeposit`、`InterbankCall`），可省略；省略時回傳日期區間內的全部利率種類
- 資料區間：1987-05-31 ~ now（定期存款自 2001-01-31 起，各利率種類起始日見下方說明）
- 資料更新時間 **每月（次月公布）**，實際更新時間以 API 資料為主
- 資料來源：中央銀行，依[政府資料開放授權條款第 1 版](https://data.gov.tw/license)
- 各國央行的政策利率請參考[利率資料表 InterestRate](https://finmind.github.io/tutor/InterestRate/#interestrate)

??? note "利率種類、天期與起始日"
    | `rate_type` | 利率種類 | 天期 `tenor` | 資料區間 |
    |:---|:---|:---|:---|
    | `TimeDeposit` | 定期存款 | `1M` `3M` `6M` `9M` `1Y` `2Y` `3Y` | 2001-01 ~ now |
    | `InterbankCall` | 金融業拆款 | `ALL` | 1991-10 ~ now |
    | `CommercialPaperPrimary` | 商業本票（初級市場） | `1-30D` `31-90D` `91-180D` | 1987-05 ~ now |
    | `CommercialPaperSecondary` | 商業本票（次級市場） | `1-30D` `31-90D` `91-180D` | 1987-05 ~ now |
    | `NegotiableCDSecondary` | 可轉讓定期存單（次級市場） | `1-90D` `91-180D` | 1987-05 ~ now |
    | `BankersAcceptanceSecondary` | 銀行承兌匯票（次級市場） | `1-30D` `31-90D` `91-180D` | 1987-05 ~ 2020-05 |
    | `TreasuryBillPrimary` | 國庫券（初級市場） | `1-91D` `92-182D` `183-364D` | 1987-09 ~ now |
    | `TreasuryBillSecondary` | 國庫券（次級市場） | `1-30D` `31-91D` `92-182D` | 2003-01 ~ now |
    | `BondRepoSecondary` | 公債附條件交易（次級市場） | `1-30D` `31-90D` `91-180D` | 1998-01 ~ now |

    - 天期：`M` 為月、`Y` 為年、`D` 為天；拆款不分天期，為 `ALL`。
    - 定期存款的 `institution` 為銀行名稱，`rate_method` 為固定利率 `fixed` 或機動利率 `floating`；其他利率的 `institution` 為 `市場`，`rate_method` 為空字串。

??? note "使用前請注意：公布時間、利率口徑與缺值"
    - **次月才公布**：`date` 是資料月份的最後一天，不是公布日。例如 2026-11-30 的資料在 2026-12 才公布。回測時請使用前一個月的值；若當時前一個月的值還沒公布，請再往前一個月，避免用到尚未公開的資料。
    - **利率口徑**：定期存款是月底的牌告利率，拆款是當月平均，這兩項由數值比對得出。其他市場利率的口徑，來源沒有說明。
    - **銀行名單**：定期存款為五大銀行。2008-11 名單更換，`彰化銀行`提供到 2008-11，`土地銀行`自 2008-11 起提供，這個月兩家都有資料；`臺灣銀行`、`合作金庫`、`第一銀行`、`華南銀行`全期都有。自行計算平均時，請留意名單變動。
    - **沒有報價就沒有該列**：沒有報價的月份不會補 0。國庫券不是每個月都有資料，不適合當作連續序列。

??? note "常見用途"
    - 台股三因子模型：常用第一銀行一年期固定利率定期存款（`TimeDeposit`、`第一銀行`、`1Y`、`fixed`）。
    - 選擇權評價：常用次級市場 30 天內的商業本票（`CommercialPaperSecondary`、`1-30D`）。
    - 表中皆為年利率（%），用於月報酬或日報酬時請先換算。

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
        # 第一銀行、一年期、固定利率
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
        token = "" # 參考登入，獲取金鑰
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
        # 第一銀行、一年期、固定利率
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
        token = "" # 參考登入，獲取金鑰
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
        # 第一銀行、一年期、固定利率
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
            date: str, # 日期（資料月份最後一天）
            rate_type: str, # 利率種類
            institution: str, # 機構，銀行名稱；市場利率為「市場」
            tenor: str, # 天期
            rate_method: str, # 計息方式，定存為 fixed／floating；市場利率為空字串
            annual_rate: float64 # 年利率（%）
        }
        ```
    === "欄位說明"
        | 欄位 | 型別 | 說明 |
        |:---|:---|:---|
        | `date` | str | 日期（資料月份最後一天） |
        | `rate_type` | str | 利率種類 |
        | `institution` | str | 機構，銀行名稱；市場利率為「市場」 |
        | `tenor` | str | 天期 |
        | `rate_method` | str | 計息方式，定存為 fixed／floating；市場利率為空字串 |
        | `annual_rate` | float64 | 年利率（%） |

#### 不帶 data_id，一次拿全部利率種類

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期（資料月份最後一天）
            rate_type: str, # 利率種類
            institution: str, # 機構，銀行名稱；市場利率為「市場」
            tenor: str, # 天期
            rate_method: str, # 計息方式，定存為 fixed／floating；市場利率為空字串
            annual_rate: float64 # 年利率（%）
        }
        ```
    === "欄位說明"
        | 欄位 | 型別 | 說明 |
        |:---|:---|:---|
        | `date` | str | 日期（資料月份最後一天） |
        | `rate_type` | str | 利率種類 |
        | `institution` | str | 機構，銀行名稱；市場利率為「市場」 |
        | `tenor` | str | 天期 |
        | `rate_method` | str | 計息方式，定存為 fixed／floating；市場利率為空字串 |
        | `annual_rate` | float64 | 年利率（%） |
