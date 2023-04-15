* [[Rails init]]
* [[Rails VerUp]]
* [[Rails credentials]]
* [[Rails Model]]
* [[Rails 単数形と複数形]]
* [[Rails JSON|Ruby JSON]]
* [[Rails CORS]]
* [[Rails トークンベース認証]]
* [[Rails Tutorial]]

# pikawaka.com

1. 基本
   * [【Rails】 Pryを使ってデバッグをしてみよう！ | Pikawaka](https://pikawaka.com/rails/pry)
1. マイグレ
   * [【Rails】 マイグレーションファイルを徹底解説！ | Pikawaka](https://pikawaka.com//migration)
1. Ｒ
   * [【Rails】 モデルのスコープ機能(scope)の使い方を１から理解する | Pikawaka](https://pikawaka.com//scope?utm_source=pocket_saves)
   * [【Rails】 JSON形式のデータを返却する方法とは？ | Pikawaka](https://pikawaka.com//json)
   * [【Rails】 N+1問題とは？原因と対処法を徹底解説！ | Pikawaka](https://pikawaka.com//n1)
   * [【Rails】 N+1問題をincludesメソッドで解決しよう！ | Pikawaka](https://pikawaka.com//includes)
   * [【Rails】 豊富なサンプルコードでselectメソッドを理解する！ | Pikawaka](https://pikawaka.com//select)
   * [【Rails】 whereメソッドを使って欲しいデータの取得をしよう！ | Pikawaka](https://pikawaka.com//where)
1. ＣＵＤ
1. アソシエ
1. ヴァリデ
   * [【Rails】 Railsのバリデーションの使い方をマスターしよう！ | Pikawaka](https://pikawaka.com//validation)
1. コールバック


# Rails の DBマイグレーション

マイグレーションとは・・・

* SQLを書くことなく Ruby でデータベース内にテーブルを作成することができる機能。
* Rails 内の ActiveRecord という機能が Ruby を SQL に自動翻訳する。  
* -> いわゆる O/R マッパーである。
* Rails で用いられている（MVCフレームワークにおける）モデル（M）（≒データ型）に  
  変更がある時、差分を SQL に翻訳して出力するコマンドがある。
   * 例 `$ rails g model Blog` -- Blog というモデルについて出力する場合
* 新規に生成するコマンドもある
   * 例 `$ rails g migration CreateBlogs` -- Blog というモデルについて出力する場合
* 出力は `20151213130638_create_blogs.rb` のような
   * 年月日時分秒付きのファイル名で
   * `./db/migrate/` に出力される。
   * -> ファイル名が日付始まりなので自然と時系列順に並ぶ。
   * -> [Redmine でも多数出力されている](https://github.com/redmine/redmine/tree/master/db/migrate)
* `$ rake db:migrate` というコマンドを打つと、  
  これらのうちまだ実行されていない O/R マッパのコードが実行される（DBに反映される）。
   * -> アプリのバージョンアップの際はこの操作で DB を更新する。

但し・・・

* 後述の「実行モード」により、コミット先の DB が切替わる設定のことがあるため、  
  環境変数の指定 `RAILS_ENV=xxxxx` をつけたほうがいい。
* また、「実行モード」により、接続先 DB が変わる場合（SQLite -> MySQL など）、  
  gem が更新されたりすることがあるので、先頭に `bundle exec` とつけたほうがいい。
* かつ、そのときログイン中のユーザでは、DB に更新権限がないことがあるため、  
  冒頭に `sudo` コマンドが必要である。
* 結果的に、マイグレーションを実行するコマンドは以下のようになる。

```shell
$ sudo -u <db_user> RAILS_ENV=<exec_mode> bundle exec rake db:migrate
```

### 参考

* [Rails初心者がつまずきやすい「マイグレーション」](https://www.transnet.ne.jp/2015/12/29/rails%E5%88%9D%E5%BF%83%E8%80%85%E3%81%8C%E3%81%A4%E3%81%BE%E3%81%9A%E3%81%8D%E3%82%84%E3%81%99%E3%81%84%E3%80%8C%E3%83%9E%E3%82%A4%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%80%8Dcolnr/)


# Rails の実行モード

```shell
$ RAILS_ENV=production bundle exec rake db:migrate
```

* Rails には「実行モード」というのがある。
* 実行モードは production, test, development などのキーワードで示される。
* データベースの接続方法を database.yml で指定したりするが、  
  ここに各実行モードごとのデータベース接続設定を  
  書いておくことが可能である。例えば・・・
   * development モードならローカルディスクの sqlite3。
   * test モードなら MySQL の試験環境。
   * prodoction モードなら MySQL の本番環境。
* bundle, rake などをするときもこの「実行モード」が効いてくる。  
  モードを間違えると Gems のインストールがなされなかったり  
  必要なテーブルができなかったりすることがありえる。
* 実行モードはシステムの（OSの／シェルの）環境変数  
  RAILS_ENV で指定する。

```shell
$ RAILS_ENV=production bundle exec rake db:migrate
```

これでこのコマンドの意味がわかった。

### 参考

* [railsの実行モードの設定　RAILS_ENV | 初心者向け | DoRuby](https://doruby.jp/users/katsuo_on_rails/entries/rails_RAILS_ENV)
