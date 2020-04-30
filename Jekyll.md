* [Jekyll • Simple, blog-aware, static sites | Transform your plain text into static websites and blogs](https://jekyllrb.com/)

# 2nd step

* `$ jekyll new my-awesome-site` をしたあと、各フォルダの意味合いやなんかを・・・
* [Step by Step Tutorial](https://jekyllrb.com/docs/step-by-step/01-setup/) を読んで理解するのが最も理にかなった学び方かと思う。
* [[gem]] と [[bundler]] についても一定の理解があった方が良い。
* `$ bundle exec jekyll serve --host=0.0.0.0` ああこれについても言いたいのだけれど。
* あともう少し踏み込んで描きたいけどちょっと先を急ぐ。


# 1st step

公式サイトの手軽さ満載の以下３コマンドを苦労して実行する。

```console
~ $ gem install bundler jekyll
~ $ jekyll new my-awesome-site
~ $ cd my-awesome-site
~/my-awesome-site $ bundle exec jekyll serve
# => Now browse to http://localhost:4000
```


## 1-1. インストール

公式によれば `bundler`, `jekyll` ２つの gem が必要。

* Ubuntu にはパッケージが用意されている。
  * `# apt install bundler jekyll`
  * -> `/usr/bin/bundler`, `/usr/bin/jekyll`
* CentOS にはパッケージはないみたいなので gem で入れる。
  * ~~`# yum install rubygem-bundler` bundler はあったのでパッケージから~~
  * ~~-> `/usr/bin/bundler`~~
  * `# gem install bundler jekyll`
  * -> `/usr/local/bin/bundler`, `/usr/local/bin/jekyll`

## 1-2. サイト作成

```console
$ jekyll new my-awesome-site
$ cd my-awesome-site
```

* このとき、`bundler` と `jekyll` のインストール場所が異なると、  
  足りない gem 一式をローカルにインストールしようとし始めるなど  
  挙動が怪しくなるので、同じようなやり方でインストールしておくのがよい。


## 1-3. プレビュー

```console
$ bundle exec jekyll serve --host=0.0.0.0
```

* `--host=0.0.0.0` が無いと、ローカルホスト経由でしか見れない。  
  仮想サーバなどで動かして外部から確認するならこのオプションが必要。  
  情報元：[ruby - Connect to a locally built Jekyll Server using mobile devices in the LAN - Stack Overflow](https://stackoverflow.com/questions/16608466/connect-to-a-locally-built-jekyll-server-using-mobile-devices-in-the-lan)
* CentOS の場合、ファイアウォールをオフることも必要。

![こんなのができた](https://izudon.github.io/assets/images/for-github-wiki/my-awesome-site.png)


# 参考

* [GitHub Pages | Jekyll • シンプルで、ブログのような、静的サイト](https://jekyllrb-ja.github.io/docs/github-pages/)
* [GitHub PagesにJekyllを使っていい感じのページを作る例 - Qiita](https://qiita.com/stkdev/items/0e2df27736acbea9bd26)
