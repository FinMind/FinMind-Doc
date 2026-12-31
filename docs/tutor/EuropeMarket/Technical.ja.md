欧州株のデータとして、次の 1 種類のデータセットを提供しています。

- [欧州株 株価 EuropeStockPrice](https://finmind.github.io/ja/tutor/EuropeMarket/Technical/#europestockprice)

データセットごとの一覧は次のとおりです。

- [欧州株 銘柄一覧 EuropeStockInfo](https://finmind.github.io/ja/tutor/EuropeMarket/Technical/#europestockinfo)

上記のデータの使い方を順に説明します。各データの schemas の詳細は [finmindapi](http://api.finmindtrade.com/docs#/default/method_api_v3_data_get) をご覧ください

#### 欧州株 銘柄一覧 EuropeStockInfo

- 欧州の全上場銘柄の銘柄名、コード、業種を一覧にしたデータです
- データメンテナンス記録：[EuropeStockInfo の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/EuropeStockInfo)

!!! example
   ```python
   import requests
   import pandas as pd

   url = 'https://api.finmindtrade.com/api/v4/data'
   token = "" # ログインのページを参照してキーを取得
   headers = {"Authorization": f"Bearer {token}"}
   parameter = {
      "dataset": "EuropeStockInfo"
   }
   data = requests.get(url, headers=headers, params=parameter)
   data = data.json()
   data = pd.DataFrame(data['data'])
   print(data.head())
   ```
!!! output
    === "DataFrame"
         |    | date       | stock_id   | Market             | stock_name         |
         |---:|:-----------|:-----------|:-------------------|:-------------------|
         |  0 | 2019-01-14 | 2CRSI.PA   | Euronext Paris     | 2CRSI              |
         |  1 | 2019-01-14 | AAA.AS     | Euronext Amsterdam | AP ALTERNAT ASSETS |
         |  2 | 2019-01-14 | AALB.AS    | Euronext Amsterdam | AALBERTS INDUSTR   |
         |  3 | 2019-01-14 | AB.PA      | Euronext Paris     | AB SCIENCE         |
         |  4 | 2019-01-14 | ABCA.PA    | Euronext Paris     | ABC ARBITRAGE      |
    === "Schema"
        ```
        {
            date: str,
            stock_id: str,
            Market: str,
            stock_name: str
        }
        ```

#### 欧州株 株価 EuropeStockPrice

- データメンテナンス記録：[EuropeStockPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/EuropeStockPrice)

!!! example
   ```python
   import requests
   import pandas as pd

   url = 'https://api.finmindtrade.com/api/v4/data'
   token = "" # ログインのページを参照してキーを取得
   headers = {"Authorization": f"Bearer {token}"}
   parameter = {
       "dataset": "EuropeStockPrice",
       "data_id": "AALB.AS",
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
         |    | date       | stock_id   |   Adj_Close |   Close |   High |   Low |   Open |   Volume |
         |---:|:-----------|:-----------|------------:|--------:|-------:|------:|-------:|---------:|
         |  0 | 2020-06-16 | AALB.AS    |       26.82 |   28.37 |  29.03 | 27.99 |  28.35 |   603839 |
         |  1 | 2020-06-17 | AALB.AS    |       26.81 |   28.35 |  28.88 | 28.26 |  28.38 |   512502 |
         |  2 | 2020-06-18 | AALB.AS    |       27.15 |   28.71 |  29.05 | 28.01 |  28.34 |   452985 |
         |  3 | 2020-06-19 | AALB.AS    |       26.47 |   28    |  29    | 27.97 |  29    |  1466512 |
         |  4 | 2020-06-22 | AALB.AS    |       26.57 |   28.1  |  28.34 | 27.5  |  28    |   281713 |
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