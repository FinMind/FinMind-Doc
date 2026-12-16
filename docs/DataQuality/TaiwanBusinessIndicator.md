# TaiwanBusinessIndicator 資料品質報告（2026-12）

[← 回資料品質總覽](index.md)　｜　[檢測方法](Methodology.md)

| 項目 | 內容 |
|---|---|
| 驗證結果 | <span class="dq-pill dq-pill--ok">已驗證</span> |
| 檢測日期 | 2026-12-16 |
| 資料類型 | 時間序列 |
| 資料期間 | 1990-01-01 ～ 2026-10-01 |
| 本期驗證規模 | 查詢 9 次、檢查 442 列 |

## 主要指標

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 資料更新時效 | <span class="dq-pill dq-pill--pass">通過</span> | 最新資料日 2026-10-01 |
| 交易日涵蓋率 | <span class="dq-pill dq-pill--pass">通過</span> | 對照來源公布日期逐日查核 4,304 個代號-日期，有資料 4,304（100.0%） |
| 補行交易日涵蓋 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |
| 與官方來源一致率 | <span class="dq-pill dq-pill--pass">通過</span> | 全歷史（1982-01-01～2026-10-01）逐筆對照官方公開資料：交叉核對 4,304 筆，一致 4,304 筆（100.00%）；比對日期 2026-12-03 |
| 跨資料集一致性 | <span class="dq-pill dq-pill--planned">規劃中</span> | 規劃於後續納入跨資料集交叉核對 |

## 其他檢查

| 檢測項目 | 結果 | 說明 |
|---|---|---|
| 查詢方式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 單日、區間、指定代號查詢結果一致 |
| 欄位格式一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 各年度欄位格式一致 |
| 數值與主鍵一致性 | <span class="dq-pill dq-pill--pass">通過</span> | 檢查 442 列，全部規則通過 |
| 每日內容獨立性 | <span class="dq-pill dq-pill--na">不適用</span> | 此類資料不適用 |

## 資料特性說明

- 1982-01～1983-12 資料來源未提供景氣對策信號綜合分數與燈號，這段期間 monitoring 為 0、monitoring_color 為「-」。（說明查證日期 2026-12-01）

## 資料維護紀錄

本資料集近期沒有資料維護公告；所有公告見[更新公告](https://finmind.github.io/WhatIsNew/)。

## 可重現查詢

以下參數可直接帶入 `https://api.finmindtrade.com/api/v4/data` 自行驗證（需自備 token）：

```text
dataset=TaiwanBusinessIndicator&start_date=2026-10-01&end_date=2026-10-01
```

---

本報告所有數據皆透過 FinMind 公開 API 與官方公開資料取得，採抽樣方式驗證，結論適用於本期抽樣範圍。各項目的檢測方式見[檢測方法](Methodology.md)。
