# マイグレーションの実行

* マイグレーションの実行（最後まで実行）
  ```shell
  $ rails db:migrate
  ```
* マイグレーションを１つ戻す
  ```shell
  $ rails db:rollback
  ```
* マイグレーションをいくつか戻す
  ```shell
  $ rails db:rollback STEP=<N>
  ```
* マイグレーションがどこまで実行されたかを確認
  ```shell
  $ rails db:version
  ```
* マイグレーションをあるバージョンまで進ませる。
  ```shell
  $ rails db:migrate VERSION=<version>
  ```
* マイグレーションを３つ戻し再度３つ実行する
  ```shell
  $ rails db:migrate:redo STEP=3
  ```
* あ
  ```shell
  $ rails db:migrate:status
  ```


# マイグレーションファイルの生成

* マイグレーションファイルは ``rails g migration`` コマンドで生成できるが、
  最終的には手作業目視確認にて完成させなければならない。
* マイグレーションファイル名、クラス名、マイグレーションの内容には、
  関連性があり、  
  ある種の規則を逸脱した場合にはエラーとなってマイグレーションできない。  
  （このため以下にその命名規則について述べる）。
* 参考資料：  
    [Active Record マイグレーション - Railsガイド](https://railsguides.jp/active_record_migrations.html?utm_source=pocket_saves#%E3%83%9E%E3%82%A4%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)

## コマンドライン

* マイグレーションファイルの作成。
  ```shell
  $ rails g migration <マイグレーションクラス名> [[カラム１] [カラム２]...]
  ```
* マイグレーションファイルの作成取消。
  ```shell
  $ rails d migration <マイグレーションクラス名>
  ```
* カラム追加のマイグレーションファイル作成
  ```shell
  $ rails g migration AddPriceToSomethings price:integer
  ```
  * ``add_column`` を呼び出す ``change`` メソッドが定義されている。
* カラム削除のマイグレーションファイル作成
  ```shell
  $ rails g migration RemovePriceFromSomethings price:integer
  ```
  * ``remove_column`` を呼び出す ``change`` メソッドが定義されている。

### ケース（大文字小文字）

* マイグレーション **クラス名** は **パスカルケース**（PascalCase） 。
* マイグレーション **ファイル名** は **スネークケース**（snake_case） 。
* **テーブル名** や **カラム名** は **スネークケース**（snake_case） 。
  * キャメルケース（camelCase）
  * パスカルケース（PascalCase）
  * スネークケース（snake_case）
  * ケバブケース（kebab-case）

### マイグレーションクラス名

* テーブルの作成 ``CreateTttt`` 削除 ``DropTttt``
* カラムの追加 ``AddCcccToTttt`` 削除 ``RemoveCcccFromTttt``

### カラムの列挙

* ``title:string``
* ``content:text``
* ``user:reference``


# マイグレーションファイルの編集

## マイグレーションオブジェクト

* Rails の認識ではＤＢは以下のようなオブジェクトからなり、  
  それぞれ ``add`` したり ``remove`` したり、``change`` したりするものである。

1. テーブル系
   1. ``create_`` ``drop_`` ``rename_`` ``change_`` **``table``**
   1. ``create_`` ``drop_`` ``       `` ``       `` **``join_table``**
1. 列系
   1. ``add_`` ``remove_`` ``rename_`` ``change_`` **``column``**
   1. ``add_`` ``remove_`` ``       `` ``       `` **``reference``** （他テーブルへの参照（≒外部キー列））
   1. ``add_`` ``remove_`` ``       `` ``       `` **``timestamps``** （作成日時と更新日時）
1. 制約系
   1. ``add_`` ``remove_`` ``rename_`` ``       `` **``index``** （インデックス（一意性制約も含む））
   1. ``add_`` ``remove_`` ``       `` ``       `` **``foreign_key``** （外部キー制約）
   1. ``add_`` ``remove_`` ``       `` ``       `` **``check_constraint``** （バリデーション）
1. 属性系
   1. ``change_`` **``column_comment``** （カラムへのコメント）
   1. ``change_`` **``column_default``** （カラムのデフォルト値）
   1. ``change_`` **``column_null``** （カラムの非ヌル制約）
   1. ``change_`` **``table_comment``** （レーブルへのコメント）


* [ActiveRecord::ConnectionAdapters::SchemaStatements](https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/SchemaStatements.html)
* [ActiveRecord::ConnectionAdapters::TableDefinition](https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/TableDefinition.html)
* [ActiveRecord::ConnectionAdapters::Table](https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/Table.html)

## 主キー

### 主キーのないテーブルにする

* ``id: false`` を ``create_table`` の引数に指定する。  
  * 主キーのないテーブルになる。
    * ``id`` 列は生成されない。
    * 後述の ``primary_key: xxx`` の指定も無視される。
  * ```ruby
    create_table id: false do |t|
          :
    end
    ```

### 主キーをもう少し柔軟に指定する

* デフォルトでは：  
  　＊　整数型で  
  　＊　自動カウントアップ（オートインクリメント）される  
  　＊　``id`` という名前の  
  列が、自動で生成され、主キーとなるが、そうではなく、  
  　＊　別の型だったり  
  　＊　自動カウントアップ（オートインクリメント）ではなかったり  
  　＊　``id`` という名前ではなかったり  
  する列を、主キーにしたい場合には以下のような方法がある。

1. 【不正解】  
   ``create_table`` の引数に ``primary_key: '主キーにしたい列の名'`` 追加。
   * ``id`` 列は生成されなくなる。
   * ``id: false`` と重ねて指定した場合は本オプションは無視され、  
     単に「主キーのないテーブル」になる。
   * ```ruby
     create_table primary_key: "office_code" do |t|
       t.string :office_code, null: false, limit: 4
         :
     end
     ```
1. 【正解】  
   カラムの引数に ``primary_key: true`` 追加。  
   * 公式ドキュメントにはないが Qiita 記事にそう書いたものがある。
   * ```ruby
     create_table id: false do |t|
       t.integer :office_code, null: false, primary_key: true
         :
     end
     ```

* 参考サイト：
  * [Active Record マイグレーション - Railsガイド](https://railsguides.jp/active_record_migrations.html#%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
  * [Railsで主キーをid以外に設定し、ほかのテーブルとアソシエーションを結ぶ - Qiita](https://qiita.com/tanutanu/items/6c53b5290eaa9bf905d3#%E5%8F%82%E7%85%A7%E5%85%88%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%81%AE%E8%A8%AD%E5%AE%9A)
  * [create_table | Railsドキュメント](https://railsdoc.com/page/create_table)
  * [ActiveRecord::ConnectionAdapters::SchemaStatements](https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/SchemaStatements.html#method-i-create_table)

### 複合主キー（複数のカラムで主キーを構成）にする

参考：django は複合主キーをサポートしないらしい。

* [FAQ: データベースとモデル | Django ドキュメント | Django](https://docs.djangoproject.com/ja/3.2/faq/models/#do-django-models-support-multiple-column-primary-keys)
* [Django 複合主キー – 技術情報のメモ書](https://gijutsu.com/2021/01/19/django-composite-primary-key/)
* [複合主キーは使えない｜ヤス｜note](https://note.com/biz_yasu/n/nbbee332dace7)

Rails の場合

* Rails も基本的には使えないが、以下のような対策がある模様。  
  （個人的には 3. ではないかと思っている）。
  1. そのための gem を導入する。
  2. SQL 文を書いてできるようにする。
  3. 主キーのないテーブルとしつつ、キー属性セットに一意性制約を設定。  
     （＋ キー属性の各列には非ヌル制約）
* ただこれはやらない方が身のためかもしれない。
  * ``create`` ``find`` ``update`` ``destroy`` といった、  
    操作用関数がいずれにせよ使いにくくなるため。
  * **複合主キー** はフレームワークでは **対応しない（できない）** から、  
    **サロゲートキー** となってしまっても、フレームワークによって、  
    自動付与される ``id`` に任せた方が無難と覚えておくべきかもしれない。
* 参考サイト
  * [Railsで複合主キーのテーブルを扱う | RE:ENGINES](https://re-engines.com/2018/06/14/rails-composite-primary-key/)
  * [[Rails]複合主キーを持つテーブルのレコードを更新する(*非常用) - Qiita](https://qiita.com/tommy_aka_jps/items/8fcd7acdd86b42f834de)

### 主キーがないテーブルの扱い方

* ``create`` ``find`` ``update`` ``destroy`` に工夫が必要になる。
* こうする：
  * ``create`` を呼ぶ前にキー属性にちゃんと値を入れる。
  * ``find(主キー)`` のかわりに ``find_by(条件)`` あるいは ``where(条件)`` を使う。
  * ``update`` のかわりに ``.where(条件).update_all`` 。
  * ``destroy`` のかわりに ``.where(条件).destroy_all`` 。
* 参考サイト
  * [【Rails DB更新、該当するデータを全て更新するには】 - Qiita](https://qiita.com/clbcl226/items/27ab4625999b06849c34?utm_source=pocket_mylist)
  * [[Rails]deleteメソッドとdestroyメソッドの違いについて！！[初心者] - Qiita](https://qiita.com/jackie0922youhei/items/588cd6f62cb1ff9e9809?utm_source=pocket_mylist)


## 一意性制約

* 基本的な書き方
  * ``create_table`` で書く方法は存在しない。
  * ``create_table`` のあと ``add_index`` によりインデックスをつける。  
    そこに、一意性制約 ``unique: true`` をつける。
  * ```ruby
    class AddEmailToUsers < ActiveRecord::Migration
      def change
        add_column :users, :email, :string
        add_index :users, :email, unique: true
      end
    end
    ```
* 複数カラムの組み合わせで一意性制約をつける
  ```ruby
  add_index :users, [:block, :seat], unique: true
  ```

## 非ヌル制約

* ```
  t.string :name, null: false
  ```
* 参考サイト：
  * [create_table | Railsドキュメント](https://railsdoc.com/page/create_table)


## 外部キー

* 【基本】``t.references`` と ``foreign_key: true`` を使う。
  * ```ruby
    create_table :followers do |t|
      t.references :user, foreign_key: true
      t.references :follower, foreign_key: true
      t.timestamps
    end
    ```
  * ``t.references`` の効果として、列名が（勝手に）、  
    　＊　``:user`` から ``user_id`` に  
    　＊　``:follower`` から ``follower_id`` に  
    なる。
  * ``foreign_key: true`` の効果として、  
    　＊　外部キー制約  
    　＊　インデックス  
    が勝手に張られる。
    （ ``t.references`` でなければ効果はない ）  
    .
* 【応用】同じテーブルから２以上のカラムに外部キーが入る場合
  * ``t.references`` の第一引数は「カラム名」として定義し、  
    ``foreign_key:`` の値を（真偽値ではなく）ハッシュにして、  
    ``to_table:`` に 参照先テーブル名を指定する。
    ```ruby
    create_table :followers do |t|
      t.references :user, foreign_key: { to_table: :users }
      t.references :follower, foreign_key: { to_table: :users }
      t.timestamps
    end
    ```
* 参考サイト：
  * [【Rails5】外部キーの設定メモ - Qiita](https://qiita.com/Ryoga_aoym/items/763982c750ba88c6b3c6)
  * [Railsの外部キー制約とreference型について - Qiita](https://qiita.com/ryouzi/items/2682e7e8a86fd2b1ae47)
  * [[Rails]referencesを使用した外部キー設定で沼った - Qiita](https://qiita.com/Jwataru/items/7b840be38d4279224245)




