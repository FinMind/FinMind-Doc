# TaiwanStockShareholding 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--under_review">資料確認中</span> |
| 檢測日期 | 2026-12-20 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2004-02-12 ～ 2026-12-18 |
| 本期驗證規模 | 查詢 163 次、檢查 178,854 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-18，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 76 個交易日，有資料 76（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 期間內 23 個週六補行交易日全數查核，有資料 23（100.0%） |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 上個月最後 3 個交易日；5、10 年前同月最後交易日，逐筆對照官方公開資料：交叉核對 6225 筆，一致 6225 筆（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--under_review">資料確認中</span> | 部分之後轉上市或下市的上櫃公司，其歷史外資持股資料正在補齊；少數日期的備註欄位與個別日期的持股資料正在確認，確認後更新本報告。 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 部分之後轉上市或下市的上櫃公司，其歷史外資持股資料正在補齊；少數日期的備註欄位與個別日期的持股資料正在確認，確認後更新本報告。
- 部分上櫃股票於 2004 年及 2005-01-03～2007-04-30 期間，官方公開資料未提供外資持股比率，這段期間的持股比率依外資持股股數與發行股數計算提供。（說明查證日期 2026-12-21）

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockShareholding&start_date=2026-12-18&end_date=2026-12-18
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
