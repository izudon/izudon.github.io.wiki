# 概要

* Ruby で HTTP(S) でネットから何か拾ってくるための書き方は、  
  単に **接続する** までと **リクエストなどのデータを投げる** こととの、  
  **２段構え** になっている。
* ワンライナーで GET したり POST したりしたように見せかける書き方はあるが、  
  BASIC 認証が必要になるなどしたときには、元の考え方に引き戻される。


# 資料

* [library net/http (Ruby 3.2 リファレンスマニュアル)](https://docs.ruby-lang.org/ja/latest/library/net=2fhttp.html)
