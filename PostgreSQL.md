# DB への接続権限

## OSのユーザ `postgres`

* PostgreSQL は、インストールすると、  
  `postgres` というユーザが自動で作られる（Linuxの場合）。
* ユーザ `postgres` は、いわば DB 限定のスーパーユーザで、  
  以下のコマンドなどを実行する権限がある。
   * `pg_dump` : バックアップコマンド
   * `psql` : SQL 実行の対話的シェル / リストアにも使う。
   * `createuser` : DBのユーザ（ロール）を作成するコマンド。
* ちなみに、DBにもユーザ `postgres` は作成されている（スーパーユーザである）。

## DBの `USER`

* ロールとかいう意味でのユーザは（OSにではなく） DB 内部に記録されている。
* 作成するには以下の方法がある。
   1. `psql` を起動して SQL ライクな文言を叩く。 　
      ```SQL
      psql> CREATE USER <user_name> PASSWORD '<password>'
      ```
   2. `createuser` コマンドを OS で打って作成する。  
      `-P` オプションをつければパスワードがコマンドに残らない。  
      ```sh
      $ createuser -P <user_name>
      新しい􏰂ロール􏰀のためのパスワード:
      もう一度入力してください:
      ```
* 確認するには `psql` から `¥du` と叩く。
* パスワードの変更は `psql` から `ALTER USER` コマンドを実行する。
  ```SQL
  psql> ALTER USER <user_name> PASSWORD '<new_password>'`
  ```

## 設定ファイル `pg_hba.conf`

* `pg_hba.conf` は、より詳細に接続権限を定義するファイルである。
   * 接続方法 `TYPE`（OSのユーザとしてか、TCP/IP 越しか、など）
   * DB名 `DATABASE`（データベース名の指定）
   * ユーザ名 `USER`（接続するユーザの指定）
   * 接続元 `ADDRESS`（IPアドレスなどを範囲などで指定）
   * 認証方法 `METHOD`（接続拒否か、パスワードなしか、LDAPか、等）
* という形式で指定できる。


# バックアップとリストア

## バックアップ

```sh
$ pg_dump <DB_name> > backup.sql
```

* ユーザ postgres に su しておくこと。

## リストア

```sh
$ psql <DB_name> < backup.sql
```

* バックアップは、リストア用の SQL コマンド列として出力されているため、  
  単に `psql` にそれを読み込ませれば足りるようになっている。


# 参考

* [Redmineのバックアップとリストア - Redmineガイド](http://guide.redmine.jp/RedmineBackupRestore/)
* [オープンソースデータベース標準教科書](https://oss-db.jp/ossdbtext)
