# バックアップ

```shell
$ mysqldump --single-transaction -u DBユーザ名 -p DB名 > 出力先ファイル名
```

# リストア

```shell
$ mysql -u ユーザー名 -p データベース名 dumpファイル名
```
