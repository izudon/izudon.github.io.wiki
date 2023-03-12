# インストール記録

## Redmica 2.2.0 を Ubuntu server 22.04 LTS にインストールするまで

１．ソースコードのダウンロード・解凍。

```shell
$ wget https://github.com/redmica/redmica/archive/refs/tags/v2.2.0.tar.gz
$ tar xvfz v2.2.0.tar.gz
$ cd redmica-2.2.0
```

２．``bundle install``

```shell
$ bundle config set --local path vendor/bundle
$ bundle install
```