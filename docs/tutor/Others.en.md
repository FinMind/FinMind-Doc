

#### CnnFearGreedIndex (available only to [backer, sponsor](https://finmindtrade.com/analysis/#/Sponsor/sponsor) members)

- Data range: 2011-01-03 ~ now
- Data maintenance log: [View past CnnFearGreedIndex corrections and backfills](https://finmindtrade.com/analysis/#/data/data_quality/corrections/CnnFearGreedIndex)

!!! example
    === "Package"
        ```python
        from FinMind.data import DataLoader

        api = DataLoader()
        api.login_by_token(api_token='token')
        df = api.cnn_fear_greed_index(
            start_date='2021-01-01',
            end_date='2021-01-10',
        )
        ```
    === "Python-request"
        ```python
        import requests
        import pandas as pd

        url = "https://api.finmindtrade.com/api/v4/data"
        token = "" # Refer to the login page to obtain your API key
        headers = {"Authorization": f"Bearer {token}"}
        form_data = {
            "dataset": "CnnFearGreedIndex",
            "start_date": "2021-01-01",
            "end_date": "2021-01-10",
        }
        res = requests.get(url, headers=headers, params=form_data)
        temp = res.json()
        data = pd.DataFrame(temp["data"])
        print(data)
        ```
!!! output
    === "DataFrame"
        |    | date       |   fear_greed |   fear_greed_emotion |
        |---:|:-----------|-------------:|---------------------:|
        |  0 | 2021-01-04 |           53 |              neutral |
        |  1 | 2021-01-05 |           52 |              neutral |
        |  2 | 2021-01-06 |           59 |                greed |
        |  3 | 2021-01-07 |           66 |                greed |
    === "Schema"
        ```
        {
            date: str, # date
            fear_greed: int32, # fear and greed index
            fear_greed_emotion: str # fear and greed emotion
        }
        ```
