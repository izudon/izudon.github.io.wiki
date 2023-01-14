# あ

## 生ＳＱＬ

方法は３つある。

1. ``.execute`` クエリの実行
   * UPDATE文などの実行目的。結果取得には馴染まない。
   * ``ActiveRecord::Base.connection.execute()``
1. ``.select_all`` SELECT文の結果取得
   * ``ActiveRecord::Base.connection.select_all()``
   * [``ActiveRecord::Result``](https://api.rubyonrails.org/classes/ActiveRecord/Result.html) クラスで返ってくる。
1. ``.find_by_sql`` Model オブジェクトの結果配列として取得。
   * ``Model.find_by_sql``
　　* 背後では上述の ``select_all`` を呼んでいる。

【参考】[Railsの生SQL概要：execute, select_all, find_by_sqlの使い方を覚える - Qiita](https://qiita.com/sobameshi0901/items/fd9854a0a5151fdc67f2)

### プレースホルダの利用

* [``sanitize_sql_array``](https://api.rubyonrails.org/v7.0.4/classes/ActiveRecord/Sanitization/ClassMethods.html#method-i-sanitize_sql_array) メソッドやその仲間たちを用いる。
  * [``ActiveRecord::Sanitization``](https://api.rubyonrails.org/classes/ActiveRecord/Sanitization.html)
    クラスのクラスメソッドだが、  
    [``ActiveRecord::Base``](https://api.rubyonrails.org/classes/ActiveRecord/Base.html)
    クラスにインクルードされているので、  
    ``ActiveRecord::Base.sanitize_sql_array()`` として用いることができる。
  * プレースホルダに値がインされた **SQL文（文字列）が返る**（もよう）。  
    （なのでこの結果を ``select_all`` や ``find_by_sql`` などに渡す）。
  * Rails 5.2 以降は ``Model.sanitize_sql_array()`` などとして利用可。

【参考】

* [RailsでSQLインジェクションの対策：whereやsanitize_sqlメソッド – 株式会社ルーター](https://rooter.jp/programming/ruby/rails_use_where_or_sanitize_sql_methods_to_avoid_sql_injection/)
* [select_allで複雑なSELECT文を生SQLで取得 - Qiita](https://qiita.com/chocoken517/items/e46ab41a053afdf763cc)


## ``ActiveRecord::Relation``

### 遅延実行

* ``.select`` ``.where`` ``.group`` などで作成される参照系 SQL は、  
  ``ActiveRecord::Relation`` オブジェクトとしてまずはビルドされ、  
  結果が必要になったタイミング（ビューの中等）で発行されて値や配列になる。
* ``.load`` とすればそのタイミングで発行される。

### インスタンス変数

内部状態を管理するために以下のインスタンス変数を用いている。

* ``@values`` 条件等が格納。
* ``@records`` SQLの結果が格納。
* ``@loaded`` SQLを発行したか否かをこれで管理。  
  （ ``loaded?`` メソッドで参照可 ）

### a

* [Active Recordともっと仲良くなって自然に優しいコードを書くぞ - SmartHR Tech Blog](https://tech.smarthr.jp/entry/2021/11/11/151444)
* [Railsの生SQL概要：execute, select_all, find_by_sqlの使い方を覚える - Qiita](https://qiita.com/sobameshi0901/items/fd9854a0a5151fdc67f2)
* [ActiveRecord::Relationとは一体なんなのか | ⬢ Appirits spirits](https://spirits.appirits.com/doruby/8831/)