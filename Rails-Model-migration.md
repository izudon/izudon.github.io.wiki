# マイグレーションファイルの生成

## 概要

* マイグレーションファイルは ``rails g migration`` といったコマンドで生成できるが・・・
  * 最終的には手作業目視確認にて完成させなければならない。
  * マイグレーションファイル名、クラス名、マイグレーションの内容には、関連性があり、  
    ある種の規則を逸脱した場合にはエラーとなってマイグレーションできない点に注意が必要。  
    （このため以下にその命名規則について述べる）。
  * 参考資料は：
    [Active Record マイグレーション - Railsガイド](https://railsguides.jp/active_record_migrations.html?utm_source=pocket_saves#%E3%83%9E%E3%82%A4%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)

```shell
$ rails g migration <マイグレーションクラス名> [[カラム１] [カラム２]...]
```

## ケース

* マイグレーションクラス名は **パスカルケース**（PascalCase） 。
* マイグレーションファイル名は **スネークケース**（snake_case） 。
* 実際に作成されるテーブルやカラムの名称は **スネークケース**（snake_case） 。
  * キャメルケース（camelCase）
  * パスカルケース（PascalCase）
  * スネークケース（snake_case）
  * ケバブケース（kebab-case）

## マイグレーションクラス名

* テーブルの作成 ``CreateTttt`` 削除 ``DropTttt``
* カラムの追加 ``AddCcccToTttt`` 削除 ``RemoveCcccFromTttt``

## カラムの列挙

*  ``title:string content:text`` といったかたちでおこなう。


# マイグレーションオブジェクト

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


