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

# マージの本質

``git pull --rebase``

* [git pull と git pull –rebase の違いって？図を交えて説明します！ – KRAY Inc.](https://kray.jp/blog/git-pull-rebase/)
* [【git】分かりやすく！mergeは「合流」、rebaseは「付け替え」! - NullNote](http://nullnote.com/web/git/merge_rebase/)

