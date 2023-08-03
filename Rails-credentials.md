# 概要

* Rails 5.2 より、ファイルツリー内に機密情報を保持しておける機能が加わった。
* ```shell
  $ EDITOR=vi rails credentials:edit
  ```
  ``.gitignore`` された ``config/master.key`` によって 暗号化された  
  ``config/credentials.yml.enc`` に、機密内容を保存しておける。
* 保存した値は、``Rails.application.credentials.some_key_name`` として、  
  キーを指定してソースコード内のどこででも利用できる。



# 資料

* [Rails セキュリティガイド - 10 利用環境のセキュリティ - Railsガイド](https://railsguides.jp/security.html#%E5%88%A9%E7%94%A8%E7%92%B0%E5%A2%83%E3%81%AE%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3)
* [Rails5.2から追加された credentials.yml.enc のキホン - Qiita](https://qiita.com/NaokiIshimura/items/2a179f2ab910992c4d39)
