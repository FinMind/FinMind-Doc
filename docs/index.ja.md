## LLM / AI との連携

ChatGPT、Claude、Cursor、Claude Code などの AI ツールで FinMind のデータセットや API を検索したい方へ。**llms.txt、Agent Skill、MCP** の 3 つの連携方法を用意しており、AI が自然言語で 75 種類以上のデータセットを検索できます。詳しくは [AI Agent / MCP / llms.txt](tutor/ai/Llms.md) をご覧ください。

## FinMind とは？ 
**FinMind** は、台湾株を中心に 50 種類以上の金融オープンデータ（open data）を提供しています。ビッグデータやデータ分析におけるデータ収集のハードルを下げることを目指しています。

* テクニカル：
    * 台湾株一覧、台湾株一覧（ワラントを含む）、台湾株の株価、台湾株の調整後株価、台湾株のヒストリカルティック、個別銘柄の PER・PBR、5秒ごとの注文・約定統計、台湾加権指数、デイトレード対象銘柄と売買高・売買代金、加権・TPEx 配当込み指数、個別銘柄の10年移動平均線、台湾株の分足。
* ファンダメンタル：
    * キャッシュフロー計算書、包括利益計算書、貸借対照表、配当方針、権利落ち・配当落ちの結果、月次売上高、減資後の売買再開基準価格、台湾株の時価総額、台湾株の上場廃止一覧。
* 需給（投資主体別）：
    * 個別銘柄の信用取引残高、市場全体の信用取引残高、個別銘柄の三大機関投資家売買、市場全体の三大機関投資家売買、外国人投資家の持株状況、保有株数別の株主分布、株券貸借取引の約定明細、信用枠総量規制の残高、証券会社情報、台湾株の証券会社支店別（分点）売買データ、台湾ワラントの証券会社支店別（分点）売買データ、台湾株の政府系8銀行（八大行庫）の売買。
* デリバティブ：
    * 先物・オプションの日次取引情報の対象一覧、先物の日次取引情報、オプションの日次取引情報、先物ティック、オプションティック、先物の三大機関投資家売買、オプションの三大機関投資家売買、先物の業者別日次取引、オプションの業者別日次取引、台湾先物のリアルタイム情報、台湾オプションのリアルタイム情報。
* 転換社債： 
    * 転換社債一覧、転換社債の日次取引情報、転換社債の三大機関投資家の日次売買、転換社債の日次概要。
* リアルタイムデータ：
    * 台湾株のリアルタイム情報、台湾先物のリアルタイム情報、台湾オプションのリアルタイム情報。
* ニュース：台湾株の関連ニュース。
* 海外市場： 
    * 米国株の株価 daily・minute、米国債利回り、通貨供給量（米国）、金価格、原油価格、G8 の政策金利、G8 の為替レート。

データは毎日更新されます。ご自身でデータを収集しなくても、すぐに分析を始められます。今後も新しいデータを追加していきます。

## What is it?
**FinMind** is open source of more than [50 datasets](https://finmind.github.io/)  , contain

Taiwan stock trade data daily、tick, Financial Statements, Balance Sheet, Cash Flows Statement, Month Revenue, Holding Shares Per, Institutional Investors Buy Sell. Taiwan Futures Trade Detail, Taiwan Option Trade Detail.

US stock price daily, minute ( 2021-04-28 ~ now, total more than 80 million data ), oil price, gold price, [G7](https://zh.wikipedia.org/zh-tw/%E5%85%AB%E5%A4%A7%E5%B7%A5%E6%A5%AD%E5%9C%8B%E7%B5%84%E7%B9%94) exchange rate, interest rate. <br>
US Government Bonds Yield.

The datasets are automatically updated daily.
You can analyze financial data without having to collect the data by yourself.<br>
