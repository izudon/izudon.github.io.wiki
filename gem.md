# gem とは・・・

* Ruby のライブラリパッケージ管理システム。
* Ruby をインストールするとまず間違いなくインストールされる。
* Python の pip、 Perl の cpan、 Node の npm に相当。

## コマンドライン（サブコマンド）初級編

```sh
$ sudo gem install <gemname>
$ sudo gem uninstall <gemname>
$ sudo gem cleanup
```

## コマンドにもなる gem

* 個々の gem にはコマンドとして機能するものもある。  
  以下の有名なコマンドはいずれも gem である。
  * *bundler*（gem の依存関係をバージョンも含めて管理するコマンド）
  * *rake*（make, gmake, Makefile とかいわれるものの ruby 版）
  * *rails*（ウェブアプリケーションフレームワーク Ruby on Rails）
  * *jekyll*（静的ウェブページビルダー）

## インストール先

gem のインストール先には以下の２パターンがある。

1. システム全体としてインストールする場合
    * **root 権限**が必要。
    * *bundler* など有名なものは OS のパッケージになっているケースがある。
       * `$ sudo apt install bundler` といった具合。
       * -> `/usr/` 配下などにインストールされる。
       * -> `/usr/lib/ruby/gems/` などにライブラリ。
       * -> `/usr/bin/` にコマンド。
    * *jekyll* などマイナーなものは gem コマンドでインストールする。  
       * `$ sudo gem install jekyll` といった具合。
       * -> `/usr/local/` 配下などにインストールされる。
       * -> `/usr/local/lib/gems/` などにライブラリ。
       * -> `/usr/local/bin/` にコマンド。
2. 特定のアプリケーションなどでの利用のためあるいは、  
   OS で用意されたものとは異なるバージョンが欲しい場合などに、  
   ホームディレクトリ（~/）以下などにインストールする場合
    * **ユーザ権限**のみで可能。
    * 後述するように Gemfile を書いて bundler を使うべき。

## bundler の利用

### bundler とは・・・

数ある gem を、依存関係をバージョンを含めて考慮して解決し、  
インストールしてくださるありがたい神のようなツール。

### 使い方

1. Gemfile というファイルをカレンドディレクトリに作る。
    * `$ bundler init` と打てば雛形ができる。
2. Gemfile を編集する。
    * 単純には欲しい gem を書くだけ。
3. インストール先を明示して `bundler` コマンドを打つ。
    * `$ bundler install --path .bundle/` といった具合。
    * 依存関係をバージョンを含めて考慮して解決し、  
      数々の gem がインストールされるはず。

### コマンド gem の打ち方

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

