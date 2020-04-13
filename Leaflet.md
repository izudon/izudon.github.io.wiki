[Leaflet - a JavaScript library for interactive maps](https://leafletjs.com/)

![Leaflet 画面サンプル](https://leafletjs.com/examples/quick-start/thumbnail.png)


# Leaflet とは・・・

* Google Maps のようなラスタタイル形式の地図画像データを用いたウェブ地図を実現する JavaScript ライブラリ。
* マーカ、ポイント（点）、ポリライン（線）、サークル、ポリゴン（面）などをオーバレイさせることが可能。  
  これらの元ネタを GeoJSON で用意しておくことも可能。
  * ただし、外部ファイルの読込機能は Leaflet 内部にはないので、低レベル入出力を叩くか、jQuery や D3 などの
    別途 JavaScript ライブラリを併用することになる。お勧めは後者。
* イメージ（PNG や SVG）、ビデオ（気象衛星からの雲の画像とか）などもオーバレイできる。
* オーバレイした上記のものには、ポップアップ（吹き出し）やツールチップなどを仕込むことができる。  
  マップ自体に吹き出しを仕込むこともできる。