#### [kbar_plotting.ipynb](https://colab.research.google.com/drive/1u1cJGFNCLOeBIR0PdeKlsqgKBJSvJg_y?usp=sharing)

![gif](https://finmind.github.io/images/kbar_plotting.gif)

!!! info "ローソク足の描画"
     ```python
     # 株価を取得
     from FinMind.data import DataLoader

     dl = DataLoader()
     # 台湾株の株価データをダウンロード
     stock_data = dl.taiwan_stock_daily(
     stock_id='2609', start_date='2018-01-01', end_date='2021-06-26'
     )
     # 三大機関投資家のデータをダウンロード
     stock_data = dl.feature.add_kline_institutional_investors(
     stock_data
     ) 
     # 信用取引のデータをダウンロード
     stock_data = dl.feature.add_kline_margin_purchase_short_sale(
     stock_data
     )

     # ローソク足チャートを描画
     from FinMind import plotting

     plotting.kline(stock_data)
     ```
