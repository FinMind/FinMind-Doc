# TaiwanStockTotalMarginPurchaseShortSaleTPEx 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證</span> |
| 檢測日期 | 2026-12-17 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2003-08-01 ～ 2026-12-16 |
| 本期驗證規模 | 查詢 163 次、檢查 303 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-16，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 78 個交易日，有資料 78（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 期間內 23 個週六補行交易日全數查核，有資料 23（100.0%） |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2003-08-01、2004-10-27、2007-01-02、2013-07-03、2018-01-12、2023-12-19、2026-12-11，逐筆對照官方公開資料：交叉核對 285 筆，一致 285 筆（100.00%）；比對日期 2026-12-12 |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 303 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 融資金額官方以仟元為單位發布，以「前日餘額＋買進－賣出－現金償還＝今日餘額」勾稽時，少數日期會有 ±1 仟元的進位差，數值與官方公開資料一致。官方報表的「前日餘額」為官方調整後的數值，可能與前一交易日的「今日餘額」略有不同，FinMind 依官方發布數值收錄。（說明查證日期 2026-12-12）

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockTotalMarginPurchaseShortSaleTPEx&start_date=2026-12-16&end_date=2026-12-16
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
