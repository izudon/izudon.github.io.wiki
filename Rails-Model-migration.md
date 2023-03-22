# マイグレーションオブジェクト

* Rails の認識ではＤＢは以下のようなオブジェクトからなり、  
  それぞれ ``add`` したり ``remove`` したり、``change`` したりするものである。

1. テーブル系
   1. ``create_`` ``drop_`` ``rename_`` ``change_`` **``table``**
   1. ``create_`` ``drop_`` ``       `` ``       `` **``join_table``**
1. 列系
   1. ``add_`` ``remove_`` ``rename_`` ``change_`` **``column``**
   1. ``add_`` ``remove_`` ``       `` ``       `` **``reference``**
   1. ``add_`` ``remove_`` ``       `` ``       `` **``timestamps``**
1. 制約系
   1. ``add_`` ``remove_`` ``rename_`` ``       `` **``index``**
   1. ``add_`` ``remove_`` ``       `` ``       `` **``foreign_key``**
   1. ``add_`` ``remove_`` ``       `` ``       `` **``check_constraint``**
1. 属性系
   1. ``change_`` **``column_comment``**
   1. ``change_`` **``column_default``**
   1. ``change_`` **``column_null``**
   1. ``change_`` **``table_comment``**


* [ActiveRecord::ConnectionAdapters::SchemaStatements](https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/SchemaStatements.html)
* [ActiveRecord::ConnectionAdapters::TableDefinition](https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/TableDefinition.html)
* [ActiveRecord::ConnectionAdapters::Table](https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/Table.html)


# ``rails g migration``

```shell
$ rails g migration <マイグレーションクラス名> [[カラム１] [カラム２]...]
```

