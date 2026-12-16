# TaiwanStockInstitutionalInvestorsBuySellWide 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> |
| 檢測日期 | 2026-12-17 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2005-01-03 ～ 2026-12-16 |
| 本期驗證規模 | 查詢 166 次、檢查 1,079,193 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-16，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 抽樣 74 個交易日，有資料 74（100.0%）；差異日期屬資料特性，見下方說明 |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 期間內 23 個週六補行交易日全數查核，有資料 23（100.0%）；差異日期屬資料特性，見下方說明 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026-11-02、2026-11-30、2021-11-15、2016-11-15，逐筆對照官方公開資料：交叉核對 4733 筆，一致 4733 筆（100.00%）；比對日期 2026-12-03 |
| 跨資料集一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 交叉核對 630,240 筆，一致 630,240 筆（100.00%）：法人長表 × 寬表 630,240/630,240 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 1,079,193 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--in_progress">資料補上中</span> | 少數日期的資料正在依官方公開資料更新，完成後更新本報告。 |

## 資料特性說明

- 少數日期的資料正在依官方公開資料更新，完成後更新本報告。
- 2012-05-02 以前僅有上櫃資料，且只列出當日有法人交易的股票；週六補行交易日交易清淡，筆數較少屬正常。（說明查證日期 2026-11-12）
- 2026-11-24 官方公布的法人買賣明細中，有法人交易的權證檔數明顯少於前後交易日（上市約 6,400 檔，前後交易日約 10,700 檔；上櫃也同樣偏少），因此當日列數較少，與官方公開資料一致。（說明查證日期 2026-12-02）

## 資料維護紀錄

- 2026-09-20：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-20)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockInstitutionalInvestorsBuySellWide&start_date=2026-12-16&end_date=2026-12-16
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
