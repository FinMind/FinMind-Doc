# TaiwanStockInstitutionalInvestorsBuySell 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證・附資料特性說明</span> |
| 檢測日期 | 2026-12-21 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2005-01-03 ～ 2026-12-18 |
| 本期驗證規模 | 查詢 164 次、檢查 4,957,777 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-18，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 72 個交易日，有資料 72（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 期間內 23 個週六補行交易日全數查核，有資料 23（100.0%）；差異日期屬資料特性，見下方說明 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026-11-02、2026-11-30、2021-11-15、2016-11-15，逐筆對照官方公開資料：交叉核對 4733 筆，一致 4733 筆（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 交叉核對 735,316 筆，一致 735,316 筆（100.00%）：個股法人 × 市場合計 36/36；法人長表 × 寬表 630,240/630,240；法人買賣 × 成交量 105,040/105,040 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 4,957,777 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- 法人買賣只列出當日有法人交易的股票，週六補行交易日交易清淡，有法人交易的股票明顯少於前一交易日（例如 2017-06-03 官方公布的上市股票 439 檔，前一交易日 802 檔），筆數較少屬正常；2012-05-02 以前僅有上櫃資料。（說明查證日期 2026-12-21）

## 資料維護紀錄

- 2026-12-22：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-12-22)）
- 2026-09-20：依官方來源更新（詳見[更新公告](https://finmind.github.io/WhatIsNew/#2026-09-20)）

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockInstitutionalInvestorsBuySell&start_date=2026-12-18&end_date=2026-12-18
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
