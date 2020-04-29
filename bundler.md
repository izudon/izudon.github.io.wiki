# bundler とは・・・

数ある gem を、依存関係をバージョンを含めて考慮して解決し、  
インストールしてくださるありがたい神のようなツール。

* `bundle init` 雛形 Gemgile の作成。
* `bundle install` 必要な gem 一式をインストール。
* `bundle update` 必要な gem 一式を再構築（バージョンアップをフォローする場合など）。


## 使い方

1. Gemfile というファイルをカレンドディレクトリに作る。
    * `$ bundler init` と打てば雛形ができる。
2. Gemfile を編集する。
    * 単純に欲しい gem を書くだけ。
    * 欲しいバージョンがあるのならばそれも。
3. インストール先を明示して `bundler` コマンドを打つ。
    * `$ bundler install --path .bundle/` といった具合。
    * 依存関係をバージョンを含めて考慮して解決し、  
      数々の gem がインストールされるはず。

雛形 Gemfile :

```ruby
# frozen_string_literal: true

source "https://rubygems.org"

git_source(:github) {|repo_name| "https://github.com/#{repo_name}" }

# gem "rails"
```


## コマンドの打ち方

* ローカルに gem をインストールした場合、当然その `bin/` には  
  パスは通っていないので、コマンドとして打てない。
   * `.bundle/ruby/2.5.0/bin/jekyll` などとガンバって打ってみても、  
     依存先の gem にパスが通ってないのでエラーになる。
* そんなときは `bundle exec` を加えて打てば良い。  
  `$ bundle exec jekyll new my-awesome-site` といった具合。
   * こうすると bundler が、先の gem インストールディレクトリ**だけ**を  
     gem path として指定した上でコマンドを実行してくれるので大助かり。  
   * システム全体としてインストールしてある gem を一部参照してしまったり  
     ということなく、バージョンを含めて解決済みの依存関係のもと、  
     ゴキゲンにコマンドが働いてくれる。


# 参考

* [bundler、bundle execについて　※自分用メモ - Qiita](https://qiita.com/dawn_628/items/1821d4eef22b9f45eea8?fbclid=IwAR3ys4ECqOSM6ms2q1oipd_HWmAjSmlVNd4Xy6QSOlL95qrLvm0NC9K0WtA#-bundler%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88%E3%81%AF%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E5%85%88%E9%A0%AD%E3%81%ABbundle-exec%E3%82%92%E4%BB%98%E3%81%91%E3%82%8B%E3%81%93%E3%82%8C%E3%82%92%E3%82%84%E3%82%89%E3%81%AA%E3%81%84%E3%81%A8%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E5%81%B4%E3%81%AEgem%E3%82%92%E6%8C%87%E5%AE%9A%E3%81%97%E3%81%9F%E3%81%93%E3%81%A8%E3%81%AB%E3%81%AA%E3%82%8A%E3%81%BE%E3%81%99%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E5%85%B1%E9%80%9A%E3%81%AE%E5%A0%B4%E6%89%80%E3%82%92%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AB%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%8C%E5%AE%9F%E8%A1%8C%E3%81%95%E3%82%8C%E3%82%8B)
