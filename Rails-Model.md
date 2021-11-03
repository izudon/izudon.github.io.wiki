

* モデルの作成
  ```shell
  $ rails g model something title:string description:text
  ```
* モデルの作成の取消
  ```shell
  $ rails d model something
  ```
* 作成されるもの
  * マイグレーション
    * ``create_table`` を呼び出す ``change`` メソッドが定義されている。
    * ``timestamps``（作成日時と更新日時のカラム）が自動で追加されている。
    * ``id``（主キー）はファイル内に定義されていないがデフォルトで追加される。
  * モデル
  * ```
    invoke  active_record
    create    db/migrate/20211103035716_create_somethings.rb
    create    app/models/something.rb
    invoke    test_unit
    create      test/models/something_test.rb
    create      test/fixtures/somethings.yml
    ```
* カラム追加のマイグレーションの作成
  ```shell
  $ rails g migration AddPriceToSomethings price:integer
  ```
  ``add_column`` を呼び出す ``change`` メソッドが定義されている。
* カラム削除のマイグレーションの作成
  ```shell
  $ rails g migration RemovePriceFromSomethings price:integer
  ```
  ``remove_column`` を呼び出す ``change`` メソッドが定義されている。
* 作成の取消
  ```shell
  $ rails d migration ...（同上）
  ```
