# 2022-08-01 (2)

## パッケージのインストール

```shell
$ sudo apt install jupyter-notebook r-base r-cran-irkernel
```

## パッケージ自動更新の設定

```shell
$ sudo crontab -e
```

* １日２回、３時と１５時に更新する。

```
05 3,15    * * * /usr/bin/apt update
15 3,15    * * * /usr/bin/apt upgrade -y
```

# 2022-08-01 (1)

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

Ubuntu Server AMD64 を選択 - [Ubuntu 22.04 LTS (Jammy Jellyfish)](https://releases.ubuntu.com/22.04/)

* 言語
  * Japanese がない - English を選択
* インストーラのアップデート
  * アップデートする を選択
* キーボード
  * Japanese を選択
* Minimal の選択別
  * Minimal ではない普通の Ubuntu Server の方（デフォルト）を選択。
  * Minimal は 人がログインしないクラウドなどの用途向けの OS とのこと。
* ネットワーク
  * ホストオンリーアダプタ（enp0s8）を手動（Manual）で固定に設定。  
    （インストール後にやろうとして難しくて諦めた以前の経験から）
     * Subnet: 192.168.56.0/24
     * Address: 192.168.56.xxx
     * Gateway: （空欄）
     * Name servers: （空欄）
     * Search domains: （空欄）
* SSH Server
  * インストールする
  * SSH Key -- GitHub からインポートする
  * パスワード認証 -- させない
* サードパーティ製ドライバの検索
  * 終了を待たず ``[Continue]``
* 追加のパッケージ
  * 何も選択せず


## 1) 仮想マシンの作成

on VirtualBox

* ディスク容量 60GB
* ホストオンリーアダプタを追加
