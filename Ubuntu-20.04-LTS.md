インストールしてから何をしたかを淡々と記録していくページ。

# 2021-08-22

サーバが「いつの間にか」リブートがかかっていたので対処した。

```
izui     pts/0        133.xxx.xxx.xxx  Sun Aug 22 07:30   still logged in
reboot   system boot  5.4.0-81-generic Wed Aug 18 11:01   still running
```

８月１８日の昼に何があったんだ・・・。

（原因を探る）

* 「ubuntu なぜか reboot」で検索し
  [こちら](https://yoshinorin.net/2017/11/27/linux-inspect-reboot/)
  のサイトを発見。
* ``/var/log`` から ``auth.log`` などに痕跡がある可能性があるとの情報で、  
  当該時点付近を見あたるとなんと「power key pressed」と書き出されていた。

```
Aug 18 10:49:47 tk2-404-43342 systemd-logind[714]: Power key pressed.
Aug 18 10:49:47 tk2-404-43342 systemd-logind[714]: Powering Off...
Aug 18 10:49:48 tk2-404-43342 systemd-logind[714]: System is powering down.
Aug 18 11:01:25 tk2-404-43342 sshd[766]: Server listening on 160.xxx.xxx.xxx port xxx.
Aug 18 11:01:25 tk2-404-43342 systemd-logind[721]: New seat seat0.
Aug 18 11:01:25 tk2-404-43342 systemd-logind[721]: Watching system buttons on /dev/input/event0 (Power Button)
Aug 18 11:01:25 tk2-404-43342 systemd-logind[721]: Watching system buttons on /dev/input/event1 (AT Translated Set 2 keyboard)
```

* 仮想サーバに power key があるとは思えないので、何者かがそういう信号を、  
  管理画面から送ったに違いないと思われるが一応 google で検索してみる。
* 「power key pressed」で検索しこちらの記事を発見。
  * [Unexpected shutdown with a "Power key pressed." log](https://unix.stackexchange.com/questions/454329/unexpected-shutdown-with-a-power-key-pressed-log)
* 可能性としては不慮の事故で誰かが電源キーに触れてしまったか、  
  同等の電気信号がマシンが認識してしまったものと考えられると。
* いずれにしても電源キーの押下を無効化するオプションが OS 側にあるらしい。  
  イタズラで再起動されてはたまらないからこれを有効化しておくことにした。

```shell
$ sudo vi /etc/systemd/logind.conf
```

```
#HandlePowerKey=poweroff
HandlePowerKey=ignore
```

```shell
$ sudo systemctl restart systemd-logind
```


# 2021-03-30

```shell
$ sudo apt install mailutils
```

* メールコマンドのインストール。


# 2020-08-06 Thu.

```shell
$ sudo apt install r-base
$ sudo apt install r-cran-devtools
```

* GNU R 統計計算・グラフィックスシステム。
* およびその devtools（CPAN ならぬ CRAN からパッケージダウンロードしてきて追加できる）。


# 2020-07-17 Fri.

```shell
$ sudo pip3 install logzero
```

* [cl-tohoku](https://github.com/cl-tohoku/) / [bert-japanese](https://github.com/cl-tohoku/bert-japanese) の実行に必要だったため。


# 2020-07-09 Thu.

```shell
$ sudo apt install cmake
```


# 2020-07-08 Wed.


## 2) [Huggingface / Transformers](https://github.com/huggingface/transformers) のインストール

```shell
$ git clone https://github.com/huggingface/transformers
$ cd transformers
$ pip3 install .
$ pip3 install -r ./examples/requirements.txt
$ pip3 install -e ".[testing]"
$ make test
$ make test-examples
```

## 1) 必要そうなライブラリのインストール

```shell
$ sudo pip3 install transformers
$ sudo pip3 install tensorflow
$ sudo apt install python3-keras
```

# 2020-07-06 Mon.

```shell
$ sudo pip3 install Janome
$ sudo pip3 install torch torchvision
$ sudo pip3 install torchtext
```


# 2020-07-03 Fri.

自然言語処理関係を一式。

## JUMAN / JUMAN++

### PyKNP

```shell
$ sudo pip3 install pyknp
```

### pip

```shell
$ sudo apt install python3-pip
```

### JUMAN

```shell
$ sudo apt install juman juman-dic
```


## MeCab

### MeCab and its Dictionaries

```shell
$ sudo apt install `apt search mecab | grep ^mecab | cut -d / -f 1`
```

* mecab
* mecab-ipadic
* mecab-ipadic-utf8
* mecab-jumandic
* mecab-jumandic-utf8
* mecab-naist-jdic
* mecab-naist-jdic-eucjp
* mecab-utils

### MeCab Python Bindings

```shell
$ sudo apt install python3-mecab
```


# 2020-05-12 Tue.

[`tippecane`](https://github.com/mapbox/tippecanoe) をインストール。

```shell
$ sudo apt install libsqlite3-dev
$ git clone https://github.com/mapbox/tippecanoe.git
$ cd tippecanoe
$ make -j
$ sudo make install
```

# 2020-05-07 Thu.

## 2) フォント関係

```shell
$ sudo apt install woff-tools fonttools
```


## 1) 地図関係

```shell
$ sudo apt install gdal-bin osmium
```


# 2020-05-06 Wed.

URLエンコーディングがコマンドライン でしたかったので nkf を入れる。

```shell
$ sudo apt install nkf
```

* [urlエンコード（コマンドライン／シェルスクリプト） - QIita](https://qiita.com/kkdd/items/d5a32b5981ed4b41d384)


# 2020-04-28 Tue.

## 3) Jupyter notebook VM 外からも操作可能にする

* [jupyter notebook で外部からの接続を許可する - Qiita](https://qiita.com/ciela/items/0e0392f600c92b93d7c6)

ありがたやありがたや。

```shell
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

```shell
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

```shell
$ sudo apt install \
    python3-numpy \
    python3-pandas \
	python3-matplotlib \
	python3-sklearn \
	python3-notebook
```

ちゃんとインストールできているか確認。

```shell
$ python3 -c "import jupyter, matplotlib, numpy, pandas, scipy, sklearn"
```

* これらライブラリを実際に import する python プログラムを  
  コマンドラインから実行した。
* -> 何もエラー出ない。OK。


# 2020-04-27 Mon.

## 2) Emacs のモード

* `$ sudo apt install elpa-markdown-mode elpa-yaml-mode js2-mode`
  * Markdown, JavaScript の編集で着色してくれる環境。
  * 拡張子を見て自動的にやってくれる（~/.emacs 編集の必要なし）

## 1) Node.js 関係

* `$ sudo apt install npm`
* `$ sudo npm -g install hotnode`


# 2020-04-25 Sat.

## 5) Ruby, Jekyll 関係

* `sudo apt install bundler zlib1g-dev`
  * nokogiri に必要


## 4) ツール類のインストール

* 開発ツールのインストール
  * `$ sudo apt install build-essential`
* その他諸々
  * `$ sudo apt install emacs imagemagick zip unzip curl wget`

## 3) 日本／日本語環境にする

```shell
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
