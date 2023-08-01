* [[MySQL Backup]]
* [[MySQL Replication]]

# System

* [データベースの一覧]()
  ```
  SHOW DATABASES ;
  ```
* [データベースの一覧]()
  ```
  SELECT host, db, user FROM mysql.db ;
  ```
* [ユーザの一覧](https://www.dbonline.jp/mariadb/user/index2.html)
  ```
  SELECT host, user FROM mysql.user ;
  ```

# DDL

* [ユーザーの作成](https://www.dbonline.jp/mysql/user/index1.html)
  （ユーザ名は ``'username'@'hostname'`` 形式）
  ```
  CREATE USER user IDENTIFIED BY 'auth_string' ;
  ```
  パスワード方式を明示：
  ```
  CREATE USER user IDENTIFIED WITH MYSQL_NATIVE_PASSWORD BY 'auth_string' ;
  ```
* [データベースの作成](https://www.dbonline.jp/mysql/database/index1.html)
  ```
  CREATE DATABASE dbname ;
  ```
* [アクセス権の設定](https://www.dbonline.jp/mysql/user/index6.html)
  ```
  GRANT ALL ON dbname.* TO username ;
  ```