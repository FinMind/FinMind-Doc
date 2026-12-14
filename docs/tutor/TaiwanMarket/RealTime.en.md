For Taiwan stock real-time data, we have 4 datasets, as listed below:

??? note "Taiwan stock real-time data requires your name, phone number, and address in the Member Center"
    Under Taiwan Stock Exchange regulations, users of Taiwan stock real-time data ([taiwan_stock_tick_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members)) must fill in their name, phone number, and address in the [Member Center](https://finmindtrade.com/analysis/#/account/user) by **2027-01-31** (you can also fill it in when registering). You can view or update this information at any time afterwards.

    What happens if you have not filled it in:

    - **Before 2027-01-31**: you can still use the data as usual; API responses include an extra `profile_notice` field as a reminder.
    - **From 2027-01-31**: you will no longer be able to get Taiwan stock real-time data; the API returns an HTTP 403 error whose message includes a link to the Member Center.

    For how this information is used, see the [Privacy Policy](https://finmind.github.io/en/PrivacyPolicy/#realtime-profile).


- [Taiwan Stock Real-Time Information taiwan_stock_tick_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-stock-real-time-information-taiwan_stock_tick_snapshot-only-available-to-sponsor-members)
- [Futures and Options Real-Time Quote Overview TaiwanFutOptTickInfo](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#futures-and-options-real-time-quote-overview-taiwanfutopttickinfo)
- [Taiwan Futures Real-Time Information taiwan_futures_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-futures-real-time-information-taiwan_futures_snapshot-only-available-to-sponsor-members)
- [Taiwan Options Real-Time Information taiwan_options_snapshot](https://finmind.github.io/en/tutor/TaiwanMarket/RealTime/#taiwan-options-real-time-information-taiwan_options_snapshot-only-available-to-sponsor-members)


----------------------------------
#### Taiwan Stock Real-Time Information taiwan_stock_tick_snapshot (only available to [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)
(updated every 10 seconds for Sponsor members, and every second for Sponsor Pro members; warrants are updated at tiered intervals based on trading activity, see "Querying warrants" below)

??? note "Sponsor vs. Sponsor Pro"
    | | Sponsor | Sponsor Pro |
    |---|---|---|
    | Update frequency | Every 10 seconds | Every second (warrants are tiered by trading activity, about 1 ~ 10 seconds) |
    | Fields | Fields in the Schema below that are not marked "Sponsor Pro" | All fields, including the 24 fields marked "Sponsor Pro" in the Schema: previous close, limit-up / limit-down prices, best 5 bid / ask prices and volumes, inside / outside volume, after-hours fixed-price trading volume, market close flag, and 13 intraday odd-lot fields (`odd_lot_*`) |
    | Pre-market trial matching for TWSE / TPEx stocks (08:30 ~ 09:00) | Not included | Included; see "Pre-market trial matching" below |
    | Intraday odd-lot quotes for TWSE / TPEx stocks (09:00 ~ 13:30; from 13:40 includes after-hours odd-lot trading) | Not included | Included; see "Intraday odd-lot quotes" below |

    The output example below shows a Sponsor Pro response.

??? note "Pre-market trial matching for TWSE / TPEx stocks (Sponsor Pro)"
    * From 08:30 to 09:00, TWSE- and TPEx-listed stocks that have not traded yet return pre-market trial matching data: `close` is the trial matching price, `volume` and `total_volume` are the cumulative trial matching volume, the time in `date` is the trial matching time, and `TickType` is 0
    * From the 09:00 open, data reflects actual trades; stocks that have not traded yet show the previous close as `close`, with `volume` and `total_volume` at 0
    * Emerging-market stocks have no pre-market trial matching

??? note "Intraday odd-lot quotes for TWSE / TPEx stocks (Sponsor Pro)"
    * Each stock row also carries the intraday odd-lot quote for the same stock, in fields prefixed with `odd_lot_`; see the Schema below
    * Intraday odd-lot trading 09:00 ~ 13:30; from 13:40 the values include after-hours odd-lot trading (last price, time and best bid/ask become after-hours values; total volume is intraday + after-hours)
    * `odd_lot_open`, `odd_lot_high` and `odd_lot_low` are intraday odd-lot values; after the close, the best bid / ask volumes are 0
    * Odd-lot volume fields (`odd_lot_total_volume`, `odd_lot_buy_volume`, `odd_lot_sell_volume`) are in shares, while the board-lot volume fields are in lots
    * When `odd_lot_is_simulated` is True, the odd-lot price and volume are trial matching data, not actual trades
    * Available for TWSE- and TPEx-listed stocks only; the `odd_lot_*` fields are null for emerging-market stocks

??? note "Querying warrants"
    `data_id` also accepts warrant codes (6 characters, e.g. `030001`, `05170T`). Warrants and stocks can be mixed in the same list, and results are returned in the same order as the requested `data_id`.

    * When `data_id` is omitted (fetch all at once), warrants are **not included** and only stocks are returned; pass warrant codes to get warrants
    * Warrants return the same fields as stocks: 20 fields for Sponsor members, and 44 fields (including best 5 bid / ask) for Sponsor Pro members
    * Update frequency: every 10 seconds for Sponsor members; for Sponsor Pro members, tiered by trading activity: about every 1 second for warrants traded in the last 300 seconds, about every 5 seconds for warrants traded in the last 5 trading days, and about every 10 seconds for all other warrants
    * For warrants that have not traded yet today, `close`, `open`, `high` and `low` are the previous close, and `date` is the time of the last quote update (same as stocks)

    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        # query a single warrant
        df = api.taiwan_stock_tick_snapshot(stock_id="030001")
        # query stocks and warrants together
        df = api.taiwan_stock_tick_snapshot(stock_id=["2330", "030001", "05170T"])
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        token = "" # See login section to obtain a token
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        parameter = {
            "data_id": ["2330", "030001", "05170T"],  # stocks and warrants together
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = pd.DataFrame(resp.json()["data"])
        print(data[["stock_id", "date", "close", "total_volume"]])
        ```

??? note "At most 50 stocks per request from 2027-02-01"
    In accordance with Taiwan Stock Exchange (TWSE) regulations, starting 2027-02-01, the Taiwan stock real-time snapshot accepts at most 50 stocks per request, and fetching all stocks at once without data_id will no longer be supported. Please pass data_id in batches of up to 50.

    Until 2027-01-31, you can still fetch all stocks at once by omitting `data_id` (or passing `data_id=""`). See the "Python-request" tab below for a batched example.

??? note "Name, phone number, and address required by 2027-01-31"
    To use this dataset, fill in your name, phone number, and address in the [Member Center](https://finmindtrade.com/analysis/#/account/user) by 2027-01-31. Before then, users who have not filled it in can still use the data, with a `profile_notice` reminder in the response; from 2027-01-31, they will no longer be able to get Taiwan stock real-time data, and the API returns an HTTP 403 error whose message includes a link to the Member Center.

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_tick_snapshot(stock_id="2330")
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        token = "" # See login section to obtain a token
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        parameter = {
            "data_id": "2330",
            # "data_id": ["2330", "2317"], # fetch multiple at once (per TWSE regulations, max 50 per request from 2027-02-01)
            # "data_id": "", # fetch all at once (only until 2027-01-31)
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        # Fetch multiple stocks in batches (per TWSE regulations, max 50 per request from 2027-02-01)
        stock_ids = ["2330", "2317", "2454", "2303", "0050"]  # stocks to query
        batch_size = 50
        dfs = []
        for i in range(0, len(stock_ids), batch_size):
            resp = requests.get(
                url,
                headers=headers,
                params={"data_id": stock_ids[i : i + batch_size]},
            )
            dfs.append(pd.DataFrame(resp.json()["data"]))
        data = pd.concat(dfs, ignore_index=True)
        print(data.head())

        ```
    === "R"
        ```R
        library(httr)
        library(data.table)
        library(dplyr)
        token = "" # See login section to obtain a token
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        response = httr::GET(
        url = url,
        query = list(
            data_id="2330",
            # data_id=c("2330", "2317"), # fetch multiple at once (per TWSE regulations, max 50 per request from 2027-02-01)
            # data_id="", # fetch all at once (only until 2027-01-31)
            token = "" # See login section to obtain a token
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
        |    |      amount |   average_price |   buy_price |   buy_volume |   change_price |   change_rate |   close |   high |   low |   open |   sell_price |   sell_volume |   total_amount |   total_volume |   volume |   volume_ratio |   yesterday_volume | date                       |   stock_id |   TickType |   yesterday_close |   limit_up |   limit_down | buy_prices                               | buy_volumes               | sell_prices                              | sell_volumes              |   inside_volume |   outside_volume |   after_hours_volume | is_closed   | odd_lot_date               |   odd_lot_open |   odd_lot_high |   odd_lot_low |   odd_lot_close |   odd_lot_change_price |   odd_lot_change_rate |   odd_lot_total_volume |   odd_lot_buy_price |   odd_lot_buy_volume |   odd_lot_sell_price |   odd_lot_sell_volume | odd_lot_is_simulated   |
        |---:|------------:|----------------:|------------:|-------------:|---------------:|--------------:|--------:|-------:|------:|-------:|-------------:|--------------:|---------------:|---------------:|---------:|---------------:|-------------------:|:---------------------------|-----------:|-----------:|------------------:|-----------:|-------------:|:-----------------------------------------|:--------------------------|:-----------------------------------------|:--------------------------|----------------:|-----------------:|---------------------:|:------------|:---------------------------|---------------:|---------------:|--------------:|----------------:|-----------------------:|----------------------:|-----------------------:|--------------------:|---------------------:|---------------------:|----------------------:|:-----------------------|
        |  0 | 24634000000 |         2167.41 |        2180 |          145 |             35 |          1.63 |    2180 |   2180 |  2135 |   2145 |         2185 |           861 |    81678845850 |          37685 |    11300 |           0.82 |              45893 | 2026-11-27 13:30:00.000000 |       2330 |          2 |              2145 |       2355 |         1935 | [2180.0, 2175.0, 2170.0, 2165.0, 2160.0] | [145, 1010, 17, 102, 297] | [2185.0, 2190.0, 2195.0, 2200.0, 2205.0] | [861, 359, 309, 1016, 61] |           19927 |            16381 |                   39 | True        | 2026-11-27 14:30:00.000000 |           2145 |           2175 |          2135 |            2175 |                     30 |                   1.4 |                1380491 |                2170 |                    0 |                 2175 |                     0 | False                  |
    === "Schema"
        ```
        {
            amount: int32, # transaction amount
            average_price: float64, # average transaction price
            buy_price: float64, # bid price
            buy_volume: int64, # bid volume
            change_price: str, # price change
            change_rate: float64, # percent change
            close: float64, # latest transaction price
            high: float64, # high
            low: float64, # low
            open: float64, # open
            sell_price: float64, # ask price
            sell_volume: int64, # ask volume
            total_amount: int32, # cumulative transaction amount
            total_volume: int64, # cumulative volume
            volume: int64, # volume
            volume_ratio: float64, # ratio of today's volume to yesterday's
            yesterday_volume: int64, # yesterday's volume
            date: str, # transaction time
            stock_id: str, # stock code
            TickType: str # tick type (0: undetermined, 1: buyer-initiated (trade at ask), 2: seller-initiated (trade at bid)),
            yesterday_close: float64, # (Sponsor Pro) previous close
            limit_up: float64, # (Sponsor Pro) limit-up price (null for emerging-market stocks)
            limit_down: float64, # (Sponsor Pro) limit-down price (null for emerging-market stocks)
            buy_prices: list, # (Sponsor Pro) best 5 bid prices (level 1 equals buy_price; 0 for market orders)
            buy_volumes: list, # (Sponsor Pro) best 5 bid volumes
            sell_prices: list, # (Sponsor Pro) best 5 ask prices (level 1 equals sell_price; 0 for market orders)
            sell_volumes: list, # (Sponsor Pro) best 5 ask volumes
            inside_volume: int64, # (Sponsor Pro) inside volume (traded at bid)
            outside_volume: int64, # (Sponsor Pro) outside volume (traded at ask)
            after_hours_volume: int64, # (Sponsor Pro) after-hours fixed-price trading volume
            is_closed: bool, # (Sponsor Pro) market close flag (True once the stock has closed for the day)
            odd_lot_date: str, # (Sponsor Pro) odd-lot last trade time (after-hours odd-lot from 13:40)
            odd_lot_open: float64, # (Sponsor Pro) odd-lot open price (intraday odd-lot)
            odd_lot_high: float64, # (Sponsor Pro) odd-lot high price (intraday odd-lot)
            odd_lot_low: float64, # (Sponsor Pro) odd-lot low price (intraday odd-lot)
            odd_lot_close: float64, # (Sponsor Pro) odd-lot last price (after-hours odd-lot from 13:40)
            odd_lot_change_price: float64, # (Sponsor Pro) odd-lot price change
            odd_lot_change_rate: float64, # (Sponsor Pro) odd-lot price change (%)
            odd_lot_total_volume: int64, # (Sponsor Pro) odd-lot cumulative volume (shares; intraday + after-hours from 13:40)
            odd_lot_buy_price: float64, # (Sponsor Pro) odd-lot best bid price (after-hours odd-lot from 13:40)
            odd_lot_buy_volume: int64, # (Sponsor Pro) odd-lot best bid volume (shares)
            odd_lot_sell_price: float64, # (Sponsor Pro) odd-lot best ask price (after-hours odd-lot from 13:40)
            odd_lot_sell_volume: int64, # (Sponsor Pro) odd-lot best ask volume (shares)
            odd_lot_is_simulated: bool # (Sponsor Pro) odd-lot trial matching flag (True means trial matching data, not an actual trade)
        }
        ```

??? note "Volume units and emerging-market stock fields"
    * Board-lot volume fields (`volume`, `total_volume`, `yesterday_volume`, `buy_volume`, `sell_volume`, `buy_volumes`, `sell_volumes`, `inside_volume`, `outside_volume`, `after_hours_volume`) are in lots for TWSE- and TPEx-listed stocks, and in shares for emerging-market stocks
    * Intraday odd-lot volume fields (`odd_lot_total_volume`, `odd_lot_buy_volume`, `odd_lot_sell_volume`) are in shares
    * Emerging-market stocks have no intraday odd-lot trading, so the `odd_lot_*` fields are null
    * Emerging-market stocks have no price limits, so `limit_up` and `limit_down` are null
    * Emerging-market stocks provide only the best bid and ask, so `buy_prices`, `buy_volumes`, `sell_prices` and `sell_volumes` have a value only at level 1; levels 2 ~ 5 are 0

!!! info "data_id index codes"
    Besides stock IDs, `data_id` also supports 91 index codes (3 digits), e.g. `001` = TAIEX. Indices return different fields from stocks; see [Taiwan Stock Index Real-Time Information](#taiwan-stock-index-real-time-information-taiwan_stock_tick_snapshot-index-only-available-to-sponsor-members) below.

----------------------------------
#### Taiwan Stock Index Real-Time Information taiwan_stock_tick_snapshot index (only available to [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)
Uses the same API as Taiwan Stock Real-Time Information: pass an index code (3 digits) as `data_id` to get real-time index data, e.g. `001` = TAIEX, `101` = OTC index. 91 indices are supported; see the full mapping in [Taiwan Stock Index Codes](IndexCodes.md).

??? note "Indices and stocks return different fields"
    Indices return only the fields listed in the Schema below. They have no stock bid/ask fields (`buy_price`, `buy_volume`, `sell_price`, `sell_volume`, `buy_prices`, `buy_volumes`, `sell_prices`, `sell_volumes`), no `TickType`, and no `yesterday_close`, `limit_up`, `limit_down`, `inside_volume`, `outside_volume`, `after_hours_volume`, `is_closed` or the intraday odd-lot fields `odd_lot_*`; they additionally return the index name `name`. Sponsor and Sponsor Pro members receive the same index fields.

    With an empty `data_id` (all codes), stocks and indices are returned in the same table; tell them apart by the length of `stock_id` (3 digits for indices).

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_stock_tick_snapshot(stock_id="001")
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        token = "" # See login section to obtain a token
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        parameter = {
            "data_id": "001",
            # "data_id": ["001", "101"], # multiple codes at once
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
        token = "" # See login section to obtain a token
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        response = httr::GET(
        url = url,
        query = list(
            data_id="001",
            # data_id=c("001", "101"), # multiple codes at once
            token = "" # See login section to obtain a token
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
        |    |    open |    high |     low |   close |   change_price |   change_rate |   average_price |   volume |   total_volume |      amount |   total_amount |   yesterday_volume |   volume_ratio | date                |   stock_id | name     |
        |---:|--------:|--------:|--------:|--------:|---------------:|--------------:|----------------:|---------:|---------------:|------------:|---------------:|-------------------:|---------------:|:--------------------|-----------:|:---------|
        |  0 | 35899.5 | 37108.2 | 35442.4 | 36811.9 |          778.6 |          2.16 |               0 |   363837 |       15776245 | 38042420910 |  1079165406470 |           16796828 |           0.94 | 2026-11-23 13:33:00 |        001 | 加權指數 |
    === "Schema"
        ```
        {
            open: float64, # opening index level
            high: float64, # highest index level
            low: float64, # lowest index level
            close: float64, # latest index level
            change_price: float64, # change in points
            change_rate: float64, # change in percent
            average_price: float64, # not applicable to indices, always 0
            volume: int64, # volume (lots)
            total_volume: int64, # accumulated volume (lots)
            amount: int64, # trading value (TWD)
            total_amount: int64, # accumulated trading value (TWD)
            yesterday_volume: int64, # previous day's volume (lots)
            volume_ratio: float64, # ratio of today's to yesterday's volume
            date: str, # update time
            stock_id: str, # index code (3 digits)
            name: str # index name
        }
        ```

----------------------------------
#### Futures and Options Real-Time Quote Overview TaiwanFutOptTickInfo
Currently supports real-time quotes for TAIEX futures and TAIEX options.

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futopt_tick_info()
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # See login section to obtain a token
        headers = {"Authorization": f"Bearer {token}"}
        parameter = {
            "dataset": "TaiwanFutOptTickInfo",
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
                dataset="TaiwanFutOptTickInfo"
            ),
            add_headers(Authorization = paste("Bearer", token))
        )
        data = response %>% content
        df = do.call('cbind',data$data) %>%data.table
        head(df)
        ```
!!! output
    === "DataFrame"
        |    | code       | callput   | date    | name           | listing_date   |   expire_price | update_date   |
        |---:|:-----------|:----------|:--------|:---------------|:---------------|---------------:|:--------------|
        |  0 | CAO00675R3 | 賣權      | 2023/06 | 南亞股票選擇權 | 2023-04-20     |           67.5 | 2023-06-05    |
        |  1 | CAO00850R3 | 賣權      | 2023/06 | 南亞股票選擇權 | 2023-01-31     |           85   | 2023-06-05    |
        |  2 | CBO00360R3 | 賣權      | 2023/06 | 中鋼股票選擇權 | 2023-01-31     |           36   | 2023-06-05    |
        |  3 | CCO00430R3 | 賣權      | 2023/06 | 聯電股票選擇權 | 2023-04-20     |           43   | 2023-06-05    |
        |  4 | CCO00440R3 | 賣權      | 2023/06 | 聯電股票選擇權 | 2023-01-31     |           44   | 2023-06-05    |
    === "Schema"
        ```
        {
            code: str, # code
            callput: str, # call/put
            date: str, # date
            name: str, # name
            listing_date: str, # listing date
            expire_price: float64, # strike price
            update_date: str # update date
        }
        ```

----------------------------------
#### Taiwan Futures Real-Time Information taiwan_futures_snapshot (only available to [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)
(updated approximately every 30 seconds)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        df = api.taiwan_futures_snapshot(futures_id="TXF")
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        token = "" # See login section to obtain a token
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_futures_snapshot"
        parameter = {
            "data_id": "TXF", # TXF, TMF, CDF
            # "data_id": "", # fetch all at once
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
        url = "https://api.finmindtrade.com/api/v4/taiwan_futures_snapshot"
        token = "" # See login section to obtain a token
        response = httr::GET(
            url = url,
            query = list(
                data_id="TXF" # TXF, TMF, CDF
                # data_id="" # fetch all at once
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
        |    |   open |   high |   low |   close |   change_price |   change_rate |   average_price |   volume |   total_volume |   amount |   total_amount |   yesterday_volume |   buy_price |   buy_volume |   sell_price |   sell_volume |   volume_ratio | date                    | futures_id   |   TickType |
        |---:|-------:|-------:|------:|--------:|---------------:|--------------:|----------------:|---------:|---------------:|---------:|---------------:|-------------------:|------------:|-------------:|-------------:|--------------:|---------------:|:------------------------|:-------------|-----------:|
        |  0 |  16720 |  16800 | 16714 |   16762 |             51 |          0.31 |         16757.2 |        1 |          52822 |    16762 |      885151394 |              46576 |       16760 |           61 |        16765 |             8 |        1.13 | 2023-06-03 04:59:59.243 | TXFR1        |          2 |
        |  1 |  16720 |  16800 | 16714 |   16762 |             51 |          0.31 |         16757.2 |        1 |          52822 |    16762 |      885151394 |              46576 |       16760 |           61 |        16765 |             8 |        1.13 | 2023-06-03 04:59:59.243 | TXFF3        |          2 |
        |  2 |  16290 |  16291 | 16290 |   16291 |             68 |          0.42 |         16290.5 |        1 |              2 |    16291 |          32581 |                  3 |       16266 |            2 |        16500 |             2 |        0.67 | 2023-06-02 23:01:10.244 | TXFC4        |          1 |
        |  3 |  16409 |  16468 | 16400 |   16449 |             64 |          0.39 |         16431.9 |        1 |            110 |    16449 |        1807505 |                 90 |       16424 |            1 |        16450 |             1 |        1.22 | 2023-06-03 03:00:34.248 | TXFH3        |          1 |
        |  4 |  16300 |  16373 | 16300 |   16335 |             56 |          0.34 |         16340.8 |        1 |             10 |    16335 |         163408 |                  8 |       16315 |            1 |        16355 |             1 |        1.25 | 2023-06-03 03:36:00.561 | TXFL3        |          1 |
    === "Schema"
        ```
        {
            open: float64, # open
            high: float64, # high
            low: float64, # low
            close: float64, # latest transaction price
            change_price: float64, # price change
            change_rate: float64, # percent change
            average_price: float64, # average transaction price
            volume: int64, # volume
            total_volume: int64, # cumulative volume
            amount: str, # transaction amount
            total_amount: str, # cumulative transaction amount
            yesterday_volume: int64, # yesterday's volume
            buy_price: float64, # bid price
            buy_volume: int64, # bid volume
            sell_price: float64, # ask price
            sell_volume: int64, # ask volume
            volume_ratio: float64, # ratio of today's volume to yesterday's
            date: str, # transaction time
            futures_id: str, # futures code
            TickType: str # tick type (0: undetermined, 1: buyer-initiated (trade at ask), 2: seller-initiated (trade at bid))
        }
        ```

----------------------------------
#### Taiwan Options Real-Time Information taiwan_options_snapshot (only available to [sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)
(updated approximately every 30 seconds)

??? note "Contract series codes (monthly, Wednesday-expiry weekly, Friday-expiry weekly)"
    TAIEX options come in three contract series. Pass the corresponding TAIFEX trading-system code as `data_id`:

    | `data_id` | Contract |
    | --- | --- |
    | `TXO` | Monthly |
    | `TX1` `TX2` `TX3` `TX4` `TX5` | Weekly, expiring on the 1st ~ 5th **Wednesday** of the month |
    | `TXU` `TXV` `TXX` `TXY` `TXZ` | Weekly, expiring on the 1st ~ 5th **Friday** of the month |

    Some codes return no data in a given month. This is expected behaviour, not missing data, for two reasons: the contract may not be listed yet (weekly contracts are listed only a limited period before expiry), or that week does not exist in that month (e.g. a month with only 4 Fridays has no 5th-Friday contract).

    Also note that if a contract has not traded yet on the current day, the response carries the price and volume from the **last session in which it did trade**. Use the returned `date` field to tell whether a row is a same-day quote.

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        # Currently only TAIEX options are supported
        # Monthly TXO; Wednesday-expiry weekly TX1~TX5; Friday-expiry weekly TXU, TXV, TXX, TXY, TXZ
        df = api.taiwan_options_snapshot(options_id="TXO")
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        token = "" # See login section to obtain a token
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_options_snapshot"
        parameter = {
            "data_id": "TXO", # TXO(monthly), TX1~TX5(Wed-expiry), TXU/TXV/TXX/TXY/TXZ(Fri-expiry)
            # "data_id": "", # fetch all at once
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
        token = "" # See login section to obtain a token
        url = "https://api.finmindtrade.com/api/v4/taiwan_options_snapshot"
        response = httr::GET(
            url = url,
            query = list(
                data_id="TXO" # TXO(monthly), TX1~TX5(Wed-expiry), TXU/TXV/TXX/TXY/TXZ(Fri-expiry)
                # data_id="" # fetch all at once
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
        |    |   open |   high |   low |   close |   change_price |   change_rate |   average_price |   volume |   total_volume |   amount |   total_amount |   yesterday_volume |   buy_price |   buy_volume |   sell_price |   sell_volume |   volume_ratio | date                    | options_id   |   TickType |
        |---:|-------:|-------:|------:|--------:|---------------:|--------------:|----------------:|---------:|---------------:|---------:|---------------:|-------------------:|------------:|-------------:|-------------:|--------------:|---------------:|:------------------------|:-------------|-----------:|
        |  0 |     46 |     46 |  45.5 |    46   |          -12   |        -20.69 |           45.75 |       17 |             40 |      782 |           1830 |                  2 |         0.6 |            5 |            0 |             0 |        20    | 2023-06-02 13:07:35.299 | TXO14300T3   |          1 |
        |  1 |     60 |     65 |  46.5 |    46.5 |          -17.5 |        -27.34 |           58.76 |        1 |            939 |       46 |          55172 |                936 |        48.5 |            2 |           65 |             3 |        1    | 2023-06-03 02:07:52.807 | TXO15400S3   |          2 |
        |  2 |    905 |    910 | 875   |   875   |          -45   |         -4.89 |          891.25 |        1 |              4 |      875 |           3565 |                  2 |         1.1 |            6 |            0 |             0 |        2    | 2023-06-02 20:06:14.720 | TXO17000U3   |          2 |
        |  3 |    695 |    695 | 695   |   695   |           25   |          3.73 |          695    |        1 |              1 |      695 |            695 |                 13 |         6.3 |            1 |         1030 |             2 |        0.08 | 2023-06-02 15:29:16.150 | TXO16400L3   |          1 |
        |  4 |      0 |      0 |   0   |     0   |            0   |          0    |            0    |        0 |              0 |        0 |              0 |                  0 |         1.1 |            3 |            0 |             0 |        0    | 2023-06-04 08:30:00.000 | TXO15000H3   |          0 |
    === "Schema"
        ```
        {
            open: float64, # open
            high: float64, # high
            low: float64, # low
            close: float64, # latest transaction price
            change_price: float64, # price change
            change_rate: float64, # percent change
            average_price: float64, # average transaction price
            volume: int64, # volume
            total_volume: int64, # cumulative volume
            amount: str, # transaction amount
            total_amount: str, # cumulative transaction amount
            yesterday_volume: int64, # yesterday's volume
            buy_price: float64, # bid price
            buy_volume: int64, # bid volume
            sell_price: float64, # ask price
            sell_volume: int64, # ask volume
            volume_ratio: float64, # ratio of today's volume to yesterday's
            date: str, # transaction time
            options_id: str, # options code
            TickType: str # tick type (0: undetermined, 1: buyer-initiated (trade at ask), 2: seller-initiated (trade at bid))
        }
        ```
