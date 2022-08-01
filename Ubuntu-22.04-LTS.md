# 2022-07-07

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
* 追加のパッケージ
  * 一切選択せず


## 1) 仮想マシンの作成

on VirtualBox

* ディスク容量 60GB
* ホストオンリーアダプタを追加
