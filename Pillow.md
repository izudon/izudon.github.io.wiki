# Pillow とは・・・

* Python で 画像（png や jpeg など）を扱うためのライブラリ。
* Python 2 までは PIL（Python Image Library）が使えたが  
  Python 3 以降含まれなくなったのでこれができたという。  
  使い勝手は PIL とあまり変わらない（らしい）。

## インストール

pip でインストールする。

```console
$ pip install pillow
```

* pip について詳しく知らないけどこの通りやったらできた。
* また勉強しよう。あとで。

## 使い方

* ライブラリのロード
  * `from PIL import Image` -- これでよい。
* 画像を開く
  * `img = Image.open('sample.png')`
* 画像を保存
  * `img.save('newfile.png')`
* その他、画像の縦横のピクセル数などを取得したり、  
  画像の各ピクセルにアクセスしたりするメソッドあり。  
  流石は数値計算の python 。

# 参考

* [ライブラリ：PIL - Life with Python](https://www.lifewithpython.com/2013/09/pil.html)

