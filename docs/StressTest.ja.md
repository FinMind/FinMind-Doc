
## ApacheBench による負荷テストの結果

### 最もよく使われる ` 台湾株 tick リアルタイムデータ ` の検索

* ### テスト環境 1：colab

    10 ユーザーが 1000 件の request を送信する状況を想定した結果、平均で 1 秒あたり 10 件の request に対応でき、
    1 時間あたり約 36,000 件の request に相当します。
    1 件あたりの平均応答時間は約 72 ms です。

    テストの詳細は次のとおりです

    ```
    Concurrency Level:      10
    Time taken for tests:   72.275 seconds
    Complete requests:      1000
    Failed requests:        0
    Total transferred:      10179000 bytes
    HTML transferred:       10019000 bytes
    Requests per second:    13.84 [#/sec] (mean)
    Time per request:       722.748 [ms] (mean)
    Time per request:       72.275 [ms] (mean, across all concurrent requests)
    Transfer rate:          137.54 [Kbytes/sec] received
    ```


* ### テスト環境 2：linode クラウド（日本）

    10 ユーザーが 1000 件の request を送信する状況を想定した結果、平均で 1 秒あたり 50 件の request に対応でき、
    1 時間あたり約 180,000 件の request に相当します。
    1 件あたりの平均応答時間は約 17 ms です。

    テストの詳細は次のとおりです

    ```
    Concurrency Level:      10
    Time taken for tests:   17.095 seconds
    Complete requests:      1000
    Failed requests:        0
    Total transferred:      10179000 bytes
    HTML transferred:       10019000 bytes
    Requests per second:    58.50 [#/sec] (mean)
    Time per request:       170.947 [ms] (mean)
    Time per request:       17.095 [ms] (mean, across all concurrent requests)
    Transfer rate:          581.49 [Kbytes/sec] received
    ```

