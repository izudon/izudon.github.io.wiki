# 基本コマンド

* ``yarn install`` 依存ライブラリ群の取得・展開
* ``yarn add`` 依存ライブラリに追加
* ``yarn add --dev`` ``npm i --dsave-dev`` と同じ。

# ``yarn`` をちゃんとインストールする

**``yarn`` は npm のパッケージの一つだった**

1. node 最新版を入れる
   * [[node]] の項参照
1. yarn を入れる
   * ```shell
     $ sudo npm install -g yarn
     ```
1. バージョン確認
   * ```shell
     $ yarn --version
     1.22.19
     ```

# ``yarn`` のバージョンを１以上にする

Ubuntu のデフォルトの apt パッケージで ``yarn`` を入れようとすると、  
``cmdtest`` で入れるしかなく、またバージョンが ``0.32+git`` という、  
不可解なものになってしまい、必要な機能が使えなかったりする。

```shell
$ yarn --version
コマンド 'yarn' が見つかりません。次の方法でインストールできます:
sudo apt install cmdtest
```

インストール後：

```shell
$ yarn --version
0.32+git
```

``apt search`` の結果

```shell
$ apt search yarn
ソート中... 完了
全文検索... 完了  
cmdtest/jammy 0.32.14.gcdfe14e-2 all
  blackbox testing of Unix command line programs
　：
（略）
　：
yarnpkg/jammy 1.22.10+~cs22.25.14-8 all
  Fast, reliable and secure npm alternative
```

これを回避するためには、ホームページにあるように、  
Node のツール ``corepack`` を使ってインストールする。

* [Installation | Yarn - Package Manager](https://yarnpkg.com/getting-started/install)