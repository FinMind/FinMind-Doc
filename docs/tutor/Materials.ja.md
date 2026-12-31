コモディティ市場のデータとして、次の 2 種類のデータセットを提供しています。

- [金価格 GoldPrice](https://finmind.github.io/ja/tutor/Materials/#goldprice)

- [原油価格 CrudeOilPrices](https://finmind.github.io/ja/tutor/Materials/#crudeoilprices)

データセットで利用できる原油の一覧です。現在 2 種類に対応しています


| data_id 	| Brent  	| WTI    	|
|---------	|--------	|--------	|
| 原油    	| ブレント 	| WTI 	|


#### 金価格 GoldPrice

- データメンテナンス記録：[GoldPrice の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/GoldPrice)

!!! example
     ```python
     import requests
     import pandas as pd

     url = 'https://api.finmindtrade.com/api/v4/data'
     token = "" # ログインのページを参照してキーを取得
     headers = {"Authorization": f"Bearer {token}"}
     parameter = {
          "dataset": "GoldPrice",
          "start_date": "2020-01-01",
          "end_date": "2020-01-02",
     }
     data = requests.get(url, headers=headers, params=parameter)
     data = data.json()
     data = pd.DataFrame(data['data'])
     print(data.head())

     Price                 date
     0  1517.2  2020-01-01 00:00:01
     1  1517.2  2020-01-01 00:03:01
     2  1517.2  2020-01-01 00:08:02
     3  1517.2  2020-01-01 00:13:02
     4  1517.2  2020-01-01 00:18:01
     ```
!!! output
    === "Schema"
        ```
        {
            Price: float32,
            date: str
        }
        ```

#### 原油価格 CrudeOilPrices

!!! example
     ```python
     import requests
     import pandas as pd

     url = 'https://api.finmindtrade.com/api/v4/data'
     token = "" # ログインのページを参照してキーを取得
     headers = {"Authorization": f"Bearer {token}"}
     parameter = {
          "dataset": "CrudeOilPrices",
          "data_id": "WTI",
          "start_date": "2020-01-01",
          "end_date": "2020-01-08",
     }
     data = requests.get(url, headers=headers, params=parameter)
     data = data.json()
     data = pd.DataFrame(data['data'])
     print(data.head())

          date name  price
     0  2020-01-02  WTI  61.17
     1  2020-01-03  WTI     63
     2  2020-01-06  WTI  63.27
     3  2020-01-07  WTI   62.7
     4  2020-01-08  WTI  59.65
     ```
!!! output
    === "Schema"
        ```
        {
            date: str,
            name: str,
            price: float64
        }
        ```

??? note "データ更新について"
    本データは原油の**現物価格（spot price）**であり、リアルタイムの気配ではありません。最新のデータは通常、数取引日（約 1 週間）遅れて更新されます。市場でよく見られる原油**先物のリアルタイム価格**とも異なります。検索結果の最新の `date` を基準にしてください。