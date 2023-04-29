1. 設定など
1. [[マイグレ（マイグレーション）|Rails Model migration]]
1. [[Ｒ（ＤＢからの読み取り）|Rails Model R]]
1. ＣＵＤ（ＤＢへの書き込み）
1. アソシエ（アソシエーション）
1. [[ヴァリデ（バリデーション）|Rails Model Validation]]
1. コールバ（コールバック）

# 作成

* モデルの作成
  ```shell
  $ rails g model something title:string description:text
  ```
* モデルの作成の取消
  ```shell
  $ rails d model something
  ```
* 作成されるもの
  * モデル（中身は空）
  * マイグレーション
    * ``create_table`` を呼び出す ``change`` メソッドが定義されている。
    * ``timestamps``（作成日時と更新日時のカラム）が自動で追加されている。
    * ``id``（主キー）はファイル内に定義されていないが暗黙に追加される。
      （下記「主キー」の項も参照）
  * ```
    invoke  active_record
    create    db/migrate/20211103035716_create_somethings.rb
    create    app/models/something.rb
    invoke    test_unit
    create      test/models/something_test.rb
    create      test/fixtures/somethings.yml
    ```

