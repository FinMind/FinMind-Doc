日本株のデータとして、次の 1 種類のデータセットを提供しています。

- [日本株 株価 JapanStockPrice](https://finmind.github.io/ja/tutor/JapanMarket/Technical/#japanstockprice)

データセットごとの一覧は次のとおりです。

- [日本株 銘柄一覧 JapanStockInfo](https://finmind.github.io/ja/tutor/JapanMarket/Technical/#japanstockinfo)

上記のデータの使い方を順に説明します。各データの schemas の詳細は [finmindapi](http://api.finmindtrade.com/docs#/default/method_api_v3_data_get) をご覧ください

#### 日本株 銘柄一覧 JapanStockInfo

- 日本の全上場銘柄の銘柄名、コード、業種を一覧にしたデータです
- データメンテナンス記録：[JapanStockInfo の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/JapanStockInfo)

!!! example
   ```python
   import requests
   import pandas as pd

   url = 'https://api.finmindtrade.com/api/v4/data'
   token = "" # ログインのページを参照してキーを取得
   headers = {"Authorization": f"Bearer {token}"}
   parameter = {
      "dataset": "JapanStockInfo"
   }
   data = requests.get(url, headers=headers, params=parameter)
   data = data.json()
   data = pd.DataFrame(data['data'])
   print(data.head())
   ```
!!! output
    === "DataFrame"
         |    | date       | stock_id   | Exchange   | Sector        | stock_name                |
         |---:|:-----------|:-----------|:-----------|:--------------|:--------------------------|
         |  0 | 2019-01-14 | 1301.T     | XTKS       | Food Products | Kyokuyo Co. Ltd.          |
         |  1 | 2019-01-14 | 1332.T     | XTKS       | Fishing       | Nippon Suisan Kaisha Ltd. |
         |  2 | 2019-01-14 | 1333.T     | XTKS       | Food Products | Maruha Nichiro Corp.      |
         |  3 | 2019-01-14 | 1352.T     | XTKS       | Food Retail   | Hohsui Corp.              |
         |  4 | 2019-01-14 | 1376.T     | XTKS       | Farming       | Kaneko Seeds Co. Ltd.     |
    === "Schema"
        ```
        {
            date: str,
            stock_id: str,
            Exchange: str,
            Sector: str,
            stock_name: str
        }
        ```

#### 日本株 株価 JapanStockPrice


- データメンテナンス記録：[JapanStockPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/JapanStockPrice)

!!! example
   ```python
   import requests
   import pandas as pd

   url = 'https://api.finmindtrade.com/api/v4/data'
   token = "" # ログインのページを参照してキーを取得
   headers = {"Authorization": f"Bearer {token}"}
   parameter = {
      "dataset": "JapanStockPrice",
      "data_id": "7203.T",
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
         |  0 | 2020-06-16 | 7203.T     |     1347.98 |  1404.2 | 1411.4 | 1368.6 | 1376   | 36452000 |
         |  1 | 2020-06-17 | 7203.T     |     1333.2  |  1388.8 | 1401   | 1381   | 1400   | 23684000 |
         |  2 | 2020-06-18 | 7203.T     |     1322.26 |  1377.4 | 1388   | 1368.6 | 1376   | 17525500 |
         |  3 | 2020-06-19 | 7203.T     |     1315.35 |  1370.2 | 1382.4 | 1365   | 1381.6 | 29101500 |
         |  4 | 2020-06-22 | 7203.T     |     1309.01 |  1363.6 | 1374   | 1356   | 1359.8 | 14133000 |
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