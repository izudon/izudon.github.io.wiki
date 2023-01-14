# あ

## ``ActiveRecord::Relation``

### 遅延実行

* ``.select`` ``.where`` ``.group`` などで作成される参照系 SQL は、  
  ``ActiveRecord::Relation`` オブジェクトとしてまずはビルドされ、  
  結果が必要になったタイミング（ビューの中等）で発行されて値や配列になる。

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