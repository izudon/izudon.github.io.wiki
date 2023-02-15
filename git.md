# コマンド総覧

1. [[「設定・初期化系」コマンド|git x init]]
   * ``config`` ``init`` ``clone``
1. 「ローカル系」コマンド
   * ``commit`` ``add`` ``rm`` ``mv`` ``status``
   * ``reset`` ``revert`` ``clean``
1. [[「リモート・ブランチ系」コマンド|git x branch]]
   * ``pull`` ``fetch`` ``push`` ``remote`` ``bundle``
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
