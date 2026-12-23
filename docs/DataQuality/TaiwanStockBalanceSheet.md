# TaiwanStockBalanceSheet 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證</span> |
| 檢測日期 | 2026-12-20 |
| 資料類型 | 週／月／季頻 |
| 資料期間 | 2011-12-31 ～ 2026-09-30 |
| 本期驗證規模 | 查詢 50 次、檢查 3,538,236 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新期別 2026-09-30，依發布週期更新 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 23 期，有資料 23（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026 年第 3 季；2021、2016 年同季，逐筆對照官方公開資料：交叉核對 48513 筆，一致 48513 筆（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 交叉核對 15,349 筆，一致 15,349 筆（100.00%）：資產負債表勾稽 15,349/15,349 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 3,538,236 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 歷史期別以後續報表重編後數字為準：公司於次年財報重編前期數字時，本資料採用重編後的數字，因此可能與當期原始申報的彙總數不同；官方對照以次年同季報表的前期比較欄核對。（說明查證日期 2026-11-12）

## 資料維護紀錄

- 2026-12-22：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-12-22)）
- 2026-09-06：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-06)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockBalanceSheet&start_date=2026-09-30&end_date=2026-09-30
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
