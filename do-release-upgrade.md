* Linux 系の OS のアップグレードのやりかたをまだ経験していなかったので。
* [[Ubuntu 20.04 LTS]] 出たタイミングで経験しておいた。

# 基本的な手順

1. 未アップグレードのパッケージを全て最新版にアップグレードする。
   * `$ sudo apt update`
   * `$ sudo apt upgrade`
2. 再起動する
   * パッケージのアップグレード後再起動しないと怒られる。
2. その後、OS のアップグレードコマンドを２回叩く。
   * `$ sudo do-release-upgrade`
   * `$ sudo do-release-upgrade -d`
3. インストールされるパッケージについて細かい質問があるが逐一答うえる。  
   パッケージその他のダウンロードとインストールが終われば再起動して完了。
   * バージョンの確認： `$ lsb_release -a`


# 参考

* [Ubuntuのアップグレードのやり方 - Ubuntu入門](https://kaworu.jpn.org/ubuntu/Ubuntu%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%82%B0%E3%83%AC%E3%83%BC%E3%83%89%E3%81%AE%E3%82%84%E3%82%8A%E6%96%B9)