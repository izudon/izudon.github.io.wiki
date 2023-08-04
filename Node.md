# Node 最新版のインストール

* [nodesource/distributions: NodeSource Node.js Binary Distributions](https://github.com/nodesource/distributions)

```shell
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash - &&\
sudo apt-get install -y nodejs
```

普通に apt から入れるとかなり前のバージョンになることがある。


# Node.js とは・・・

* JavaScript を Python や Ruby, Perl のように  
  ローカルホスト上で動くプログラム言語へと拡張しようというもの。
* Python が `python3 -m http.server 8888 &` というコマンドで  
  一瞬にして HTTPサーバを実現したように、  
  JavaScript も Node.js 上で一瞬にして HTTPサーバを実現できる。
