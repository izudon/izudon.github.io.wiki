# 概要

1. HTTP および HTTPS の URI のビルドや分解は、  
   [``URI.parse()``](https://docs.ruby-lang.org/ja/latest/method/URI/s/parse.html)
   を使えば良い。
   ```ruby
   u = URI.parse("http://example.com/search?q=xxx")
   ```
1. Ruby では ``ftp://`` や ``mailto:`` なども URI として 視野に入れて扱っているから、  
   [``URI::Generic``](https://docs.ruby-lang.org/ja/latest/class/URI=3a=3aGeneric.html)
   の下に
   [``URI::HTTP``](https://docs.ruby-lang.org/ja/latest/class/URI=3a=3aHTTP.html)
   など様々なサブクラスがあるが、  
   [``URI.parse()``](https://docs.ruby-lang.org/ja/latest/method/URI/s/parse.html)
   すれば、適切なクラスを自動判断してインスタンスを作ってくれる。
   ```ruby
   require 'uri'
   p uri = URI.parse("http://www.ruby-lang.org/")
   
   # => #<URI::HTTP:0x201002a6 URL:http://www.ruby-lang.org/>
   p uri.scheme    # => "http"
   p uri.host      # => "www.ruby-lang.org"
   p uri.port      # => 80
   p uri.path      # => "/"
   ```
1. [Hash オブジェクト](https://docs.ruby-lang.org/ja/latest/class/Hash.html)
   を クエリ文字列 にしたり、その逆の変換は、  
   　＊　[``URI.decode_www_form``](https://docs.ruby-lang.org/ja/latest/method/URI/s/decode_www_form.html)  
   　＊　[``URI.encode_www_form``](https://docs.ruby-lang.org/ja/latest/method/URI/s/encode_www_form.html)  
   でできる。


# 資料

* [library uri (Ruby 3.2 リファレンスマニュアル)](https://docs.ruby-lang.org/ja/latest/library/uri.html)
