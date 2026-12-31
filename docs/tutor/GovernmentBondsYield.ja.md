米国債のデータとして、次の 12 種類のデータセットを提供しています。




| data_id|	United States 1-Month|	United States 2-Month|	United States 3-Month|	United States 6-Month|	United States 1-Year|	United States 2-Year|	United States 3-Year|	United States 5-Year|	United States 7-Year|	United States 10-Year|	United States 20-Year|	United States 30-Year    	|
|---------	|--------	|--------	|--------	|--------	|--------	|--------	|--------	|--------	|--------	|--------	|--------	|--------	|
| 債券|	1か月|	2か月|	3か月|	6か月|	1年|	2年|	3年|	5年|	7年|	10年|	20年|	30年| 	|


#### 米国債利回り GovernmentBondsYield

- データメンテナンス記録：[GovernmentBondsYield の校正・補完履歴を見る](https://finmindtrade.com/analysis/#/data/data_quality/corrections/GovernmentBondsYield)

!!! example
    ```python
    import requests
    import pandas as pd

    url = "https://api.finmindtrade.com/api/v4/data"
    token = "" # ログインのページを参照してキーを取得
    headers = {"Authorization": f"Bearer {token}"}
    parameter = {
        "dataset": "GovernmentBondsYield",
        "data_id": "United States 1-Month",
        "start_date": "2020-01-01",
    }
    data = requests.get(url, headers=headers, params=parameter)
    data = data.json()
    data = pd.DataFrame(data['data'])
    print(data.head())
              date                   name  value
    0  2020-01-02  United States 1-Month   1.53
    1  2020-01-03  United States 1-Month   1.52
    2  2020-01-06  United States 1-Month   1.54
    3  2020-01-07  United States 1-Month   1.52
    4  2020-01-08  United States 1-Month   1.50
    ```
!!! output
    === "Schema"
        ```
        {
            date: str, # 日付
            name: str, # 種類
            value: float32 # 価格
        }
        ```