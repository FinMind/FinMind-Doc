為替市場のデータとして、次の 19 通貨のデータセットを提供しています。 

- [外国為替レート（対台湾ドル） TaiwanExchangeRate](https://finmind.github.io/ja/tutor/ExchangeRate/#taiwanexchangerate)

データセットで利用できる通貨の一覧です。現在 19 通貨に対応しています

| data_id 	| AUD  	| CAD    	| CHF      	| CNY    	| EUR  	| GBP  	| HKD  	| IDR    	| JPY  	| KRW  	| MYR    	| NZD  	| PHP      	| SEK    	| SGD      	| THB  	| USD  	| VND    	| ZAR    	|
|---------	|------	|--------	|----------	|--------	|------	|------	|------	|--------	|------	|------	|--------	|------	|----------	|--------	|----------	|------	|------	|--------	|--------	|
| 通貨    	| オーストラリアドル 	| カナダドル 	| スイスフラン 	| 人民元 	| ユーロ 	| 英ポンド 	| 香港ドル 	| インドネシアルピア 	| 日本円 	| 韓国ウォン 	| マレーシアリンギット 	| ニュージーランドドル 	| フィリピンペソ 	| スウェーデンクローナ 	| シンガポールドル 	| タイバーツ 	| 米ドル 	| ベトナムドン 	| 南アフリカランド 	|


#### 外国為替レート（対台湾ドル） TaiwanExchangeRate

- USD を例に説明します
- データメンテナンス記録：[TaiwanExchangeRate の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/TaiwanExchangeRate)

!!! example
     ```python
     import requests
     import pandas as pd
     url = "https://api.finmindtrade.com/api/v4/data"
     token = "" # ログインのページを参照してキーを取得
     headers = {"Authorization": f"Bearer {token}"}
     parameter = {
          "dataset": "TaiwanExchangeRate",
          "data_id": "USD",
          "start_date": "2006-01-01",
     }
     data = requests.get(url, headers=headers, params=parameter)
     data = data.json()
     data = pd.DataFrame(data['data'])
     print(data.head())

          date currency  cash_buy  cash_sell  spot_buy  spot_sell
     0  2006-01-02      USD    32.470     33.005   -99.000    -99.000
     1  2006-01-03      USD    32.295     32.830    32.595     32.695
     2  2006-01-04      USD    31.985     32.520    32.285     32.385
     3  2006-01-05      USD    31.670     32.205    31.970     32.070
     4  2006-01-06      USD    31.830     32.372    32.130     32.230
     ```
!!! output
    === "Schema"
        ```
        {
            date: str, # 日付
            currency: str, # 通貨
            cash_buy: float64, # 現金買相場
            cash_sell: float64, # 現金売相場
            spot_buy: float64, # 直物買相場
            spot_sell: float64 # 直物売相場
        }
        ```