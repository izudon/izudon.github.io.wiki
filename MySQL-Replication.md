# 結論

1. GTIDモードにする（ほぼメリットしかないため）
1. バイナリログは必須（更新系ログがここに保存されてレプリカに転送されるため）
1. レプリケーション用ユーザの認証方式に用心（パスワード使用の簡易式はデフォルトではない）

## １．``/etc/mysql/mysql.conf.d/mysqld.conf``

### ソース側
```
##### Getting Binary Logs 2023.01.26
server-id               = 1
log_bin                 = /var/log/mysql/mysql-bin.log
binlog_expire_logs_seconds      = 2592000
max_binlog_size   = 100M
# binlog_do_db          = include_database_name
# binlog_ignore_db      = include_database_name

##### GTID mode 2023.01.26
gtid-mode=on
enforce-gtid-consistency=on
log-slave-updates
```

### レプリカ側
```
##### Getting Binary Logs 2023.01.26
server-id               = 2
log_bin                 = /var/log/mysql/mysql-bin.log
binlog_expire_logs_seconds      = 2592000
max_binlog_size   = 100M
# binlog_do_db          = include_database_name
# binlog_ignore_db      = include_database_name

##### This is Replica 2023.01.26
read_only
relay_log_recovery = ON  # 予期せぬ停止などでリレーログが破損していたら捨てる

##### GTID mode 2023.01.26
gtid-mode=on
enforce-gtid-consistency=on
log-slave-updates
```
* そして再起動 ``ststemctl restart mysql``


## ２．レプリケーション用のユーザの作成

1. 認証方式を簡易なパスワード方式とする。  
   （代わりに内部ネットワーク側からしかつなげないようにして安全を担保）
   ```
   mysql> CREATE USER 'repl'@'192.168.1.0/24' IDENTIFIED WITH auth_plugin BY 'P@ssw0rd' ;
   ```
1. そして レプリケーション権限 を 付与。
   ```
   mysql> GRANT REPLICATION SLAVE ON *.* to 'repl'@'192.168.1.0/24' ;
   ```


## ３．ソース（参照）先の指定

### 短い場合
```
mysql> CHANGE REPLICATION SOURCE TO
-> SOURCE_HOST='192.168.1.2',
-> SOURCE_USER='repl',
-> SOURCE_PASSWORD='P@ssw0rd',
-> SOURCE_AUTO_POSITION=1;
```

* ポートがデフォルトでない場合は ``SOURCE_PORT``
* GTID 有効にしていない場合は ``SOURCE_LOG_FILE`` ``SOURCE_LOG_POS`` などが加わる。
* [MySQL :: CHANGE REPLICATION SOURCE TO ステートメント](https://dev.mysql.com/doc/refman/8.0/ja/change-replication-source-to.html)

## ４．レプリケーション開始コマンド

```
mysql> START REPLICA;
```
* [MySQL :: START REPLICA ステートメント](https://dev.mysql.com/doc/refman/8.0/ja/start-replica.html)


## ５．レプリケーション状況確認

```
mysql> SHOW SLAVE STATUS\G
*************************** 1. row ***************************
               Slave_IO_State: Waiting for source to send event
                  Master_Host: db1
                  Master_User: repl
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: binlog.000006
          Read_Master_Log_Pos: 1444
               Relay_Log_File: 74ee0d826a91-relay-bin.000002
                Relay_Log_Pos: 1609
        Relay_Master_Log_File: binlog.000006
                :
 ```

# ソース ＜－＞ レプリカ

* **レプリカ** を **ソース** に
  1. ``mysql> STOP REPLICA ;``
  1. ``mysqld.conf`` から ``read_only`` あたりを外して、再起動。
* **ソース** を **レプリカ** に
  1. ``mysqld.conf`` に ``read_only`` あたりを足して、再起動。
  1. ``mysql> START REPLICA ;``  
     （ ``CHANGE REPLICATION SOURCE TO`` の設定はなされている前提 ）
* [MySQL :: STOP REPLICA ステートメント](https://dev.mysql.com/doc/refman/8.0/ja/stop-replica.html)

# 資料

## [MySQL 公式資料](https://www.mysql.com/jp/news-and-events/seminar/downloads.html)

* 2022.07
  * 〇 [MySQL 8.0 入門セミナー ～MySQL レプリケーション基礎～](https://www.mysql.com/jp/why-mysql/presentations/mysql-80-for-beginners-replication-2022-doc-jp/)
  * ＊ [MySQL 8.0 入門セミナー ～MySQL InnoDB ReplicaSet～](https://www.mysql.com/jp/why-mysql/presentations/mysql-80-for-beginners-replication-202207-doc-jp/)
* 2020.07
  * ＊ [MySQL 8.0 入門 ～レプリケーション編(3) MySQL InnoDB Cluster～](https://www.mysql.com/jp/why-mysql/presentations/mysql-80-for-beginners-replication-3-innodb-cluster-doc-jp)
  * ＊ [MySQL 8.0 入門 ～レプリケーション編(2) MySQL InnoDB ReplicaSet～](https://www.mysql.com/jp/why-mysql/presentations/mysql-80-for-beginners-replication-2-replicaset-doc-jp)
  * 〇 [MySQL 8.0 入門 ～レプリケーション編(1) 基礎～](https://www.mysql.com/jp/why-mysql/presentations/mysql-80-for-beginners-replication-1-basic-doc-jp)
* 2020.06
  * [MySQL8.0 入門 ～アーキテクチャ基礎編～](https://www.mysql.com/jp/why-mysql/presentations/mysql-80-for-beginners-architecture-doc-jp)
  * [MySQL8.0 入門 ～インストール編 for Linux～](https://www.mysql.com/jp/why-mysql/presentations/mysql-80-for-beginners-install-linux-doc-jp)
* 2019.07
  * 〇 [MySQL 8.0 入門（レプリケーション編）](https://www.mysql.com/jp/why-mysql/presentations/mysql-80-for-beginners-replication-doc-jp)


## ブログ等

* [【MySQL】リードレプリカのDB環境構築体験](https://zenn.dev/rsk_for_dev/articles/3c30597bd040ce)
  * 実録！って感じの。``log-bin`` も ``gtid-mode=on`` を書かなくてもいいの？って感じで。
* [MySQL入門 レプリケーション編 - Qiita](https://qiita.com/Tocyuki/items/c224cef57493f536a941)
  * 上記資料の丸写しだと思われるもののウェブで読めて幸せ。

### ``caching_sha2_password``

* これでわかる人いたら神。
  *  > MySQL 8.0 から、データベースユーザーのデフォルト認証方式が ``caching_sha2_password`` に変更されています  
     > 本資料では、レプリケーションの設定方法に焦点を当てるために、便宜上MySQL 5.7までの認証方式を 使用している前提で解説しています
     > 
     > * ``default_authentication_plugin = mysql_native_password`` を設定している状態を想定
* 翻訳
  * MySQL のユーザ認証は認証方式ごとに「プラグイン」がありそれを使用している。
  * デフォルトでどのプラグイン＝認証方式を使用するのかを設定する設定項目が、  
    ``default_authentication_plugin`` である。
  * MySQL 5.7 までのデフォルト値は ``mysql_native_password`` すなわち、  
    「生のパスワード認証」だった。
  * MySQL 8.0 からは ``caching_sha2_password`` すなわち、  
    「SHA2 ハッシュ値をキャッシュする方式（と思われる）」に変わった。
  * レプリケーション接続用のユーザを作成する際、新方式だと、  
    設定上若干面倒なことをしなければならないので・・・。  
  * 資料では旧方式を前提に解説している（［ツッコミ］ひど！ ）。
* [MySQL8.0で新たに追加されているレプリケーション接続オプション – スマートスタイル技術ブログ](https://blog.s-style.co.jp/2020/03/5861/)
  * 対応策としては次の２つになると。
    1. レプリケーション用ユーザーの認証プラグインを ``mysql_native_password`` にする。
    1. レプリケーション用ユーザーの認証プラグインを ``caching_sha2_password`` のままとし、  
       「安全な接続」または「RSAベースのパスワード交換」で接続する。
  * 後者のやり方は上記リンク参照。前者のやり方は下記参照。

#### 認証プラグインを変更する

```
ALTER USER user IDENTIFIED WITH auth_plugin BY 'password'
```
この ``auth_plugin`` に ``mysql_native_password`` を指定する。  
（ ``CREATE USER`` 時にも同様に指定できる ）

* [MySQL | 認証プラグインを指定してユーザーを作成する](https://www.javadrive.jp/mysql/user/index9.html#section3)

### 準同期メイン

* [第34回：MySQLレプリケーション方式（非同期・準同期）の仕組みと設定方法 - 株式会社システムエグゼ](https://www.system-exe.co.jp/dbexpert34/)
* [第66回　MySQL準同期レプリケーションについて | gihyo.jp](https://gihyo.jp/dev/serial/01/mysql-road-construction-news/0066)

### GTID メイン（記事が古い）

* 2012.04.22 [MySQL 5.6.5の新機能GTIDを試してみる | b.l0g.jp](https://b.l0g.jp/mysql/mysql565-gtid/)
* 2014.12.15 [漢(オトコ)のコンピュータ道: MySQLレプリケーションの運用が劇的変化！！GTIDについて仕組みから理解する](http://nippondanji.blogspot.com/2014/12/mysqlgtid.html)

