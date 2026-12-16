# TaiwanStockHoldingSharesPer 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> |
| 檢測日期 | 2026-12-17 |
| 資料類型 | 週／月／季頻 |
| 資料期間 | 2010-01-29 ～ 2026-12-11 |
| 本期驗證規模 | 查詢 46 次、檢查 1,343,212 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新期別 2026-12-11，依發布週期更新 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 28 期，有資料 28（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 開放資料最新一週、2026-12-11、上個月最後一週，逐筆對照官方公開資料：交叉核對 71248 筆，一致 71248 筆（100.00%）；比對日期 2026-12-16 |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 1,343,212 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> | 少數日期的資料正在依官方公開資料更新，完成後更新本報告。 |

## 資料特性說明

- 少數日期的資料正在依官方公開資料更新，完成後更新本報告。

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockHoldingSharesPer&start_date=2026-12-11&end_date=2026-12-11
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
