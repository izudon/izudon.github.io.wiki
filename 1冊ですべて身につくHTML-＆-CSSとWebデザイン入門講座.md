[![1冊ですべて身につくHTML ＆ CSSとWebデザイン入門講座](https://images-na.ssl-images-amazon.com/images/P/B07PS1ZJN6.09._PC__.jpg)](https://amazon.jp/dp/B07PS1ZJN6)

そうですこの本を読んで、20年前の古いウェブ知識から更新しなければならない部分を抜書きしていこうと思う。

# レイアウトの新知識

## "Flexbox"

```html
.container{
    display: flex;
    justify-content: space-between;
}
```

## "CSS グリッド"

## 絶対位置指定

* 親要素
  ```html
  .parent{
      position: relative;  /* 前フリとして相対位置を指定 */
  }
  ```
* 子要素
  ```html
  .child {
      position: absolute;  /* 絶対位置 */
      top: 0;
      left: 5px;  /* 親要素からの相対位置 */
  }
  ```
  * 後続の子要素は当該要素がまるで存在しないかのようにレイアウトされる。  
    ＝ 絶対位置指定すると周囲から「浮く」。

# 豆知識

## 背景指定

* `background-size: cover` で「幅一杯」、  
  `background-size: contain` で「高さ一杯」に引き延ばされる（pp.124-125）
* `background-position: top center` で範囲上部中央位置からになり、  
  `background-position: 30px 80px` で +30+80 位置からになる（pp.126-127）
* 背景画像に色を重ねられる（乗算、スクリーン、オーバレイなど方式指定できる）  
  ```html
  background-color: #0bd ;
  background-blend-mode: overlay ;
  ```
* 背景色を（線形または円形）グラデーションにできる。
  ```html
  background-image: linear-gradient(#c9ffbf, #ffafbd);
  ```
* 背景色をグラデーションにして背景画像に重ねられる。
  ```html
  background-image: url(../images/main-bg.jpg), linear-gradiend(#c9ffbf, #ffafbd);
  background-blend-mode: luminosity;
  ```


## ブロック要素

* `<div>` 以外にも様々なブロック要素のタグがある（pp.83-85）
  * `<header>` - ヘッダ部
  * `<nav>` - ナビゲーションメニュー
  * `<section>` - まとまり
  * `<main>` - メインコンテンツ
  * `<aside>` - サイドメニュー
  * `<footer>` - フッタ部
  * `<div>` - 特に意味を付与しない「まとまり」
* `border-radius:` で角丸にできる。
  * `border-radius: 5px` ４隅に５ピクセルの角丸。
  * `border-radius: 50%` 円形のブロックになる。


## リセットCSS

* [filipelinhares/ress: 🚿 A modern CSS reset](https://github.com/filipelinhares/ress) - [unpkg.com](https://unpkg.com/ress/dist/ress.min.css)
* [Eric meyer's Reset CSS](https://meyerweb.com/eric/tools/css/reset/)
* [Normalize.css by Necolas](https://necolas.github.io/normalize.css/)

ブラウザ毎に異なるデフォルトのCSSを一旦リセットするためのCSS。  
全部リセットするものや基本的な設定は残すものなど様々な種類がある。


## その他

* 色を半透明指定にできる（p.210）
  ```html
  border-top: 1px, rgba(255,255,255,.5) solod;
  ```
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
