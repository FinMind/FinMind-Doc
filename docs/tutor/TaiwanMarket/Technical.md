在台股技術面，我們擁有 22 種資料集，如下:

- [台股總覽 TaiwanStockInfo](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockinfo)
- [產業類別歷程 TaiwanStockIndustryCategoryHistory](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockindustrycategoryhistory)
- [台股總覽(含權證) TaiwanStockInfoWithWarrant](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockinfowithwarrant)
- [台股權證標的對照表 TaiwanStockInfoWithWarrantSummary](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockinfowithwarrantsummary-sponsor)
- [台股交易日 TaiwanStockTradingDate](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstocktradingdate)
- [台灣股價資料表 TaiwanStockPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockprice)
- [盤後定價交易 TaiwanStockAfterHoursFixedPriceTrading](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockafterhoursfixedpricetrading)
- [台股週 K 資料表 TaiwanStockWeekPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockweekprice-backersponsor)
- [台股月 K 資料表 TaiwanStockMonthPrice](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockmonthprice-backersponsor)
- [台灣還原股價資料表 TaiwanStockPriceAdj](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpriceadj-backersponsor)
- [台灣股價歷史逐筆資料表 TaiwanStockPriceTick](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricetick-backersponsor)
- [台灣個股PER、PBR資料表 TaiwanStockPER](https://finmind.github.io/tutor/TaiwanMarket/Technical/#perpbr-taiwanstockper)
- [每5秒委託成交統計 TaiwanStockStatisticsOfOrderBookAndTrade](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockstatisticsoforderbookandtrade)
- [台股加權指數 TaiwanVariousIndicators5Seconds](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanvariousindicators5seconds)
- [當日沖銷交易標的及成交量值 TaiwanStockDayTrading](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockdaytrading)
- [加權、櫃買報酬指數 TaiwanStockTotalReturnIndex](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstocktotalreturnindex)
- [台灣個股十年線資料表 TaiwanStock10Year](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstock10year-backersponsor)
- [台股分 K 資料表 TaiwanStockKBar](https://finmind.github.io/tutor/TaiwanMarket/Technical/#k-taiwanstockkbar-sponsor)
- [每 5 秒指數統計 TaiwanStockEvery5SecondsIndex](https://finmind.github.io/tutor/TaiwanMarket/Technical/#5-taiwanstockevery5secondsindex-backersponsor)
- [台股暫停交易公告 TaiwanStockSuspended](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstocksuspended-backersponsor)
- [暫停先賣後買當沖預告表 TaiwanStockDayTradingSuspension](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockdaytradingsuspension-backersponsor)
- [每日漲跌停價 TaiwanStockPriceLimit](https://finmind.github.io/tutor/TaiwanMarket/Technical/#taiwanstockpricelimit-backersponsor)


----------------------------------
#### 台股總覽 TaiwanStockInfo

- 這張資料表主要是列出台灣所有，上市、上櫃、興櫃，的股票名稱，代碼和產業類別！
- 資料更新時間 **每天 1:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockInfo 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockInfo)

??? note "轉板的股票會保留多列：請取 `date` 最新的那一列作為目前市場別"
    同一檔股票若曾由興櫃轉上市 / 上櫃，本表會同時保留 `emerging` 與 `twse` / `tpex` 兩列；`emerging` 那列的 `date` 停在該股離開興櫃的日期，`twse` / `tpex` 那列的 `date` 才是當日。因此**直接用 `type == "emerging"` 篩選會把已轉板的個股一起選進來**，請取同一 `stock_id` 中 `date` 最新的那一列。此點在使用 `TaiwanStockPriceTick`、`TaiwanStockKBar` 時特別重要，因為這兩張表的 `volume` 單位依市場別而異（上市 / 上櫃為「張」、興櫃為「股」）。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            industry_category: str, # 產業別
            stock_id: str, # 股票代碼
            stock_name: str, # 股票名稱
            type: str, # 市場別
            date: str # 更新日期
        }
        ```


----------------------------------
#### 產業類別歷程 TaiwanStockIndustryCategoryHistory

- 提供台灣上市、上櫃、興櫃股票的產業類別變更歷程：每檔股票在哪段期間屬於哪個產業別。
- 資料區間：2016-01-26 ~ now（上市、上櫃自 2016-01-26 起；興櫃自 2018-07-19 起）
- 資料更新時間 **星期一至五 19:00**，實際更新時間以 API 資料為主
- 資料來源：證交所 ISIN 一覽表（歷史時點取自網頁封存）
- `data_id`（股票代號）可不帶，不帶時回傳全部股票的歷程；本表沒有日期篩選，`start_date` 可不帶。
- `TaiwanStockInfo` 只保留每檔股票的現行分類；要查某個時點當時的產業別，請用本表。

??? note "期間的意義：`start_date`、`end_date` 是觀察到的日期，不是官方生效日"
    每一列代表同一檔股票連續觀察到相同市場別（`type`）與產業別（`industry_category`）的一段期間，`seq` 由 0 起依時間排序。`start_date` 是該段第一次觀察到的日期、`end_date` 是該段最後一次觀察到的日期，因此**實際變更日落在「上一段 `end_date` 之後、這一段 `start_date` 之前（含）」**。

    - 每檔股票最後一段的 `end_date` 等於最新觀察日，該段即為現行分類。
    - 早期的觀察時點間隔數週到 2 年不等，變更日只能確定落在上述區間內；上線後每個交易日更新，之後的變更可精確到 1 個交易日。
    - 第一段的 `start_date` 是最早觀察日（上市、上櫃 2016-01-26，興櫃 2018-07-19），不代表該分類從這天才開始。
    - 產業別保留官方原文，官方類別更名（例如 2023-07-03 起「觀光事業」改為「觀光餐旅」）也會切出新的一段；轉換市場別（例如上櫃轉上市）同樣會切出新的一段。
    - 範例：2340 由「光電業」改為「半導體業」、9930 由「其他業」改為「綠能環保」。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            seq: int64, # 期間序號（0 起，依時間排序）
            stock_name: str, # 股票名稱（該段最後一次觀察到的名稱）
            type: str, # 市場別：twse 上市 / tpex 上櫃 / emerging 興櫃
            industry_category: str, # 產業別（官方原文）
            start_date: str, # 該段第一次觀察到的日期
            end_date: str # 該段最後一次觀察到的日期
        }
        ```


----------------------------------
#### 台股總覽(含權證) TaiwanStockInfoWithWarrant

- 這張資料表主要是列出台灣所有，上市、上櫃、興櫃，的股票、權證名稱，代碼和產業類別！
- 資料量超過 5 萬筆
- 資料更新時間 **每天 1:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockInfoWithWarrant 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockInfoWithWarrant)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            industry_category: str, # 產業別
            stock_id: str, # 股票代碼
            stock_name: str, # 股票名稱
            type: str, # 市場別
            date: str # 更新日期
        }
        ```

----------------------------------
#### 台股權證標的對照表 TaiwanStockInfoWithWarrantSummary(只限 [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)

- 提供權證標的對照表。( 由於包含權證資料，資料量大，約需等一分鐘時間。 )
- 涵蓋**上市 (TWSE) 與上櫃 (TPEX)** 權證的標的（母股 `target_stock_id`）對照；上櫃權證的標的對照歷史回溯至 **2011-01-03**，可用母股代碼反查其對應權證（含已到期、代碼重用的歷史權證）。
- 資料更新時間 **每天 1:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockInfoWithWarrantSummary 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockInfoWithWarrantSummary)

??? note "同一檔權證代號可能對應不同的標的母股"
    權證有到期日，**同一個權證代號 (`stock_id`) 到期下市後，該代號會被回收、重新發行給掛在不同母股的新權證**。因此同一個 `stock_id` 在本資料表中可能出現多筆，各自對應到不同的標的母股 (`target_stock_id`)，並有各自的 `date`（上市日期）與 `end_date`（最後交易日）。

    判斷某個權證代號在特定日期對應哪一檔母股時，請以**「查詢日期落在該筆的 `date` ～ `end_date` 區間內」**為準；不同時期的同代號權證會因區間不重疊而自然區分。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.taiwan_stock_info_with_warrant_summary(
            stock_id='2330', # 可不帶參數
            start_date='2020-04-06', # 可不帶參數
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
            "dataset": "TaiwanStockInfoWithWarrantSummary",
            "data_id": "2330",# 可不帶參數
            "start_date": "2020-04-06",# 可不帶參數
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
                dataset = "TaiwanStockInfoWithWarrantSummary",
                data_id = "2330",# 可不帶參數
                start_date = "2020-04-06"# 可不帶參數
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
            stock_id: str, # 股票代碼
            date: str, # 上市日期
            close: float, # 收盤價
            target_stock_id: str, # 標的股票代碼
            target_close: float, # 標的收盤價
            type: str, # 權證類型
            fulfillment_method: str, # 履約方式
            end_date: str, # 最後交易日
            fulfillment_start_date: str, # 履約開始日
            fulfillment_end_date: str, # 履約截止日
            exercise_ratio: float, # 行使比例
            fulfillment_price: float # 履約價格
        }
        ```

----------------------------------
#### 台股交易日 TaiwanStockTradingDate

- 提供台股交易日。
- 資料更新時間-星期一至五 18:00，實際更新時間以 API 資料為主。
- 資料維護紀錄：[查看 TaiwanStockTradingDate 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockTradingDate)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str # 交易日期
        }
        ```

----------------------------------
#### 股價日成交資訊 TaiwanStockPrice

- 提供台股，上市、上櫃、興櫃，的股票日成交資訊！
- 資料區間：1994-10-01 ~ now
- 資料更新時間 **星期一至五 17:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockPrice 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPrice)

??? warning "興櫃個股：`open` 為「前日均價」，可能落在當日高低之外（非資料錯誤）"
    興櫃股票採**議價交易、沒有開盤價**。因此本表對興櫃個股，`open` 欄填入的是 **「前日均價」**，而非當日開盤價；`max` / `min` / `close` 仍為當日最高 / 最低 / 最後成交價，皆正確可用。

    所以興櫃個股在波動較大時，常出現 `open` 高於 `max` 或低於 `min` 的情形，這是**欄位定義差異、非資料錯誤**。畫 K 線時可改用 `max` / `min` / `close`，或將 `open` 視為前日均價處理。

    **範例**：6515 穎崴 2020-03-19（當時為興櫃）→ `open=218.06`、`max=200`、`min=170`、`close=174.9`，其中 218.06 即當日的「前日均價」。該股後轉上市，上市後資料即正常。

    **另一種情形：興櫃掛牌首日 `open=0`。** 既然興櫃 `open` 是「前日均價」，那麼一檔股票**第一個交易日**因為沒有「前一日」可取均價，`open` 便顯示為 `0`；`max` / `min` / `close` 仍為當日正確值，從隔日起 `open` 就會有正常的前日均價。這同樣是欄位定義差異、非資料錯誤。

    **範例**：8272 全景 2023-10-17（興櫃掛牌首日）→ `open=0`、`max=136`、`min=112.5`、`close=130`；隔日 2023-10-18 `open=129.39`，即 2023-10-17 的均價。此規則對 `TaiwanStockPriceAdj`（還原股價）同樣成立——還原價為原始價乘還原係數，`0` 會原樣沿用。

??? warning "個股當日無公告成交價時，`open` / `max` / `min` / `close` 皆為 `0`（非資料錯誤）"
    證交所、櫃買中心的每日個股行情，對於**當日沒有公告成交價**的個股，開高低收會以 `--` 表示。本表照原始公告轉為數值 `0`，因此該個股當日的 `open` / `max` / `min` / `close` / `spread` 會同時為 `0`。這是**原始公告即無價格**，不是抓取遺漏。

    此情形**任何市場別都可能發生**（上市、上櫃、興櫃皆然），與前述興櫃 `open` 的欄位定義無關。個股停止買賣、當日全無成交，或當日僅有零星成交而未形成公告價格時，都會落在這一類。

    **範例一（完全無成交）**：2317 鴻海 2025-07-30 → `Trading_Volume=0`、`open`/`max`/`min`/`close` 皆為 `0`；證交所該日原始公告即為「成交股數 0、開高低收 `--`」。前一交易日 2025-07-29（`close=171.5`）與次一交易日 2025-07-31（`close=178`）資料均正常。

    **範例二（有成交量但無公告價格）**：9929 秋雨 2025-07-31 → `Trading_Volume=451`，但 `open`/`max`/`min`/`close` 仍為 `0`；證交所原始公告即為「成交股數 451、開高低收 `--`」。

    **判斷方式**：由於範例二存在，**請勿只用 `Trading_Volume > 0` 篩選**，該條件會漏掉「有量但無價」的列。建議直接以價格欄位判斷：

    ```python
    df = df[df["close"] > 0]          # 只保留有公告成交價的交易日
    # 或改以前一交易日收盤價填補
    df["close"] = df["close"].replace(0, method="ffill")
    ```

    **與 `TaiwanStockPriceAdj` 的差異**：還原股價表在這類日期**不會**是 `0`，而是沿用前一交易日的還原價（`Trading_Volume` 仍為當日實際值）。例如 2317 鴻海 2025-07-30 在 `TaiwanStockPriceAdj` 為 `open=169.94`、`max=170.43`、`min=166.06`、`close=166.54`，即 2025-07-29 的還原價。若您需要「無價日不留 `0`」的序列，可改用 `TaiwanStockPriceAdj`；若需要辨識哪些日子原本無公告價格，則以 `TaiwanStockPrice` 的 `0` 為準。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            Trading_Volume: int64, # 成交量
            Trading_money: int64, # 成交金額
            open: float64, # 開盤價
            max: float64, # 最高價
            min: float64, # 最低價
            close: float64, # 收盤價
            spread: float64, # 漲跌幅
            Trading_turnover: float32 # 交易筆數
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            Trading_Volume: int64, # 成交量
            Trading_money: int64, # 成交金額
            open: float64, # 開盤價
            max: float64, # 最高價
            min: float64, # 最低價
            close: float64, # 收盤價
            spread: float64, # 漲跌幅
            Trading_turnover: int64 # 交易筆數
        }
        ```


----------------------------------

#### 盤後定價交易 TaiwanStockAfterHoursFixedPriceTrading

- 提供台股，上市、上櫃，每檔證券每日盤後定價交易（以當日收盤價撮合）的成交結果，包含成交價、成交量、成交筆數、成交金額，以及撮合後剩餘的未成交買量、賣量
- 資料區間：2004-12-24 ~ now（上市自 2004-12-24、上櫃自 2011-01-03 起）
- 資料更新時間 **星期一至五 15:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockAfterHoursFixedPriceTrading 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockAfterHoursFixedPriceTrading)

??? note "`volume`、`unfilled_buy_volume`、`unfilled_sell_volume` 的單位是「張」，不是股"
    本表的 `volume`（成交量）、`unfilled_buy_volume`（未成交買量）、`unfilled_sell_volume`（未成交賣量）皆沿用交易所公告的**交易單位（張）**，一般股票 1 張 = 1,000 股；以外幣交易的 ETF 等依其各自的交易單位計算，本表不換算為股數。這與 `TaiwanStockPrice` 的 `Trading_Volume`（單位為股）不同，比對時請先換算。

??? note "收錄當日所有證券，包含沒有盤後成交的列"
    本表收錄交易所公告表中的**全部證券**，當天沒有盤後定價成交的證券也會有一列，其 `volume`、`trading_turnover`、`trading_money` 為 `0`。這類無成交列的 `price`：

    - **上市**（`market="twse"`）：為當日的定價，即當日收盤價
    - **上櫃**（`market="tpex"`）：為 `0`

    若只需要實際有盤後成交的資料，請以 `volume > 0` 篩選。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代號
            market: str, # 市場別，twse 上市、tpex 上櫃
            price: float64, # 成交價，盤後定價成交價（元）
            volume: int64, # 成交量，單位：張
            trading_turnover: int64, # 成交筆數
            trading_money: int64, # 成交金額（元）
            unfilled_buy_volume: int64, # 未成交買量，撮合後剩餘委買量（張）
            unfilled_sell_volume: int64 # 未成交賣量，撮合後剩餘委賣量（張）
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代號
            market: str, # 市場別，twse 上市、tpex 上櫃
            price: float64, # 成交價，盤後定價成交價（元）
            volume: int64, # 成交量，單位：張
            trading_turnover: int64, # 成交筆數
            trading_money: int64, # 成交金額（元）
            unfilled_buy_volume: int64, # 未成交買量，撮合後剩餘委買量（張）
            unfilled_sell_volume: int64 # 未成交賣量，撮合後剩餘委賣量（張）
        }
        ```


----------------------------------

#### 台股週 K 資料表 TaiwanStockWeekPrice (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 提供台股，上市、上櫃、興櫃，的股票日成交資訊！
- 資料區間：2000-01-01 ~ now
- 資料更新時間 **星期一至五 17:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockWeekPrice 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockWeekPrice)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            yweek: str, # 週日期
            max: float64, # 最高價
            min: float64, # 最低價
            trading_volume: int64, # 成交量
            trading_money: int64, # 成交金額
            trading_turnover: float32, # 交易筆數
            date: str, # 日期
            close: float64, # 收盤價
            open: float64, # 開盤價
            spread: float64 # 漲跌幅
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            yweek: str, # 週日期
            max: float64, # 最高價
            min: float64, # 最低價
            trading_volume: int64, # 成交量
            trading_money: int64, # 成交金額
            trading_turnover: float32, # 交易筆數
            date: str, # 日期
            close: float64, # 收盤價
            open: float64, # 開盤價
            spread: float64 # 漲跌幅
        }
        ```


#### 台股月 K 資料表 TaiwanStockMonthPrice (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 提供台股，上市、上櫃、興櫃，的股票日成交資訊！
- 資料區間：2000-01-01 ~ now
- 資料更新時間 **星期一至五 17:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockMonthPrice 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockMonthPrice)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            ymonth: str, # 月日期
            max: float64, # 最高價
            min: float64, # 最低價
            trading_volume: int64, # 成交量
            trading_money: int64, # 成交金額
            trading_turnover: float32, # 交易筆數
            date: str, # 日期
            close: float64, # 收盤價
            open: float64, # 開盤價
            spread: float64 # 漲跌幅
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            ymonth: str, # 月日期
            max: float64, # 最高價
            min: float64, # 最低價
            trading_volume: int64, # 成交量
            trading_money: int64, # 成交金額
            trading_turnover: float32, # 交易筆數
            date: str, # 日期
            close: float64, # 收盤價
            open: float64, # 開盤價
            spread: float64 # 漲跌幅
        }
        ```


#### 台灣還原股價資料表 TaiwanStockPriceAdj (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：1994-10-01 ~ now
- 資料更新時間 **星期一至五 17:30**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockPriceAdj 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPriceAdj)

??? note "還原因子的更新時點與基準日"
    還原價為回溯計算：以資料中最新一個交易日為基準，往前累乘還原係數。因此**事件當日的還原價恆等於該日的原始價**，調整反映在該日「之前」的歷史資料上。

    除權息、減資、股票分割、面額變更等事件，其還原係數於**事件當日的盤後更新時即納入計算**，不會延後至次一交易日才反映。

    若事件的排定日遇全市場休市（例如颱風停市）而順延，還原調整以**實際發生交易的日期**為準，而非原定日期。

??? note "還原所依據的事件與起始日"
    還原股價依下列事件計算，各事件納入還原的起始日如下：

    - **除權息**：上市 2003-05-05 起、上櫃 2007-12-17 起
    - **減資**：上市 2011-01-25 起、上櫃 2013-01-16 起
    - **面額變更**：2019-09-09 起（首例）

    在上述日期之前的事件沒有納入還原，因此更早期間的還原價與原始價為固定比例。

    除權息結果（`TaiwanStockDividendResult`）的 `date` 為官方排定日；遇休市順延時，還原股價自動對齊實際恢復交易日（例：1701 除息排定日 2024-07-25 遇休市，還原調整落在 2024-07-26）。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            Trading_Volume: int64, # 成交量
            Trading_money: int64, # 成交金額
            open: float64, # 開盤價
            max: float64, # 最高價
            min: float64, # 最低價
            close: float64, # 收盤價
            spread: float64, # 漲跌幅
            Trading_turnover: float32 # 交易筆數
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)

!!! example
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            Trading_Volume: int64, # 成交量
            Trading_money: int64, # 成交金額
            open: float64, # 開盤價
            max: float64, # 最高價
            min: float64, # 最低價
            close: float64, # 收盤價
            spread: float64, # 漲跌幅
            Trading_turnover: float32 # 交易筆數
        }
        ```


----------------------------------
#### 台灣股價歷史逐筆資料表 TaiwanStockPriceTick (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)
(由於資料量過大，單次請求只提供一天一檔個股資料)

- 資料區間：2018-12-07 ~ now。
- 輸入 dataset、stock_id、start_date 參數，會回傳 start_date 當天資料。
- 資料更新時間 **星期一至五 15:30**，實際更新時間以 API 資料為主。
- 部分資料缺失，缺失日期為：2018-12-22、2019-02-20、2019-02-21、2019-02-22；另 2019-05-16 僅有少數 ETF 的資料。
- 部分時段上市股票的逐筆成交缺漏，無法補齊：2022-03-01 ~ 2022-03-10 開盤後數段（最長約 2 分鐘）、2024-07-02 09:38:25 ~ 09:38:40、2024-07-03 09:00:11 ~ 09:00:22、2024-07-18 12:12:32 ~ 12:12:45、2026-03-10 11:19:45 ~ 11:19:55。
- 開啟 Async 功能，可大幅縮短資料更新時間，colab 實測 2236 檔股票，只需 3 分 40 秒即可完成下載。
- 資料維護紀錄：[查看 TaiwanStockPriceTick 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPriceTick)

??? note "TickType 內外盤標記已全面修正（2018-12-07 ~ 2023-03-10）"
    2023-03-13 以前的資料，舊版把無法判定內外盤的成交一律標記為 1（外盤），使外盤占比明顯偏高。此區間的全部交易日已重新產製，改用與 2023-03-13 之後一致的判定規則。若您先前已下載過這些日期的資料，請重新取得。

    **2021-06-22 以前的日期，約 8% ~ 10% 的成交其 TickType 為 0（無法判定）**，這是因為來源資料本身對這些成交沒有內外盤資訊，而舊版一律歸為外盤。若您以 TickType 分類統計，請將 0 單獨處理，不要併入外盤或內盤。

??? note "`volume` 單位依市場別而異：上市 / 上櫃為「張」、興櫃為「股」"
    本表 `volume` 沿用各市場的原始交易單位：**上市、上櫃個股為「張」（1 張 = 1,000 股）；興櫃個股為「股」**。所以同一天的資料裡會同時存在兩種單位，這是市場別的差異，不是資料錯誤。`TaiwanStockKBar`（分 K）的 `volume` 適用同一規則。

    要判斷一檔股票目前屬於哪個市場別，請看 `TaiwanStockInfo` 的 `type` 欄位（`twse` / `tpex` / `emerging`）。**注意**：曾經由興櫃轉上市 / 上櫃的股票，在 `TaiwanStockInfo` 會同時保留 `emerging` 與 `twse` / `tpex` 兩列，其中 `emerging` 那列的 `date` 停在該股離開興櫃的日期。若直接用 `type == "emerging"` 篩出「興櫃股票」，會把已轉板的個股一起選進來，看起來就像興櫃的量單位不一致。請取同一 `stock_id` 中 `date` 最新的那一列作為目前的市場別。

    **範例**：1294 漢田生技的 `emerging` 列 `date` 停在 2024-09-25、`tpex` 列 `date` 為當日，代表它現在是上櫃股，`volume` 單位為「張」；1260 富味鄉只有 `emerging` 一列且 `date` 為當日，仍是興櫃股，`volume` 單位為「股」。

    另外，拿逐筆資料與 `TaiwanStockPrice` 的日成交量對帳時請注意，上市 / 上櫃個股的日成交量**包含鉅額交易**（見 `TaiwanStockBlockTrade`），而逐筆資料不含鉅額交易，兩者不會直接相等。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            deal_price: float64, # 成交價
            volume: int64, # 成交量
            Time: str, # 時間
            TickType: str # 成交種類 (0: 無法判斷, 1: 外盤成交（買方主動買進，成交在賣方掛價）, 2: 內盤成交（賣方主動賣出，成交在買方掛價）)
        }
        ```


#### 一次拿特定日期，所有資料 (只限 [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：2018-12-07 ~ now。
- 輸入 dataset、date 參數，會回傳 date 當天資料。
- 資料更新時間 **星期一至五 15:30**，實際更新時間以 API 資料為主。
- 部分資料缺失，缺失日期為：2018-12-22、2019-02-20、2019-02-21、2019-02-22；另 2019-05-16 僅有少數 ETF 的資料。
- 部分時段上市股票的逐筆成交缺漏，無法補齊：2022-03-01 ~ 2022-03-10 開盤後數段（最長約 2 分鐘）、2024-07-02 09:38:25 ~ 09:38:40、2024-07-03 09:00:11 ~ 09:00:22、2024-07-18 12:12:32 ~ 12:12:45、2026-03-10 11:19:45 ~ 11:19:55。

??? note "TickType 內外盤標記已全面修正（2018-12-07 ~ 2023-03-10）"
    2023-03-13 以前的資料，舊版把無法判定內外盤的成交一律標記為 1（外盤），使外盤占比明顯偏高。此區間的全部交易日已重新產製，改用與 2023-03-13 之後一致的判定規則。若您先前已下載過這些日期的資料，請重新取得。

    **2021-06-22 以前的日期，約 8% ~ 10% 的成交其 TickType 為 0（無法判定）**，這是因為來源資料本身對這些成交沒有內外盤資訊，而舊版一律歸為外盤。若您以 TickType 分類統計，請將 0 單獨處理，不要併入外盤或內盤。

??? note "`volume` 單位依市場別而異：上市 / 上櫃為「張」、興櫃為「股」"
    本表 `volume` 沿用各市場的原始交易單位：**上市、上櫃個股為「張」（1 張 = 1,000 股）；興櫃個股為「股」**。所以同一天的資料裡會同時存在兩種單位，這是市場別的差異，不是資料錯誤。`TaiwanStockKBar`（分 K）的 `volume` 適用同一規則。

    要判斷一檔股票目前屬於哪個市場別，請看 `TaiwanStockInfo` 的 `type` 欄位（`twse` / `tpex` / `emerging`）。**注意**：曾經由興櫃轉上市 / 上櫃的股票，在 `TaiwanStockInfo` 會同時保留 `emerging` 與 `twse` / `tpex` 兩列，其中 `emerging` 那列的 `date` 停在該股離開興櫃的日期。若直接用 `type == "emerging"` 篩出「興櫃股票」，會把已轉板的個股一起選進來，看起來就像興櫃的量單位不一致。請取同一 `stock_id` 中 `date` 最新的那一列作為目前的市場別。

    **範例**：1294 漢田生技的 `emerging` 列 `date` 停在 2024-09-25、`tpex` 列 `date` 為當日，代表它現在是上櫃股，`volume` 單位為「張」；1260 富味鄉只有 `emerging` 一列且 `date` 為當日，仍是興櫃股，`volume` 單位為「股」。

    另外，拿逐筆資料與 `TaiwanStockPrice` 的日成交量對帳時請注意，上市 / 上櫃個股的日成交量**包含鉅額交易**（見 `TaiwanStockBlockTrade`），而逐筆資料不含鉅額交易，兩者不會直接相等。

??? note "整日資料的排列順序"
    整日資料依 `stock_id`、`Time` 排序；同一時間有多筆成交時，依實際成交先後排列。可以直接依檔案順序取每檔股票的第一筆（開盤）或某個時間點前的最後一筆成交。

??? note "同一時間、同價、同量的多列不是重複資料"
    逐筆交易制度下，同一檔股票可能出現時間、成交價、成交量完全相同的多列，這多為一筆大單分次撮合成的多筆真實成交，並非重複資料，請勿去重。可用 `TaiwanStockPrice` 的每日成交筆數（`Trading_turnover`）與成交量核對。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            deal_price: float64, # 成交價
            volume: int64, # 成交量
            Time: str, # 時間
            TickType: str # 成交種類 (0: 無法判斷, 1: 外盤成交（買方主動買進，成交在賣方掛價）, 2: 內盤成交（賣方主動賣出，成交在買方掛價）)
        }
        ```


----------------------------------
#### 個股PER、PBR資料表 TaiwanStockPER

- 資料區間：2005-10-01 ~ now
- 資料更新時間 **星期一至五 18:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockPER 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPER)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            dividend_yield: float64, # 殖利率
            PER: float64, # 本益比
            PBR: float64 # 股價淨值比
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            dividend_yield: float64, # 殖利率
            PER: float64, # 本益比
            PBR: float64 # 股價淨值比
        }
        ```

----------------------------------
#### 每5秒委託成交統計 TaiwanStockStatisticsOfOrderBookAndTrade
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：2005-01-01 ~ now
- 資料維護紀錄：[查看 TaiwanStockStatisticsOfOrderBookAndTrade 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockStatisticsOfOrderBookAndTrade)

??? note "累積成交的統計範圍"
    累積成交（`TotalDealOrder`、`TotalDealVolume`、`TotalDealMoney`）只統計集中市場一般交易，**不含零股、鉅額、盤後定價、拍賣及標購**，因此收盤累計會略低於每日市場成交量，在有大量鉅額交易的日子差距會明顯放大。數量單位為張、金額單位為百萬元。

    資料間隔：2011-01-14 以前每分鐘一筆，2011-01-17 起每 15 秒，2014-02-24 起每 10 秒，2014-12-29 起每 5 秒。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            Time: str, # 時間
            TotalBuyOrder: str, # 累積委託買進筆數
            TotalBuyVolume: int64, # 累積委託買進數量
            TotalSellOrder: int64, # 累積委託賣出筆數
            TotalSellVolume: int64, # 累積委託賣出數量
            TotalDealOrder: int64, # 累積成交筆數
            TotalDealVolume: int64, # 累積成交數量
            TotalDealMoney: int64, # 累積成交金額
            date: str # 日期
        }
        ```

----------------------------------
#### 加權指數 TaiwanVariousIndicators5Seconds
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：2005-01-01 ~ now
- 資料維護紀錄：[查看 TaiwanVariousIndicators5Seconds 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanVariousIndicators5Seconds)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            TAIEX: float64 # 加權指數
        }
        ```

----------------------------------
#### 當日沖銷交易標的及成交量值 TaiwanStockDayTrading

- 資料區間：2014-01-01 ~ now
- 資料更新時間：當日當沖標的名單與先賣後買標記（BuyAfterSale）於當日盤前即可取得；當日成交量值（Volume、BuyAmount、SellAmount）於收盤後 21:30 更新，實際更新時間以 API 資料為主
- 先賣後買標記 BuyAfterSale：＊ = 暫停先賣後買（當日僅可先買後賣，仍可現股當沖）；Y / 空白 = 先買後賣、先賣後買皆可
- 說明：BuyAfterSale 為交易所對「個股」層級的先賣後買資格（即該股是否被列入暫停先賣後買名單）。實際能否先賣後買，仍受您的帳戶資格（是否完成先賣後買相關簽署、交易額度）與券商當下券源是否充足影響。因此券商軟體顯示「僅可先買後賣」、而本欄位顯示皆可，屬正常現象，請依個別券商之帳戶資格與券源狀況為準
- 資料維護紀錄：[查看 TaiwanStockDayTrading 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDayTrading)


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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            date: str, # 日期
            BuyAfterSale: str, # 可否當沖
            Volume: int64, # 成交量
            BuyAmount: int64, # 買進金額
            SellAmount: int64 # 賣出金額
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            date: str, # 日期
            BuyAfterSale: str, # 可否當沖
            Volume: int64, # 成交量
            BuyAmount: int64, # 買進金額
            SellAmount: int64 # 賣出金額
        }
        ```

----------------------------------
#### 加權、櫃買報酬指數 TaiwanStockTotalReturnIndex

- 資料區間：2003-01-01 ~ now
- 資料更新時間 **星期一至五 16:50**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStockTotalReturnIndex 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockTotalReturnIndex)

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
        token = "" # 參考登入，獲取金鑰
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanStockTotalReturnIndex",
            "data_id": "TAIEX", # 發行量加權股價報酬指數
            # "data_id": "TPEx", # 櫃買指數與報酬指數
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
        token = "" # 參考登入，獲取金鑰
        response = httr::GET(
            url = url,
            query = list(
                dataset="TaiwanStockTotalReturnIndex",
                data_id= "TAIEX", # 發行量加權股價報酬指數
                # data_id= "TPEx", # 櫃買指數與報酬指數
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
            price: float64, # 報酬指數
            stock_id: str, # 指數代碼
            date: str # 日期
        }
        ```

----------------------------------
#### 台灣個股十年線資料表 TaiwanStock10Year (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2011-01-24 ~ now
- 透過2500個交易日所計算出的平均價格
- 資料更新時間 **星期一至五 20:00**，實際更新時間以 API 資料為主
- 資料維護紀錄：[查看 TaiwanStock10Year 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStock10Year)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            close: float64 # 股價
        }
        ```

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            close: float64 # 股價
        }
        ```


----------------------------------
#### 台股分 K 資料表 TaiwanStockKBar (只限 [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：個股 2018-12-07 ~ now；**加權指數（`data_id="TAIEX"`）2005-01-03 ~ now**
- 資料更新時間 **星期一至五 15:50**，實際更新時間以 API 資料為主
- 部分資料缺失，缺失日期為：2019-02-20、2019-02-21、2019-02-22（這三天僅有加權指數 TAIEX 分 K，無個股資料）；另 2019-05-16 個股僅有少數 ETF 的資料。
- 部分時段上市股票的逐筆成交缺漏，無法補齊：2022-03-01 ~ 2022-03-10 開盤後數段（最長約 2 分鐘）、2024-07-02 09:38:25 ~ 09:38:40、2024-07-03 09:00:11 ~ 09:00:22、2024-07-18 12:12:32 ~ 12:12:45、2026-03-10 11:19:45 ~ 11:19:55。
- 開啟 Async 功能，可大幅縮短資料更新時間，colab 實測 2175 檔股票，只需 2 分 31 秒即可完成下載。
- 可加 `period` 參數取得 5 / 10 / 15 / 30 / 60 分 K，請見 [多週期分 K](#taiwanstockkbar-period)。
- 資料維護紀錄：[查看 TaiwanStockKBar 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockKBar)

??? note "本表也提供加權指數（TAIEX）分 K"
    除了個股，把 `data_id` 帶 `TAIEX` 就能取得**臺灣加權股價指數的分 K**：

    ```python
    df = api.taiwan_stock_kbar(stock_id="TAIEX", date="2026-08-19")
    ```

    - 資料區間 **2005-01-03 ~ now**，比個股分 K（2018-12-07 起）更長
    - 每個交易日 **271 筆**，涵蓋 `09:00:00` ~ `13:30:00` 每分鐘一筆
    - 指數本身沒有成交量，因此 `volume` **固定為 0**；`open` / `high` / `low` / `close` 為該分鐘內的指數值
    - 補行交易的星期六同樣有資料

??? note "`volume` 單位依市場別而異：上市 / 上櫃為「張」、興櫃為「股」"
    本表 `volume` 沿用各市場的原始交易單位：**上市、上櫃個股為「張」（1 張 = 1,000 股）；興櫃個股為「股」**，與 `TaiwanStockPriceTick`（逐筆）規則相同。判斷市場別的方式與注意事項（已轉板股票在 `TaiwanStockInfo` 會保留兩列），請見 `TaiwanStockPriceTick` 章節的同名說明。

??? note "上市 / 上櫃個股 13:33 的分 K：延緩收盤的收盤撮合"
    上市、上櫃個股若當日收盤集合競價觸發價格穩定措施，收盤撮合會延後，撮合時間落在 **13:33**，因此該日會多出一根 13:33 的分 K。這根分 K 是**當日正式的收盤撮合結果**，屬有效成交，請保留；其 `close` 等於當日官方收盤價（`TaiwanStockPrice` 的 `close`），可用此逐日判定是否為延緩收盤日。

    興櫃個股為連續議價、交易至 15:00，13:33 只是盤中的一般分鐘，與延緩收盤無關；股票可能由興櫃轉上市 / 上櫃，請依「當日」市場別判斷。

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
        # 只拿取當天交易量大於 0 的股票
        taiwan_stock_price_df = taiwan_stock_price_df[
            ["stock_id", "Trading_Volume"]
        ]
        taiwan_stock_price_df = taiwan_stock_price_df[
            taiwan_stock_price_df["Trading_Volume"] > 0
        ]
        # 拿取當天上市櫃，industry_category 非大盤, index, 所有證券的股票 ID
        # 因為這些股票沒有分點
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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            minute: str, # 分
            stock_id: str, # 股票代碼
            open: float64, # 開盤價
            high: float64, # 最高價
            low: float64, # 最低價
            close: float64, # 收盤價
            volume: float32 # 成交量
        }
        ```

#### 多週期分 K：5 / 10 / 15 / 30 / 60 分 K（period 參數） (只限 [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用) { #taiwanstockkbar-period }
(由於資料量過大，單次請求只提供一天資料)

- 查詢 `TaiwanStockKBar` 時加上 `period` 參數，即可直接取得由 1 分 K 合成的多週期 K 棒。
- `period` 可用值：`1min`（預設）、`5min`、`10min`、`15min`、`30min`、`60min`；不帶 `period` 或帶 `1min` 時，回傳結果與原本的 1 分 K 完全相同。
- 會員等級、資料區間與計次方式同 1 分 K（每個 request 計 1 次）；欄位與 1 分 K 相同。
- `period` 不在上述清單時回傳 400 且不計次：`parameter period must be one of 1min, 5min, 10min, 15min, 30min, 60min.`

??? note "多週期 K 棒的合成規則"
    - `minute` 為該根 K 棒的**起始時間**；`open` 為區間內第一筆、`high` 為最高、`low` 為最低、`close` 為最後一筆，`volume` 為區間加總。
    - 不跨日、不跨股票；區間內沒有成交就不產生該根 K 棒（不補棒）。
    - 從 09:00 起對齊切分；**13:30 收盤那一分鐘併入最後一根**，例如 60 分 K 為 09:00、10:00、11:00、12:00、13:00 五根。
    - 14:30 的盤後定價交易**獨立一根**（`minute` 為 14:30:00）。
    - 興櫃股票交易至 15:00：當天 13:31 ~ 14:59 有成交（14:30 以外）時，切分會延續到 15:00，最後一根依同樣網格切出。

??? note "使用 FinMind 套件（需 2.1.5 以上）"
    `taiwan_stock_kbar` 新增 `period` 參數（預設 `"1min"`，行為與原本相同）：

    - `5min` / `10min` / `15min` / `30min` / `60min`：直接向 API 取得合成好的 K 棒。
    - 其他分鐘數（例如 `45` 或 `"2h"`）：套件會抓 1 分 K，在本機依相同規則合成。
    - 搭配 `use_object=True` 下載整日全市場分 K 時，同樣可帶 `period`，在本機合成。
    - 已下載的 1 分 K 也可以用 `resample_kbar` 自行轉換週期：

    ```python
    from FinMind.utility.kbar import resample_kbar

    df_1min = api.taiwan_stock_kbar(stock_id="2330", date="2026-12-11")
    df_30min = resample_kbar(df_1min, "30min")
    ```

    `period` 不合法（例如 `0`、`"5s"`、`"1d"`）時，會在送出 request 前就丟出 `ValueError`。請以 `pip install -U FinMind` 更新套件；舊版套件不認得 `period`。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            minute: str, # K 棒起始時間
            stock_id: str, # 股票代碼
            open: float64, # 開盤價
            high: float64, # 最高價
            low: float64, # 最低價
            close: float64, # 收盤價
            volume: float32 # 成交量
        }
        ```

#### 一次拿特定日期，所有資料 (只限 [sponsorpro](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：2018-12-07 ~ now，逐交易日提供。
- 輸入 dataset、date 參數，回傳該日全市場資料。
- 透過 signed URL 下載整日 parquet，免逐檔查詢。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            minute: str, # 分
            stock_id: str, # 股票代碼
            open: float64, # 開盤價
            high: float64, # 最高價
            low: float64, # 最低價
            close: float64, # 收盤價
            volume: float32 # 成交量
        }
        ```
---------------------------------------

#### 每 5 秒指數統計 TaiwanStockEvery5SecondsIndex(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 使用)
(由於資料量過大，單次請求只提供一天資料)

- 資料區間：2005-01-03 ~ now
- 資料維護紀錄：[查看 TaiwanStockEvery5SecondsIndex 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockEvery5SecondsIndex)

??? note "13:30:00 收盤值、指數名稱沿革與已知缺漏"
    - **13:30:00 為官方收盤指數**：上市、上櫃各指數的 13:30:00 皆為當日收盤指數。上櫃指數在 13:25 進入收盤集合競價後，盤中揭示值不再變動，13:25 ~ 13:29:55 會維持同一個值，13:30:00 才是收盤指數。
    - **上櫃化學類名稱**：全期間皆為 `Chemical`（2007-07-02 ~ 2025-09-12 原名 `ChemicalEngineering`，已合併為 `Chemical`）。
    - **已知缺漏**：2017-05-08 上櫃各指數的原始資料由 09:00:05 開始，沒有 09:00:00 這一點。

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            time: str, # 時間
            stock_id: str, # 產業代碼
            price: float, # 價格
            kind: str # 市場別
        }
        ```

----------------------------------
#### 台股暫停交易公告 TaiwanStockSuspended (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2011-09-29 ~ now
- 記錄個股因重大訊息、股東會、處置等原因暫停交易之公告，包含暫停交易日期時間及預計恢復交易日期時間
- 資料維護紀錄：[查看 TaiwanStockSuspended 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockSuspended)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            date: str, # 暫停交易日期
            suspension_time: str, # 暫停交易時間
            resumption_date: str, # 恢復交易日期
            resumption_time: str # 恢復交易時間
        }
        ```

----------------------------------
#### 暫停先賣後買當沖預告表 TaiwanStockDayTradingSuspension (只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

- 資料區間：2014-06-01 ~ now
- 記錄個股暫停「先賣後買」當日沖銷交易之預告，常見原因包含除權、除息等，包含暫停期間起訖日期
- 資料維護紀錄：[查看 TaiwanStockDayTradingSuspension 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockDayTradingSuspension)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            stock_id: str, # 股票代碼
            date: str, # 停止先賣後買開始日
            end_date: str, # 停止先賣後買結束日
            reason: str # 原因
        }
        ```

----------------------------------
#### 每日漲跌停價 TaiwanStockPriceLimit(只限 backer、sponsor 會員使用)

- 資料區間：2000-01-01 ~ now
- 資料更新時間 **星期一至五 18:00**
- 資料維護紀錄：[查看 TaiwanStockPriceLimit 歷次資料校正與補上](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanStockPriceLimit)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
            date: str, # 日期
            stock_id: str, # 股票代碼
            reference_price: float64, # 參考價
            limit_up: float64, # 漲停價（0 表示無漲跌幅限制）
            limit_down: float64 # 跌停價（0 表示無漲跌幅限制）
        }
        ```

??? note
    `limit_up` 和 `limit_down` 為 **0** 時，表示該標的無漲跌幅限制，包含：

    - 興櫃股票
    - 新上市、上櫃股票掛牌首 5 個交易日
    - 連結國外標的之 ETF（如 00646、00647L、00648R）

    其餘股票與 ETF 的漲跌停價為交易所公布值，國內成分的槓桿型、反向型 ETF（如 00631L、00632R）也有漲跌停價。

#### 一次拿特定日期，所有資料(只限 [backer、sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 會員使用)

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
        token = "" # 參考登入，獲取金鑰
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
        token = "" # 參考登入，獲取金鑰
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
