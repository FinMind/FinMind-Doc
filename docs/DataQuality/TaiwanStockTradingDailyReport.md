# TaiwanStockTradingDailyReport 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> |
| 檢測日期 | 2026-12-22 |
| 資料類型 | 逐筆／分鐘 |
| 資料期間 | 2021-06-28 ～ 2026-12-21 |
| 本期驗證規模 | 查詢 220 次、檢查 343,913 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-21，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> | 部分 ETF、REIT、存託憑證的早期分點資料陸續補上中。 |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> | 部分 ETF、REIT、存託憑證的早期分點資料陸續補上中。 |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 343,913 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 部分 ETF、REIT、存託憑證的早期分點資料陸續補上中。
- 成交價的小數位數依股價所在的升降單位而定（例如 10 元以上未滿 50 元為 0.05 元、50 元以上未滿 100 元為 0.1 元），各年度抽樣到的股票不同，因此看到的最大小數位數會不同。（說明查證日期 2026-12-17）

## 資料維護紀錄

- 2026-12-09：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-12-09)）
- 2026-12-07：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-12-07)）
- 2026-10-23：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-10-23)）
- 2026-10-19：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-10-19)）
- 2026-10-10：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-10-10)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockTradingDailyReport&start_date=2026-12-21&end_date=2026-12-21
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
