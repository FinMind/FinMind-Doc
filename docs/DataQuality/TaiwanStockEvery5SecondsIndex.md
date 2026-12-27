# TaiwanStockEvery5SecondsIndex 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證</span> |
| 檢測日期 | 2026-12-20 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2005-01-03 ～ 2026-12-18 |
| 本期驗證規模 | 查詢 117 次、檢查 5,986,538 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-18，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 30 個交易日，有資料 30（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 期間內 23 個週六補行交易日全數查核，有資料 23（100.0%） |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026-11-02、2026-11-30、2021-11-15、2016-11-15，逐筆對照官方公開資料：交叉核對 38892 筆，一致 38892 筆（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 5,986,538 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

本資料集本期沒有需要特別說明的資料特性。

## 資料維護紀錄

- 2026-10-04：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-10-04)）
- 2026-09-28：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-28)）
- 2026-09-25：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-25)）
- 2026-09-01：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-01)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockEvery5SecondsIndex&start_date=2026-12-18&end_date=2026-12-18
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
