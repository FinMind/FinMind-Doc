台湾株のリアルタイムデータとして、次の 4 種類のデータセットを提供しています。

??? note "台湾株のリアルタイムデータの利用には、会員センターで氏名・電話番号・住所の登録が必要です"
    台湾証券取引所の規定により、台湾株のリアルタイムデータ（[taiwan_stock_tick_snapshot](https://finmind.github.io/ja/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshotsponsor)）をご利用の方は、**2027-01-31** までに[会員センター](https://finmindtrade.com/analysis/#/account/user)で氏名、電話番号、住所を登録する必要があります（会員登録時にまとめて入力することもできます）。登録内容はいつでも確認・変更できます。

    登録しない場合：

    - **2027-01-31 まで**：引き続き通常どおり利用できますが、API のレスポンスに登録をお願いする `profile_notice` フィールドが追加されます。
    - **2027-01-31 から**：台湾株のリアルタイムデータを取得できなくなります。API は HTTP 403 エラーを返し、エラーメッセージに会員センターのリンクが付きます。

    データの利用目的は[プライバシーポリシー](https://finmind.github.io/ja/PrivacyPolicy/#realtime-profile)をご覧ください。


- [台湾株 リアルタイム情報 taiwan_stock_tick_snapshot](https://finmind.github.io/ja/tutor/TaiwanMarket/RealTime/#taiwan_stock_tick_snapshotsponsor)
- [先物・オプション リアルタイム気配の対象一覧 TaiwanFutOptTickInfo](https://finmind.github.io/ja/tutor/TaiwanMarket/RealTime/#taiwanfutopttickinfo)
- [台湾先物 リアルタイム情報 taiwan_futures_snapshot](https://finmind.github.io/ja/tutor/TaiwanMarket/RealTime/#taiwan_futures_snapshotsponsor)
- [台湾オプション リアルタイム情報 taiwan_options_snapshot](https://finmind.github.io/ja/tutor/TaiwanMarket/RealTime/#taiwan_options_snapshotsponsor)


----------------------------------
#### 台湾株 リアルタイム情報 taiwan_stock_tick_snapshot（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（Sponsor 会員は 10 秒ごとに更新。Sponsor Pro 会員は 1 秒ごとに更新し、ワラントは取引の活発さに応じて段階的に更新します。詳しくは下記の「ワラントの検索」をご覧ください）

??? note "Sponsor 会員と Sponsor Pro 会員の違い"
    | | Sponsor | Sponsor Pro |
    |---|---|---|
    | 更新頻度 | 10 秒ごと | 1 秒ごと（ワラントは取引の活発さに応じて段階的に、約 1 ~ 10 秒） |
    | 返されるフィールド | 下記の Schema で「Sponsor Pro」の表記がないフィールド | 全フィールド。Schema で「Sponsor Pro」と表記された次の 24 フィールドも含みます：前日終値、ストップ高・ストップ安価格、最良 5 本気配の価格と数量、売り手主導・買い手主導の出来高、時間外固定価格取引の出来高、引けの表示、および取引時間中の端株に関する 13 フィールド（`odd_lot_*`） |
    | 上場・店頭の寄付前試算約定（08:30 ~ 09:00） | なし | あり。下記の「上場・店頭の寄付前試算約定」をご覧ください |
    | 上場・店頭の取引時間中の端株気配（09:00 ~ 13:30、13:40 以降は時間外の端株を含む） | なし | あり。下記の「上場・店頭の取引時間中の端株気配」をご覧ください |

    下記の output の例は、Sponsor Pro 会員に返される内容です。

??? note "上場・店頭の寄付前試算約定（Sponsor Pro）"
    * 08:30 ~ 09:00 にまだ約定していない上場・店頭株式については、寄付前の試算約定情報を返します：`close` は試算約定価格、`volume`、`total_volume` は試算約定の累計数量、`date` の時刻は試算約定の時刻、`TickType` は 0 です
    * 09:00 の寄付後は実際の約定に基づきます。まだ約定のない銘柄は、`close` が前日終値、`volume`、`total_volume` が 0 になります
    * 興櫃株式には寄付前の試算約定はありません

??? note "上場・店頭の取引時間中の端株気配（Sponsor Pro）"
    * 個別銘柄の各行に、同じ銘柄の取引時間中の端株気配が付きます。フィールドはすべて `odd_lot_` で始まります。説明は下記の Schema をご覧ください
    * 取引時間中の端株は 09:00 ~ 13:30 です。13:40 以降は時間外の端株を含みます（約定価格、時刻、最良気配は時間外の端株、累計出来高は取引時間中＋時間外の合計）
    * `odd_lot_open`、`odd_lot_high`、`odd_lot_low` は取引時間中の端株の値です。引け後は最良気配の数量が 0 になります
    * 端株の数量に関するフィールド（`odd_lot_total_volume`、`odd_lot_buy_volume`、`odd_lot_sell_volume`）の単位は株です。通常取引の数量に関するフィールドの単位は張（1張＝1,000株）です
    * `odd_lot_is_simulated` が True の場合、端株の価格と数量は試算約定の情報であり、実際の約定ではありません
    * 提供対象は上場・店頭株式のみです。興櫃株式の `odd_lot_*` フィールドは null です

??? note "ワラントの検索"
    `data_id` にはワラントコード（6 桁、例：`030001`、`05170T`）も指定できます。個別銘柄のコードと同じ list に入れてまとめて検索でき、結果はリクエストした `data_id` の順に返ります。

    * `data_id` を指定しない場合（全件一括）は**ワラントを含まず**、個別銘柄のみを返します。ワラントを取得するにはワラントコードを指定してください
    * 返されるフィールドは個別銘柄と同じです：Sponsor 会員は 20 フィールド、Sponsor Pro 会員は 44 フィールド（最良 5 本気配を含む）
    * 更新頻度：Sponsor 会員は 10 秒ごと。Sponsor Pro 会員は取引の活発さに応じて段階的に、直近 300 秒以内に約定のあるワラントは約 1 秒ごと、直近 5 取引日以内に約定のあるワラントは約 5 秒ごと、その他のワラントは約 10 秒ごとです
    * 当日にまだ約定のないワラントは、`close`、`open`、`high`、`low` が前日終値、`date` が最後に気配が更新された時刻になります（個別銘柄と同じ）

    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        # api.login_by_token(api_token='token')
        # 単一のワラントを検索
        df = api.taiwan_stock_tick_snapshot(stock_id="030001")
        # 個別銘柄とワラントをまとめて検索
        df = api.taiwan_stock_tick_snapshot(stock_id=["2330", "030001", "05170T"])
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        parameter = {
            "data_id": ["2330", "030001", "05170T"],  # 個別銘柄とワラントをまとめて検索
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = pd.DataFrame(resp.json()["data"])
        print(data[["stock_id", "date", "close", "total_volume"]])
        ```

??? note "2027-02-01 から 1 回のリクエストにつき最大 50 銘柄"
    台湾証券取引所の規定により、2027-02-01 から、台湾株リアルタイム気配の snapshot は 1 回のリクエストにつき最大 50 銘柄となります。また、data_id を指定せずに全銘柄を一括取得することはできなくなります。data_id を分割して指定してください（1 回あたり最大 50 銘柄）。

    2027-01-31 までは、引き続き `data_id` を指定せずに（または `data_id=""` で）全銘柄を一括取得できます。分割取得の例は下記の「Python-request」タブをご覧ください。

??? note "2027-01-31 までに氏名・電話番号・住所の登録が必要です"
    本データセットをご利用の方は、2027-01-31 までに[会員センター](https://finmindtrade.com/analysis/#/account/user)で氏名、電話番号、住所を登録する必要があります。期限前は未登録でも利用でき、レスポンスに `profile_notice` のお知らせが付きます。2027-01-31 から、未登録の方は台湾株のリアルタイムデータを取得できなくなります。API は HTTP 403 エラーを返し、エラーメッセージに会員センターのリンクが付きます。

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
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        parameter = {
            "data_id": "2330",
            # "data_id": ["2330", "2317"], # 複数を一括取得（台湾証券取引所の規定により、2027-02-01 から 1 回あたり最大 50 銘柄）
            # "data_id": "", # 全件を一括取得（2027-01-31 まで利用可能）
        }
        resp = requests.get(url, headers=headers, params=parameter)
        data = resp.json()
        data = pd.DataFrame(data["data"])
        print(data.head())

        # 複数銘柄を分割して取得（台湾証券取引所の規定により、2027-02-01 から 1 回あたり最大 50 銘柄）
        stock_ids = ["2330", "2317", "2454", "2303", "0050"]  # 検索する銘柄の一覧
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
        token = "" # ログインのページを参照してキーを取得
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        response = httr::GET(
        url = url,
        query = list(
            data_id="2330",
            # data_id=c("2330", "2317"), # 複数を一括取得（台湾証券取引所の規定により、2027-02-01 から 1 回あたり最大 50 銘柄）
            # data_id="", # 全件を一括取得（2027-01-31 まで利用可能）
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
        |    |      amount |   average_price |   buy_price |   buy_volume |   change_price |   change_rate |   close |   high |   low |   open |   sell_price |   sell_volume |   total_amount |   total_volume |   volume |   volume_ratio |   yesterday_volume | date                       |   stock_id |   TickType |   yesterday_close |   limit_up |   limit_down | buy_prices                               | buy_volumes               | sell_prices                              | sell_volumes              |   inside_volume |   outside_volume |   after_hours_volume | is_closed   | odd_lot_date               |   odd_lot_open |   odd_lot_high |   odd_lot_low |   odd_lot_close |   odd_lot_change_price |   odd_lot_change_rate |   odd_lot_total_volume |   odd_lot_buy_price |   odd_lot_buy_volume |   odd_lot_sell_price |   odd_lot_sell_volume | odd_lot_is_simulated   |
        |---:|------------:|----------------:|------------:|-------------:|---------------:|--------------:|--------:|-------:|------:|-------:|-------------:|--------------:|---------------:|---------------:|---------:|---------------:|-------------------:|:---------------------------|-----------:|-----------:|------------------:|-----------:|-------------:|:-----------------------------------------|:--------------------------|:-----------------------------------------|:--------------------------|----------------:|-----------------:|---------------------:|:------------|:---------------------------|---------------:|---------------:|--------------:|----------------:|-----------------------:|----------------------:|-----------------------:|--------------------:|---------------------:|---------------------:|----------------------:|:-----------------------|
        |  0 | 24634000000 |         2167.41 |        2180 |          145 |             35 |          1.63 |    2180 |   2180 |  2135 |   2145 |         2185 |           861 |    81678845850 |          37685 |    11300 |           0.82 |              45893 | 2026-11-27 13:30:00.000000 |       2330 |          2 |              2145 |       2355 |         1935 | [2180.0, 2175.0, 2170.0, 2165.0, 2160.0] | [145, 1010, 17, 102, 297] | [2185.0, 2190.0, 2195.0, 2200.0, 2205.0] | [861, 359, 309, 1016, 61] |           19927 |            16381 |                   39 | True        | 2026-11-27 14:30:00.000000 |           2145 |           2175 |          2135 |            2175 |                     30 |                   1.4 |                1380491 |                2170 |                    0 |                 2175 |                     0 | False                  |
    === "Schema"
        ```
        {
            amount: int32, # 売買代金
            average_price: float64, # 平均約定価格
            buy_price: float64, # 買い気配値
            buy_volume: int64, # 買い気配数量
            change_price: str, # 前日比
            change_rate: float64, # 前日比（%）
            close: float64, # 最新の約定価格
            high: float64, # 高値
            low: float64, # 安値
            open: float64, # 始値
            sell_price: float64, # 売り気配値
            sell_volume: int64, # 売り気配数量
            total_amount: int32, # 累計売買代金
            total_volume: int64, # 累計出来高
            volume: int64, # 出来高
            volume_ratio: float64, # 前日と当日の出来高比率
            yesterday_volume: int64, # 前日の出来高
            date: str, # 約定時刻
            stock_id: str, # 銘柄コード
            TickType: str # 約定の種類 (0: 判定不能, 1: 外盤（買い手主導、売り気配で約定）, 2: 内盤（売り手主導、買い気配で約定）),
            yesterday_close: float64, # （Sponsor Pro）前日終値
            limit_up: float64, # （Sponsor Pro）ストップ高価格（興櫃株式は null）
            limit_down: float64, # （Sponsor Pro）ストップ安価格（興櫃株式は null）
            buy_prices: list, # （Sponsor Pro）買い気配 1 ~ 5 本目の価格（1 本目は buy_price と同じ。成行注文の価格は 0）
            buy_volumes: list, # （Sponsor Pro）買い気配 1 ~ 5 本目の数量
            sell_prices: list, # （Sponsor Pro）売り気配 1 ~ 5 本目の価格（1 本目は sell_price と同じ。成行注文の価格は 0）
            sell_volumes: list, # （Sponsor Pro）売り気配 1 ~ 5 本目の数量
            inside_volume: int64, # （Sponsor Pro）内盤（売り手主導）の出来高
            outside_volume: int64, # （Sponsor Pro）外盤（買い手主導）の出来高
            after_hours_volume: int64, # （Sponsor Pro）時間外固定価格取引の出来高
            is_closed: bool, # （Sponsor Pro）引けの表示（True は取引終了を表します）
            odd_lot_date: str, # （Sponsor Pro）端株の直近の約定時刻（13:40 以降は時間外の端株）
            odd_lot_open: float64, # （Sponsor Pro）端株の始値（取引時間中の端株）
            odd_lot_high: float64, # （Sponsor Pro）端株の高値（取引時間中の端株）
            odd_lot_low: float64, # （Sponsor Pro）端株の安値（取引時間中の端株）
            odd_lot_close: float64, # （Sponsor Pro）端株の約定価格（13:40 以降は時間外の端株）
            odd_lot_change_price: float64, # （Sponsor Pro）端株の前日比
            odd_lot_change_rate: float64, # （Sponsor Pro）端株の騰落率（%）
            odd_lot_total_volume: int64, # （Sponsor Pro）端株の累計出来高（株。13:40 以降は取引時間中＋時間外の合計）
            odd_lot_buy_price: float64, # （Sponsor Pro）端株の最良買い気配値（13:40 以降は時間外の端株）
            odd_lot_buy_volume: int64, # （Sponsor Pro）端株の最良買い気配数量（株）
            odd_lot_sell_price: float64, # （Sponsor Pro）端株の最良売り気配値（13:40 以降は時間外の端株）
            odd_lot_sell_volume: int64, # （Sponsor Pro）端株の最良売り気配数量（株）
            odd_lot_is_simulated: bool # （Sponsor Pro）端株の試算約定かどうか（True は試算約定で、実際の約定ではありません）
        }
        ```

??? note "出来高の単位と興櫃株式のフィールドについて"
    * 通常取引の出来高と気配数量に関するフィールド（`volume`、`total_volume`、`yesterday_volume`、`buy_volume`、`sell_volume`、`buy_volumes`、`sell_volumes`、`inside_volume`、`outside_volume`、`after_hours_volume`）の単位：上場・店頭株式は張（1張＝1,000株）、興櫃株式は株です
    * 取引時間中の端株の数量に関するフィールド（`odd_lot_total_volume`、`odd_lot_buy_volume`、`odd_lot_sell_volume`）の単位は株です
    * 興櫃株式には取引時間中の端株がなく、`odd_lot_*` フィールドは null です
    * 興櫃株式には値幅制限がなく、`limit_up`、`limit_down` は null です
    * 興櫃株式は最良気配のみを提供します。`buy_prices`、`buy_volumes`、`sell_prices`、`sell_volumes` は 1 本目のみ値があり、2 ~ 5 本目は 0 です

!!! info "data_id の指数コード"
    `data_id` は個別銘柄コードのほかに、91 個の指数コード（3 桁）にも対応しています。例：`001` = 加権指数。指数で返されるフィールドは個別銘柄と異なります。詳しくは下記の[台湾株価指数 リアルタイム情報](#taiwan_stock_tick_snapshot-indexsponsor)をご覧ください。

----------------------------------
#### 台湾株価指数 リアルタイム情報 taiwan_stock_tick_snapshot index（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
台湾株のリアルタイム情報と同じ API を使用し、`data_id` に指数コード（3 桁）を指定すると、指数のリアルタイム情報を取得できます。例：`001` = 加権指数、`101` = TPEx 指数。全 91 指数の一覧は[台湾株価指数コード対照表](IndexCodes.md)をご覧ください。

??? note "指数と個別銘柄では返されるフィールドが異なります"
    指数は下記の Schema に記載されたフィールドのみを返します。個別銘柄の気配（`buy_price`、`buy_volume`、`sell_price`、`sell_volume`、`buy_prices`、`buy_volumes`、`sell_prices`、`sell_volumes`）と約定の種類（`TickType`）はなく、`yesterday_close`、`limit_up`、`limit_down`、`inside_volume`、`outside_volume`、`after_hours_volume`、`is_closed`、取引時間中の端株フィールド `odd_lot_*` もありません。その代わり、指数名 `name` が追加されます。Sponsor 会員と Sponsor Pro 会員で返される指数のフィールドは同じです。

    `data_id` が空の場合（全件一括）、個別銘柄と指数が同じ表で返されます。`stock_id` の桁数で区別できます（指数は 3 桁）。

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
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        parameter = {
            "data_id": "001",
            # "data_id": ["001", "101"], # 複数を一括取得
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
        token = "" # ログインのページを参照してキーを取得
        url = "https://api.finmindtrade.com/api/v4/taiwan_stock_tick_snapshot"
        response = httr::GET(
        url = url,
        query = list(
            data_id="001",
            # data_id=c("001", "101"), # 複数を一括取得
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
        |    |    open |    high |     low |   close |   change_price |   change_rate |   average_price |   volume |   total_volume |      amount |   total_amount |   yesterday_volume |   volume_ratio | date                |   stock_id | name     |
        |---:|--------:|--------:|--------:|--------:|---------------:|--------------:|----------------:|---------:|---------------:|------------:|---------------:|-------------------:|---------------:|:--------------------|-----------:|:---------|
        |  0 | 35899.5 | 37108.2 | 35442.4 | 36811.9 |          778.6 |          2.16 |               0 |   363837 |       15776245 | 38042420910 |  1079165406470 |           16796828 |           0.94 | 2026-11-23 13:33:00 |        001 | 加權指數 |
    === "Schema"
        ```
        {
            open: float64, # 指数の始値
            high: float64, # 指数の高値
            low: float64, # 指数の安値
            close: float64, # 指数の最新値
            change_price: float64, # 前日比（ポイント）
            change_rate: float64, # 前日比（%）
            average_price: float64, # 指数には平均価格がないため、0 に固定
            volume: int64, # 出来高（張、1張＝1,000株）
            total_volume: int64, # 累計出来高（張）
            amount: int64, # 売買代金（台湾ドル）
            total_amount: int64, # 累計売買代金（台湾ドル）
            yesterday_volume: int64, # 前日の出来高（張）
            volume_ratio: float64, # 前日と当日の出来高比率
            date: str, # 更新時刻
            stock_id: str, # 指数コード（3 桁）
            name: str # 指数名
        }
        ```

----------------------------------
#### 先物・オプション リアルタイム気配の対象一覧 TaiwanFutOptTickInfo
現在、台湾加権指数先物と台湾加権指数オプションのリアルタイム気配に対応しています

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
        token = "" # ログインのページを参照してキーを取得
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
        token = "" # ログインのページを参照してキーを取得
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
            code: str, # コード
            callput: str, # コール／プット
            date: str, # 日付
            name: str, # 名称
            listing_date: str, # 上場日
            expire_price: float64, # 権利行使価格
            update_date: str # 更新日
        }
        ```

----------------------------------
#### 台湾先物 リアルタイム情報 taiwan_futures_snapshot（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（約 30 秒ごとに更新）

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
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_futures_snapshot"
        parameter = {
            "data_id": "TXF", # TXF, TMF, CDF
            # "data_id": "", # 全件を一括取得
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
        token = "" # ログインのページを参照してキーを取得
        response = httr::GET(
            url = url,
            query = list(
                data_id="TXF" # TXF, TMF, CDF
                # data_id="" # 全件を一括取得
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
            open: float64, # 始値
            high: float64, # 高値
            low: float64, # 安値
            close: float64, # 最新の約定価格
            change_price: float64, # 前日比
            change_rate: float64, # 前日比（%）
            average_price: float64, # 平均約定価格
            volume: int64, # 出来高
            total_volume: int64, # 累計出来高
            amount: str, # 売買代金
            total_amount: str, # 累計売買代金
            yesterday_volume: int64, # 前日の出来高
            buy_price: float64, # 買い気配値
            buy_volume: int64, # 買い気配数量
            sell_price: float64, # 売り気配値
            sell_volume: int64, # 売り気配数量
            volume_ratio: float64, # 前日と当日の出来高比率
            date: str, # 約定時刻
            futures_id: str, # 先物コード
            TickType: str # 約定の種類 (0: 判定不能, 1: 外盤（買い手主導、売り気配で約定）, 2: 内盤（売り手主導、買い気配で約定）)
        }
        ```

----------------------------------
#### 台湾オプション リアルタイム情報 taiwan_options_snapshot（[Sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) 会員限定）
（約 30 秒ごとに更新）

??? note "契約シリーズのコード（月次、水曜満期の週次、金曜満期の週次）"
    台湾加権指数オプションには 3 つの契約シリーズがあります。`data_id` には対応する台湾先物取引所の取引システムのコードを指定してください：

    | `data_id` | 契約 |
    | --- | --- |
    | `TXO` | 月次オプション |
    | `TX1` `TX2` `TX3` `TX4` `TX5` | 週次オプション。当月の第 1 ~ 5 **水曜日**が満期 |
    | `TXU` `TXV` `TXX` `TXY` `TXZ` | 週次オプション。当月の第 1 ~ 5 **金曜日**が満期 |

    一部のコードは特定の月にデータがないことがありますが、これは正常であり、データの欠落ではありません。理由は 2 つあります。1 つはその契約がまだ上場していないこと（週次オプションは満期前の一定期間に上場します）、もう 1 つはその月に該当する週が存在しないことです（たとえば金曜日が 4 回しかない月には、第 5 金曜日の契約はありません）。

    また、当日にまだ約定がない契約については、その契約の**最後に約定があったとき**の価格と数量を返します。当日のリアルタイム気配かどうかは、返された `date` フィールドで判断してください。

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        # 現在は台湾加権指数オプションのみに対応
        # 月次は TXO、水曜満期の週次は TX1~TX5、金曜満期の週次は TXU, TXV, TXX, TXY, TXZ
        df = api.taiwan_options_snapshot(options_id="TXO")
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd
        token = "" # ログインのページを参照してキーを取得
        headers = {"Authorization": f"Bearer {token}"}
        url = "https://api.finmindtrade.com/api/v4/taiwan_options_snapshot"
        parameter = {
            "data_id": "TXO", # TXO(月次), TX1~TX5(水曜満期), TXU/TXV/TXX/TXY/TXZ(金曜満期)
            # "data_id": "", # 全件を一括取得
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
        token = "" # ログインのページを参照してキーを取得
        url = "https://api.finmindtrade.com/api/v4/taiwan_options_snapshot"
        response = httr::GET(
            url = url,
            query = list(
                data_id="TXO" # TXO(月次), TX1~TX5(水曜満期), TXU/TXV/TXX/TXY/TXZ(金曜満期)
                # data_id="" # 全件を一括取得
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
            open: float64, # 始値
            high: float64, # 高値
            low: float64, # 安値
            close: float64, # 最新の約定価格
            change_price: float64, # 前日比
            change_rate: float64, # 前日比（%）
            average_price: float64, # 平均約定価格
            volume: int64, # 出来高
            total_volume: int64, # 累計出来高
            amount: str, # 売買代金
            total_amount: str, # 累計売買代金
            yesterday_volume: int64, # 前日の出来高
            buy_price: float64, # 買い気配値
            buy_volume: int64, # 買い気配数量
            sell_price: float64, # 売り気配値
            sell_volume: int64, # 売り気配数量
            volume_ratio: float64, # 前日と当日の出来高比率
            date: str, # 約定時刻
            options_id: str, # オプションコード
            TickType: str # 約定の種類 (0: 判定不能, 1: 外盤（買い手主導、売り気配で約定）, 2: 内盤（売り手主導、買い気配で約定）)
        }
        ```
