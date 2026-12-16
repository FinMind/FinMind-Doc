# TaiwanStockLoanCollateralBalance 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> |
| 檢測日期 | 2026-12-17 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2006-10-02 ～ 2026-12-16 |
| 本期驗證規模 | 查詢 161 次、檢查 130,034 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-16，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 72 個交易日，有資料 72（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 期間內 23 個週六補行交易日全數查核，有資料 23（100.0%） |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026-11-27、2026-11-30、2021-11-30，逐筆對照官方公開資料：交叉核對 214506 筆，一致 214506 筆（100.00%）；比對日期 2026-12-03 |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 檢查 130,034 列，符合下方資料特性說明 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> | 少數日期的資料正在依官方公開資料更新，完成後更新本報告。 |

## 資料特性說明

- 少數日期的資料正在依官方公開資料更新，完成後更新本報告。
- 官方借貸款項擔保品餘額表未提供證金擔保放款的次一營業日限額（該欄留空，此處以 0 表示）；證金交割融資的賣出、現償、更換欄位，官方原表長期為 0。（說明查證日期 2026-11-12）

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockLoanCollateralBalance&start_date=2026-12-16&end_date=2026-12-16
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
