英国株のデータとして、次の 1 種類のデータセットを提供しています。

- [英国株 株価 UKStockPrice](https://finmind.github.io/ja/tutor/UnitedKingdomMarket/Technical/#ukstockprice)

データセットごとの一覧は次のとおりです。

- [英国株 銘柄一覧 UKStockInfo](https://finmind.github.io/ja/tutor/UnitedKingdomMarket/Technical/#ukstockinfo)

上記のデータの使い方を順に説明します。各データの schemas の詳細は [finmindapi](http://api.finmindtrade.com/docs#/default/method_api_v3_data_get) をご覧ください

#### 英国株 銘柄一覧 UKStockInfo

- 英国の全上場銘柄の銘柄名、コード、業種を一覧にしたデータです
- データメンテナンス記録：[UKStockInfo の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/UKStockInfo)

!!! example
   ```python
   import requests
   import pandas as pd

   url = 'https://api.finmindtrade.com/api/v4/data'
   token = "" # ログインのページを参照してキーを取得
   headers = {"Authorization": f"Bearer {token}"}
   parameter = {
      "dataset": "UKStockInfo"
   }
   data = requests.get(url, headers=headers, params=parameter)
   data = data.json()
   data = pd.DataFrame(data['data'])
   print(data.head())
   ```
!!! output
    === "DataFrame"
         |    | date       | stock_id   | Country   | stock_name      |
         |---:|:-----------|:-----------|:----------|:----------------|
         |  0 | 2019-01-31 | 01IC.L     | USD       | QUEBEC FRN20    |
         |  1 | 2019-01-31 | 01IE.L     | USD       | ROY.BK.SCOTSERB |
         |  2 | 2019-01-31 | 01KG.L     | GBP       | SCOT.AMER.8%DB. |
         |  3 | 2019-01-31 | 01LQ.L     | GBP       | SCOT.PWR.UK6T23 |
         |  4 | 2019-01-31 | 01LT.L     | GBP       | RES.MORT.4CTBRA |
    === "Schema"
        ```
        {
            date: str,
            stock_id: str,
            Country: str,
            stock_name: str
        }
        ```


#### 英国株 株価 UKStockPrice

- データメンテナンス記録：[UKStockPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/UKStockPrice)

!!! example
   ```python
   import requests
   import pandas as pd

   url = 'https://api.finmindtrade.com/api/v4/data'
   token = "" # ログインのページを参照してキーを取得
   headers = {"Authorization": f"Bearer {token}"}
   parameter = {
      "dataset": "UKStockPrice",
      "data_id": "BP.L",
      "start_date": "2020-06-16",
      "end_date": "2021-06-16",
   }
   data = requests.get(url, headers=headers, params=parameter)
   data = data.json()
   data = pd.DataFrame(data['data'])
   print(data.head())
   ```
!!! output
    === "DataFrame"
         |    | date       | stock_id   |   Adj_Close |   Close |   High |    Low |   Open |   Volume |
         |---:|:-----------|:-----------|------------:|--------:|-------:|-------:|-------:|---------:|
         |  0 | 2020-06-16 | BP.L       |      290.26 |  321.65 | 331.8  | 318.65 | 322.15 | 55470516 |
         |  1 | 2020-06-17 | BP.L       |      285.84 |  316.75 | 328.35 | 315.1  | 322.85 | 38005133 |
         |  2 | 2020-06-18 | BP.L       |      284.13 |  314.85 | 316.7  | 308.9  | 313.9  | 33988764 |
         |  3 | 2020-06-19 | BP.L       |      290.08 |  321.45 | 325.95 | 315.7  | 316.8  | 95409968 |
         |  4 | 2020-06-22 | BP.L       |      284.67 |  315.45 | 318.9  | 311.1  | 318.15 | 58369094 |
    === "Schema"
        ```
        {
            date: str,
            stock_id: str,
            Adj_Close: float32,
            Close: float32,
            High: float32,
            Low: float32,
            Open: float32,
            Volume: int64
        }
        ```

