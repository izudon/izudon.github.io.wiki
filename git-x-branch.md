# リモートブランチの設定

```shell
$ git remote add origin ssh://user@server.name.example.com:<port>/~/repos/xxxxx.git
```

```shell
$ git push --set-upstream origin main
$ git push
```


# ブランチの確認・作成・移動

```shell
$ git branch
* master
```

```shell
$ git checkout -b topic
$ git branch
  master
* topic
```

# GitHub を（更新可能で）クローンする

```shell
$ git clone ssh://git@github.com/izudon/izudon.github.io.wiki.git w.git
$ git clone       git@github.com:izudon/izudon.github.io.wiki.git w.git
# 双方同じ意味（ざっくりいうと）
# 自分の GitHub アカウント名 ではなく 常に git@ となる点に注意。
```

* ``2022.03.20``
  [GitHub が git:// を無効にした件 | something tech.](https://blog.web-apps.tech/github-disabled-git-protocol/)
* ``2021.09.10``
  [GitHub Gitプロトコルのセキュリティ向上策（変更）を実施](https://codezine.jp/article/detail/14839)
* [SSH を使用した GitHub への接続 - GitHub Docs](https://docs.github.com/ja/authentication/connecting-to-github-with-ssh)
* [Git - 転送プロトコル](https://git-scm.com/book/ja/v2/Git%E3%81%AE%E5%86%85%E5%81%B4-%E8%BB%A2%E9%80%81%E3%83%97%E3%83%AD%E3%83%88%E3%82%B3%E3%83%AB)

# マージの本質

``git pull --rebase``

* [git pull と git pull –rebase の違いって？図を交えて説明します！ – KRAY Inc.](https://kray.jp/blog/git-pull-rebase/)
* [【git】分かりやすく！mergeは「合流」、rebaseは「付け替え」! - NullNote](http://nullnote.com/web/git/merge_rebase/)

