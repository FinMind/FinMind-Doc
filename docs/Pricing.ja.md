---
description: FinMind のプランと料金：Free 無料、Backer 月額 NT$699、Sponsor 月額 NT$999、Sponsor Pro 月額 NT$3,330（台湾ドル建て）。各プランの API 使用上限、データセット、ライセンスの比較。
---

# プランと料金

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "FinMind API",
  "description": "台湾と海外の金融データ API（株価、需給、財務報告、先物・オプション、転換社債、リアルタイムデータ）。RESTful API と Python SDK を提供。",
  "brand": {"@type": "Brand", "name": "FinMind"},
  "url": "https://finmind.github.io/ja/Pricing/",
  "offers": [
    {"@type": "Offer", "name": "Free", "price": "0", "priceCurrency": "TWD", "url": "https://finmindtrade.com/analysis/#/Sponsor/sponsor"},
    {"@type": "Offer", "name": "Backer（月払い）", "price": "699", "priceCurrency": "TWD", "priceSpecification": {"@type": "UnitPriceSpecification", "price": "699", "priceCurrency": "TWD", "referenceQuantity": {"@type": "QuantitativeValue", "value": 1, "unitCode": "MON"}}, "url": "https://finmindtrade.com/analysis/#/Sponsor/sponsor"},
    {"@type": "Offer", "name": "Backer（年払い）", "price": "5499", "priceCurrency": "TWD", "priceSpecification": {"@type": "UnitPriceSpecification", "price": "5499", "priceCurrency": "TWD", "referenceQuantity": {"@type": "QuantitativeValue", "value": 1, "unitCode": "ANN"}}, "url": "https://finmindtrade.com/analysis/#/Sponsor/sponsor"},
    {"@type": "Offer", "name": "Sponsor（月払い）", "price": "999", "priceCurrency": "TWD", "priceSpecification": {"@type": "UnitPriceSpecification", "price": "999", "priceCurrency": "TWD", "referenceQuantity": {"@type": "QuantitativeValue", "value": 1, "unitCode": "MON"}}, "url": "https://finmindtrade.com/analysis/#/Sponsor/sponsor"},
    {"@type": "Offer", "name": "Sponsor（年払い）", "price": "8888", "priceCurrency": "TWD", "priceSpecification": {"@type": "UnitPriceSpecification", "price": "8888", "priceCurrency": "TWD", "referenceQuantity": {"@type": "QuantitativeValue", "value": 1, "unitCode": "ANN"}}, "url": "https://finmindtrade.com/analysis/#/Sponsor/sponsor"},
    {"@type": "Offer", "name": "Sponsor Pro（月払い）", "price": "3330", "priceCurrency": "TWD", "priceSpecification": {"@type": "UnitPriceSpecification", "price": "3330", "priceCurrency": "TWD", "referenceQuantity": {"@type": "QuantitativeValue", "value": 1, "unitCode": "MON"}}, "url": "https://finmindtrade.com/analysis/#/Sponsor/sponsor"},
    {"@type": "Offer", "name": "Sponsor Pro（年払い）", "price": "29620", "priceCurrency": "TWD", "priceSpecification": {"@type": "UnitPriceSpecification", "price": "29620", "priceCurrency": "TWD", "referenceQuantity": {"@type": "QuantitativeValue", "value": 1, "unitCode": "ANN"}}, "url": "https://finmindtrade.com/analysis/#/Sponsor/sponsor"}
  ]
}
</script>

価格はすべて**台湾ドル（TWD、表記は NT$）**です。日本円や米ドルではありません。[FinMind 公式サイトの支援ページ](https://finmindtrade.com/analysis/#/Sponsor/sponsor)でご購入いただけます。

## プラン一覧

| プラン | 月払い | 年払い | API／ダウンロード上限 | データセット数 | ライセンス |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Free | 無料 | 無料 | 300 回／時間（登録会員は 600 回／時間） | 49 種類 | 非商用利用 |
| Backer | NT$699 | NT$5,499 | 1,600 回／時間 | 87 種類 | 非商用利用 |
| **Sponsor**（おすすめ） | NT$999 | NT$8,888 | 6,000 回／時間 | 106 種類 | 非商用利用 |
| Sponsor Pro | NT$3,330 | NT$29,620 | 20,000 回／時間 | 106 種類＋1 日分の全商品ダウンロード | **商用利用** |

- 上位プランには下位プランのすべての権限が含まれます（Backer ⊃ Free、Sponsor ⊃ Backer、Sponsor Pro ⊃ Sponsor）。
- 現在の使用量と上限は [API 使用回数](api_usage_count.md)で確認できます。
- 各データセットに必要なランクは、[データセットのドキュメント](tutor/TaiwanMarket/DataList.md)に記載しています。

## お支払いとアップグレード

- **都度払い、自動引き落としなし**：期限が切れると権限は自動的に Free に戻ります。解約手続きは一切不要です。継続する場合は、もう一度手動でお支払いください。
- **いつでもアップグレード可能**：Backer または Sponsor をご購入済みの場合、残り日数に応じた差額のお支払いでアップグレードできます（最低 NT$100）。お支払い済みの料金は無駄になりません。
- **統一編號入りの発票**：統一編號（台湾の法人番号）入りの発票（インボイス）が必要な場合は、注文確認ページで統一編號を入力してください。
- **学校向けプログラム**：学校関係の方は、[支援ページ](https://finmindtrade.com/analysis/#/Sponsor/sponsor)から学校向けプログラムの説明資料をダウンロードできます。

## 各プランで追加されるデータセット

### Free

- **テクニカル**：台湾株一覧、業種分類の変遷、台湾株一覧（ワラントを含む）、アクティブETF一覧、台湾株の株価、時間外固定価格取引、台湾株の取引日、台湾の業種別株価指数、個別銘柄の PER/PBR、5秒ごとの注文・約定統計、台湾加権指数、デイトレード対象銘柄と売買高・売買代金、加権/TPEx 配当込み指数
- **需給（投資主体別）**：個別銘柄の信用取引残高、市場全体の信用取引残高（上場・店頭）、個別銘柄の三大機関投資家売買、市場全体の三大機関投資家売買、外国人投資家の持株状況、株券貸借取引の約定明細、信用売り停止一覧（融券の買い戻し期限日）、信用枠総量規制の残高、証券会社情報
- **ファンダメンタル**：キャッシュフロー計算書、包括利益計算書、貸借対照表、配当方針、権利落ち・配当落ちの結果、月次売上高、減資後の売買再開基準価格、台湾株の上場廃止一覧、台湾株の株式分割後の基準価格、額面変更後の売買再開基準価格
- **デリバティブ**：先物/オプションの日次取引情報の対象一覧、先物/オプションのリアルタイム気配の対象一覧、先物の日次取引情報、オプションの日次取引情報、先物の三大機関投資家売買、オプションの三大機関投資家売買、先物の業者別日次取引、オプションの業者別日次取引
- **その他**：関連ニュース、金価格、台湾の金現物の日次取引情報、原油価格（Brent、WTI）、米国株の株価、外国為替レート（対台湾ドル、19 通貨）、政策金利（12 か国）、台湾金利（銀行定期預金・短期金融市場）、米国債利回り（1 か月~30 年、12 種類）

### Backer（Free のすべての権限を含む）

- **特定日の全銘柄**の株価、三大機関投資家、信用取引などのデータを 1 回でダウンロードできます（`data_id` の指定なし）
- **テクニカル**：台湾株の調整後株価、台湾株のヒストリカルティック、台湾株の週足、台湾株の月足、個別銘柄の10年移動平均線、5秒ごとの指数統計、台湾株の売買停止のお知らせ、売り先行デイトレード停止の予告、日次の値幅制限価格
- **需給（投資主体別）**：市場全体の信用買い維持率、保有株数別の株主分布、処置銘柄（売買規制措置）の公表一覧、現物デイトレードにおける不足株の借株料率
- **ファンダメンタル**：台湾株の時価総額、台湾株の時価総額構成比、台湾の月次景気対策信号、個別企業の所属産業チェーン
- **デリバティブ**：先物ティック、オプションティック、先物/オプションの大口投資家の建玉、先物/オプションの夜間取引の三大機関投資家売買、先物/オプションの最終決済価格、先物スプレッドの相場表、先物の原資産価格とベーシス、先物/オプションの大口取引（ブロックトレード）売買日報、台湾加権指数オプションのボラティリティ指数、アセットスワップ（固定利付/オプション）の日次取引情報
- **転換社債**：転換社債一覧、転換社債の日次取引情報、転換社債の三大機関投資家の日次売買、転換社債の日次概要、転換社債の月次分析、転換社債のプットオプション行使日程
- **その他**：恐怖と欲望指数（Fear & Greed Index）、米国株の分足

### Sponsor（Backer のすべての権限を含む）

- **テクニカル**：台湾株の分足、台湾ワラントの対象銘柄対照表
- **需給（投資主体別）**：台湾株の証券会社支店別（分点）売買データ、台湾ワラントの証券会社支店別（分点）売買データ、台湾株の政府系8銀行（八大行庫）の売買、証券会社支店別（分点）の当日統計、大口取引（ブロックトレード）売買日報、大口取引の日次約定情報、貸付担保残高、個別銘柄の信用買い維持率、アクティブETFの日次保有銘柄明細、アクティブETFの日次保有銘柄の増減、台湾株の産業チェーン別の資金フロー
- **リアルタイム情報**：台湾株のリアルタイム情報、先物のリアルタイム情報、オプションのリアルタイム情報
- **デリバティブ**：先物スプレッドのティック（約定明細）、先物の分足

### Sponsor Pro（Sponsor のすべての権限を含む）

- **特定日の全商品データをダウンロード**できます：台湾株のティック、台湾株の分点データ、台湾ワラントの分点データ、台湾株の分足、先物ティック、オプションティック

## ライセンス

| | Free／Backer／Sponsor | Sponsor Pro |
|:---|:---:|:---:|
| 個人、学術、web／app 開発などの非商用利用 | ✅ | ✅ |
| ユーザーから料金を受け取る SaaS、AI、web／app、または会社での利用（社内システムを含む）などの商用利用 | ❌ | ✅ |
| 製品に組み込んで商用利用（リアルタイムデータ、証券会社支店別（分点）データを除く） | ❌ | ✅ |
| 元データの再配布、ミラー API の構築 | ❌ | ❌ |
| リアルタイムデータを web、App などの外部公開の画面に直接表示 | ❌ | ❌ |
| 出典「FinMind」の表示 | 必要 | 必要 |

YouTube、Facebook、Instagram などのチャンネルを運営して広告収益を得ているだけで、ユーザーから直接料金を受け取っていない場合は、Sponsor だけで十分です。Sponsor Pro が必要になるのは、実際にユーザーから料金を受け取る場合（有料サブスクリプション、月額料金、戦略やシグナルの販売、有料講座や有料サービスなど）、または会社として利用する場合のみです。

商用利用に関するよくある質問は[商用利用 Q&A](CommercialUse.md)をご覧ください。ライセンスの範囲を超えた利用について、FinMind は一切の責任を負いません。詳しくは[免責事項・データライセンス](Disclaimer.md)と[利用規約・プライバシーポリシー](PrivacyPolicy.md)をご覧ください。

## よくある質問

??? note "自動更新で引き落とされますか？"
    いいえ。すべてのプランは都度払いで、期限が切れると自動的に Free に戻ります。解約は不要です。

??? note "どのプランを選べばよいかわからない場合は？"
    まず Backer から始めて、後から残り日数に応じた差額のお支払いで Sponsor または Sponsor Pro にアップグレードできます。

その他のご質問は finmind.tw@gmail.com までお寄せください。
