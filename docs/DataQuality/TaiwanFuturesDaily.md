# TaiwanFuturesDaily 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--under_review">資料確認中</span> |
| 檢測日期 | 2026-12-20 |
| 資料類型 | 日頻（交易日） |
| 資料期間 | 1999-01-05 ～ 2026-12-18 |
| 本期驗證規模 | 查詢 324 次、檢查 139,883 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-12-18，與最近交易日同步 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 86 個交易日，有資料 86（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--pass">通過</span> | 期間內 74 個週六補行交易日全數查核，有資料 74（100.0%） |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 抽樣 2026-11，逐筆對照官方公開資料：交叉核對 36 筆，一致 36 筆（100.00%） |
| 跨資料集一致性 | <span class="dq-pill dq-pill--under_review">資料確認中</span> | TX 202612 於 2026-11-30 的成交量對照正在確認，確認後更新本報告。 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--note">資料特性說明</span> | 檢查 139,883 列，符合下方資料特性說明 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--pass">通過</span> | 各日內容皆獨立 |

## 資料特性說明

- TX 202612 於 2026-11-30 的成交量對照正在確認，確認後更新本報告。
- 契約當天只有鉅額交易成交、沒有一般交易成交時，開盤價與收盤價為鉅額交易成交價，最高價與最低價為 0；成交量包含鉅額交易。官方每日行情對這類契約日有時開盤、收盤價也顯示為「-」。（說明查證日期 2026-12-20）
- 各契約的報價單位不同：匯率期貨／選擇權報價到小數 4 位，指數與股票契約多為整數或 1～2 位小數；各年度掛牌的契約組合不同，因此整體價格欄的小數位數分布逐年不同。（說明查證日期 2026-11-13）

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanFuturesDaily&start_date=2026-12-18&end_date=2026-12-18
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
