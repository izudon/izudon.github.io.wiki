# 1. ``map.triggerRepaint()``

* [Class: Map - MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/API/classes/maplibregl.Map/#triggerrepaint)
* [Add an animated icon to the map - MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/examples/add-image-animated/)
* [Interface: CustomLayerInterface - MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/API/interfaces/maplibregl.CustomLayerInterface/)

# 2. ``requestAnimationFrame()``

## Method

* [``requestAnimationFrame()``](https://developer.mozilla.org/ja/docs/Web/API/window/requestAnimationFrame)  
  ``animation = requestAnimationFrame(animateFunction)``
  * アニメーション関数 ``animateFunction`` を引数に取り、アニメーションを開始する。
    * アニメーション関数 ``animateFunction`` は、  
      第一引数に [ミリ秒単位の時刻](https://developer.mozilla.org/ja/docs/Web/API/DOMHighResTimeStamp)
      ``timestamp`` を取れる。  
    * アニメーション関数ではこの値を使って、いずれかの ``Souce`` 内に、描画すべきデータを作る。  
      いずれかの ``Layer`` がその ``Source`` を参照していれば、描画には適宜自動で反映されるため、  
      結果的にアニメーションが実現する。
    * 現在の [ミリ秒単位の時刻](https://developer.mozilla.org/ja/docs/Web/API/DOMHighResTimeStamp) は
      [``performace.now()``](https://developer.mozilla.org/ja/docs/Web/API/Performance/now) などで取ることができる。  
      スタートボタンを押した時点からの経過時間により描画をしたい場合などはこれを用いる。
  * 戻り値 ``animation`` は、アニメーションをキャンセルするときなどに用いる。
* [``cancelAnimationFrame()``](https://developer.mozilla.org/ja/docs/Web/API/Window/cancelAnimationFrame)  
  ``cancelAnimationFrame(animation)``
  * ``requestAnimationFrame()`` の戻り値を引数に取り、当該アニメーションを止める。


## Examples

* [Animate a line - MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/examples/animate-a-line/)
* [Animate a point - MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/examples/animate-point-along-line/)
* [Animate a point along a route - MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/examples/animate-point-along-route/)
* [Animate a marker - MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/examples/animate-marker/)
* [Animate map camera around a point - MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/examples/animate-camera-around-point/)
