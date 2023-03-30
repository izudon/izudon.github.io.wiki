# 概要

* クエリ文字列 <-> [Hash オブジェクト](https://docs.ruby-lang.org/ja/latest/class/Hash.html) 間の変換は、  
  [URI モジュール](https://docs.ruby-lang.org/ja/latest/class/URI.html) でできる。
* HTTP および HTTPS の URI のビルドや分解は、  
  [URI::HTTP クラス](https://docs.ruby-lang.org/ja/latest/class/URI=3a=3aHTTP.html)
  によって可能となる。

----
* [URI::HTTPS クラス](https://docs.ruby-lang.org/ja/latest/class/URI=3a=3aHTTPS.html)
  はその子クラスであるから、  
  「同様に扱えるもの」と思っておいて良い。
* Ruby では、``ftp://`` や ``mailto:`` も URI として視野に入れて扱っているから、  
  カバーする範囲がかなり広くなり、理解に必要なレベルも抽象度も高くなってる。
