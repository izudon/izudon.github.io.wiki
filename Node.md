# Node 最新版のインストール

普通に apt から入れるとかなり前のバージョンになることがある。


## ``n`` を使う

* [Ubuntu で Node の最新版/推奨版を使う (n コマンド編) #Node.js - Qiita](https://qiita.com/cointoss1973/items/c000c4f84ae4b0c166b5)
  * ``sudo npm install n -g``
  * ``sudo n lts`` したあとに ``sudo apt purge nodejs npm`` 。


## apt のリポジトリに追加する

* [nodesource/distributions: NodeSource Node.js Binary Distributions](https://github.com/nodesource/distributions)

```shell
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash - &&\
sudo apt-get install -y nodejs
```



# Node.js とは・・・

* JavaScript を Python や Ruby, Perl のように  
  ローカルホスト上で動くプログラム言語へと拡張しようというもの。
* Python が `python3 -m http.server 8888 &` というコマンドで  
  一瞬にして HTTPサーバを実現したように、  
  JavaScript も Node.js 上で一瞬にして HTTPサーバを実現できる。
