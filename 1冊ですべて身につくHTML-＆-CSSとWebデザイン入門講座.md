[![1冊ですべて身につくHTML ＆ CSSとWebデザイン入門講座](https://images-na.ssl-images-amazon.com/images/P/B07PS1ZJN6.09._PC__.jpg)](https://amazon.jp/dp/B07PS1ZJN6)

そうですこの本を読んで、20年前の古いウェブ知識から更新しなければならない部分を抜書きしていこうと思う。

* IDを使ってページ内リンクを作成できる（p.151）
  ```html
  <div id="section01"></div> <- <a href="#section01">section01</a> -- こういうのが可能。
  ```
* 箇条書きの番号に平仮名やカタカナのアイウやイロハ、漢数字などが使える（p.144）
  ```html
  <ul style="list-style-type: katakana-iroha"></ul>
  ```
* `line-height` 単位指定なしで「行高の何倍」の意味に解釈される（p.135）
  ```html
  <p style="line-height: 1.2"></p> -- 行高の1.2倍が行送り。
  ```
* `background-size: cover` で「幅一杯」、`contain` で「高さ一杯」になる（pp.124-125）
