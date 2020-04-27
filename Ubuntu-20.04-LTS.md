インストールしてから何をしたかを淡々と記録していくページ。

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

```sh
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
