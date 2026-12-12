# TaiwanStockTotalInstitutionalInvestorsTPEx 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證</span> |
| 檢測日期 | 2026-12-12 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 2007-01-02 ～ 2026-12-11 |
| 本期驗證規模 | 查詢 36 次、檢查 24,697 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-11，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 全期 4,899 個交易日逐日查核，有資料 4,899（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 期間內 22 個週六補行交易日全數查核，有資料 22（100.0%） |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 21 個交易日（含 2007-01-02、2014-12-01、2017-01-03、2018-01-12、2026-12-11 等各時期代表日），逐欄對照官方公開資料：交叉核對 200 欄，一致 200 欄（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間查詢結果一致：抽樣 10 個單日、4 個年度區間，與全期查詢同日資料逐列相同 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致；各時期的法人類別依官方報表分類 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 24,697 列，全部規則通過：數值非負，合計（total）等於外資及陸資（不含外資自營商）、投信、自營商各項加總，買進與賣出各 9,798 筆全數相符 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

本資料集本期沒有需要特別說明的資料特性。

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanStockTotalInstitutionalInvestorsTPEx&start_date=2026-12-11&end_date=2026-12-11
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
