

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
  * モデル
    ```
    invoke  active_record
    create    db/migrate/20211103035716_create_somethings.rb
    create    app/models/something.rb
    invoke    test_unit
    create      test/models/something_test.rb
    create      test/fixtures/somethings.yml
    ```
