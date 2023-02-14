# コマンド総覧

1. 「初期化系」コマンド
   * ``config`` ``init`` ``clone``
1. 「ローカル系」コマンド
   * ``commit`` ``add`` ``rm`` ``mv`` ``status``
   * ``reset`` ``revert`` ``clean``
1. 「リモート系」コマンド
   * ``pull`` ``fetch`` ``push`` ``remote`` ``bundle``
1. [[「ブランチ系」コマンド|git x branch]]
   * ``branch`` ``checkout`` ``tag``
   * ``worktree`` ``archive`` ``describe``
   * ``show-branch`` ``merge`` ``mergetool``
   * ``rebase`` ``cherry-pick``
1. 「インフォ系」コマンド
   * ``log`` ``diff`` ``show`` ``blame`` ``reflog``
   * ``grep`` ``notes``
1. 「パッチ系」コマンド（パッチの作成と適用）
   * ``format-patch`` ``apply`` ``am``
1. ヘルプ表示
   * ``help``
1. 「メンテ系」コマンド
   * ``update-index`` ``submodule`` ``subtree`` ``svn``
   * ``gc`` ``fsck`` ``bisect``


# 備忘

* 競合（コンフリクト）の解消（``git status`` の出力もあわせて）
* マージ後のブランチの削除
* リモートブランチの削除
* エイリアスの設定
* 名前とメールアドレスの設定
* ``git pull --rebase``
  * ``pull`` は ``merge`` を含むから競合が起こり得る。  
    （解消方法は別記事参照）
* ``git log`` のオプション色々。
* ``rebase`` ってそういう意味か！
  * ``rebase`` とは「分岐点を設定しなおす」こと。
  * これまでのコミットは「再作成」される（IDが全部変わる）。
  * FF（ファスト・フォワード）状態に（必然的に）なる。


# 名前とメールアドレスの設定

```shell
$ git config --global user.name  "Hoge Huga"
$ git config --global user.email "hoge@example.com"
```

# エイリアスの設定

```shell
$ git config --global alias.nffmerge "merge --no-ff"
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

# ``git pull --rebase``

* [git pull と git pull –rebase の違いって？図を交えて説明します！ – KRAY Inc.](https://kray.jp/blog/git-pull-rebase/)
* [【git】分かりやすく！mergeは「合流」、rebaseは「付け替え」! - NullNote](http://nullnote.com/web/git/merge_rebase/)


----

```shell
$ git add -A
```

```shell
$ git commit
```

```shell
$ git log
```

```shell
$ git log -1
```

```shell
$ git status
```

* **両方表示される**
  * **コミット前のステージングされた変更**  
    * ``Changes to be committed:`` といって  
      ``modified: xxx`` （変更のあったファイル）  
      ``new file: yyy`` （新規のファイル）という形で表示される。
  * **ステージングされていない変更**  
    * ``Changes not staged for commit`` として「既知のファイルの変更」が、  
      ``Untracked files:`` として「新規のファイル」が それぞれ表示される。
