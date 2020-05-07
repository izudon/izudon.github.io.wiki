インストールしてから何をしたかを淡々と記録していくページ。

# 2020-05-07 Thu.

## 2) フォント関係

```console
$ sudo apt install woff-tools fonttools
```

* [第332回　Webフォントをつくろう：Ubuntu Weekly Recipe｜gihyo.jp … 技術評論社](https://gihyo.jp/admin/serial/01/ubuntu-recipe/0332)
  * `sfnt2woff` OpenType -> WOFF
  * `woff2sfnt` WOFF -> OpenType
* [日本語webフォントサブセット化について - Qiita](https://qiita.com/shiki_neki/items/befbc83cc768135ee763)
  * [Pythonでフォントをサブセット化する方法【フォント軽量化】 | クソざこCoding](https://www.zacoding.com/post/python-fonttools-subset/)
  * [subset — fontTools 3.30 documentation](https://rsms.me/fonttools-docs/subset.html)
  * [fonttools/fonttools: A library to manipulate font files from Python.](https://github.com/fonttools/fonttools)
* [【2019年版】Linuxでも使えるフリーフォント集](http://note.kurodigi.com/free-font2019/)


## 1) 地図関係

```console
$ sudo apt install gdal-bin osmium
```


# 2020-05-06 Wed.

URLエンコーディングがコマンドライン でしたかったので nkf を入れる。

```console
$ sudo apt install nkf
```

* [urlエンコード（コマンドライン／シェルスクリプト） - QIita](https://qiita.com/kkdd/items/d5a32b5981ed4b41d384)


# 2020-04-28 Tue.

## 3) Jupyter notebook VM 外からも操作可能にする

* [jupyter notebook で外部からの接続を許可する - Qiita](https://qiita.com/ciela/items/0e0392f600c92b93d7c6)

ありがたやありがたや。

```console
$ jupyter notebook --generate-config
Writing default config to: /home/<username>/.jupyter/jupyter_notebook_config.py
$ emacs /home/<username>/.jupyter/jupyter_notebook_config.py
```

VM 外からもつながるように。

```python
## The IP address the notebook server will listen on.
#c.NotebookApp.ip = 'localhost'
c.NotebookApp.ip = '0.0.0.0'
```

ブラウザが立ち上がるのがうざいので。

```python
## Whether to open in a browser after starting. The specific browser used is
#  platform dependent and determined by the python standard library `webbrowser`
#  module, unless it is overridden using the --browser (NotebookApp.browser)
#  configuration option.
#c.NotebookApp.open_browser = True
c.NotebookApp.open_browser = False
```

ありがちなポート番号を避ける。

```python
## The port the notebook server will listen on.
#c.NotebookApp.port = 8888
c.NotebookApp.port = 8088
```


## 2) 動作確認用テキストブラウザ

```console
$ sudo apt install lynx
```

* jupyter notebook にネットワーク越しでつながらない。
* localhost ならつながるのか確認のため lynx を導入。
* jupyter notebook は起動時自動的にブラウザを立ち上げるものらしく、  
  ほかにブラウザがないので lynx が勝手に立ち上がって動作確認できた。
* -> あとはネットワーク越しに見られる方法を・・・。


## 1) Python3 数値計算関係のライブラリ

* NumPy
* Pandas
* Matplotlib
* scikit-learn
* Jupyter-notebook

```console
$ sudo apt install \
    python3-numpy \
    python3-pandas \
	python3-matplotlib \
	python3-sklearn \
	python3-notebook
```

ちゃんとインストールできているか確認。

```console
$ python3 -c "import jupyter, matplotlib, numpy, pandas, scipy, sklearn"
```

* これらライブラリを実際に import する python プログラムを  
  コマンドラインから実行した。
* -> 何もエラー出ない。OK。


# 2020-04-27 Mon.

## 2) Emacs のモード

* `$ sudo apt install elpa-markdown-mode js2-mode`
  * Markdown, JavaScript の編集で着色してくれる環境。
  * 拡張子を見て自動的にやってくれる（~/.emacs 編集の必要なし）

## 1) Node.js 関係

* `$ sudo apt install npm`
* `$ sudo npm -g install hotnode`


# 2020-04-25 Sat.

## 5) Ruby, Jekyll 関係

* `sudo apt install zlib1g-dev`
  * nokogiri に必要


## 4) ツール類のインストール

* 開発ツールのインストール
  * `$ sudo apt install build-essential`
* その他諸々
  * `$ sudo apt install emacs bundler imagemagick zip unzip curl wget`

## 3) 日本／日本語環境にする

```console
#-- 日本語ランゲージパックのインストール
#   >>> ls や date など基本的なコマンドの出力やエラーメッセージの日本語のもの
$ sudo apt -y install language-pack-ja

#-- デフォルトロケールを日本語にする
#   >>> ロケールを日本語に設定すれば出力やエラーメッセージなどが日本語になる
$ sudo update-locale LANG=ja_JP.UTF8

#-- 日本語manページのインストール
#   >>> $ man ls などが日本語で読める manpages-ja-dev : man stdio など
$ sudo apt -y install manpages-ja manpages-ja-dev

#-- タイムゾーンを日本（Asia/Tokyo）にする
#   >>> GUI もあるらしい sudo dpkg-reconfigure tzdata
$ sudo timedatectl set-timezone Asia/Tokyo
```

## 2) ISO イメージよりインストール

Ubuntu Server AMD64 を選択 - [Ubuntu 20.04 LTS (Focal Fossa)](http://releases.ubuntu.com/focal/)

* 言語
  * Japanese がない - English を選択
* キーボード
  * Japanese を選択
* ネットワーク
  * ホストオンリーアダプタ（enp0s8）を手動（Manual）で固定に設定。  
    （インストール後にやるやり方がすこぶる難しくやり直した）
     * Subnet: 192.168.56.0/24
     * Address: 192.168.56.xxx
     * Gateway: （空欄）
     * Name servers: （空欄）
     * Search domains: （空欄）
* SSH Server
  * インストールする
  * SSH Key -- GitHub からインポートする
  * パスワード認証 -- させない
* 追加のパッケージ
  * 一切選択せず


## 1) 仮想マシンの作成

on VirtualBox

* ディスク容量 30GB
* ホストオンリーアダプタを追加
