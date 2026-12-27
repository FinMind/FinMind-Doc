# TaiwanStockBrokerDailyConcentration 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> |
| 檢測日期 | 2026-12-22 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2021-06-28 ～ 2026-12-21 |
| 本期驗證規模 | 查詢 88 次、檢查 111,305 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-21，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 42 個交易日，有資料 42（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026-11-02、2026-11-30、2021-11-15，以官方公開資料重算後逐筆核對：交叉核對 58 筆，一致 58 筆（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> | 部分 ETF、REIT、存託憑證的早期分點資料陸續補上中。 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 111,305 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 部分 ETF、REIT、存託憑證的早期分點資料陸續補上中。

## 資料維護紀錄

- 2026-12-09：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-12-09)）
- 2026-12-07：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-12-07)）
- 2026-10-23：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-10-23)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockBrokerDailyConcentration&start_date=2026-12-21&end_date=2026-12-21
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
