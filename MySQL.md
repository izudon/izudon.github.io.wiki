
* [ユーザーの作成](https://www.dbonline.jp/mysql/user/index1.html)
  （ユーザ名は ```'username'@'hostname'``` 形式）
  ```
  CREATE USER user IDENTIFIED BY 'auth_string'
  ```
* [データベースの作成](https://www.dbonline.jp/mysql/database/index1.html)
  ```
  CREATE DATABASE dbname
  ```
* [アクセス権の設定](https://www.dbonline.jp/mysql/user/index6.html)
  ```
  GRANT ALL ON dbname.* TO username
  ```