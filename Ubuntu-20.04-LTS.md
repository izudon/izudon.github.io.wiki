インストールしてから何をしたかを淡々と記録していくページ。

# 2020-04-25 Sat.

## 3) 基本的な初期設定

* :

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
