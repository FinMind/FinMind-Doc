金利のデータとして、次の 12 か国の中央銀行のデータセットを提供しています。

- [政策金利 InterestRate](https://finmind.github.io/ja/tutor/InterestRate/#interestrate)

| data_id 	| BOE        	| RBA          	| FED          	| PBOC         	| BOC      	| ECB          	| RBNZ           	| RBI          	| CBR            	| BCB              	| BOJ      	| SNB          	|
|---------	|------------	|--------------	|--------------	|--------------	|----------	|--------------	|----------------	|--------------	|----------------	|------------------	|----------	|--------------	|
| 国    	| イングランド銀行 	| オーストラリア準備銀行 	| 連邦準備銀行 	| 中国人民銀行 	| カナダ銀行 	| 欧州中央銀行 	| ニュージーランド準備銀行 	| インド準備銀行 	| ロシア中央銀行 	| ブラジル中央銀行 	| 日本銀行 	| スイス国立銀行 	|

#### 政策金利 InterestRate

- FED を例に説明します
- データメンテナンス記録：[InterestRate の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/InterestRate)

!!! example
  ```python
  import requests
  import pandas as pd
  url = "https://api.finmindtrade.com/api/v4/data"
  token = "" # ログインのページを参照してキーを取得
  headers = {"Authorization": f"Bearer {token}"}
  parameter = {
      "dataset": "InterestRate",
      "data_id": "FED",
      "start_date": "1982-01-01",
  }
  data = requests.get(url, headers=headers, params=parameter)
  data = data.json()
  data = pd.DataFrame(data['data'])
  print(data.head())

    country        date full_country_name  interest_rate
  0     FED  1982-09-27   Federal Reserve          10.25
  1     FED  1982-10-01   Federal Reserve          10.00
  2     FED  1982-10-07   Federal Reserve           9.50
  3     FED  1982-11-19   Federal Reserve           9.00
  4     FED  1982-12-14   Federal Reserve           8.50
  ```
!!! output
    === "Schema"
        ```
        {
            country: str, # 国
            date: str, # 日付
            full_country_name: str, # 正式名称
            interest_rate: float32 # 金利
        }
        ```