# 概要

* [``Math.random()``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Math/random)
  （ ``0`` から ``1`` までの適当な値を浮動小数点数で返す ） が有名。
* [``crypto.getRandomValues()``](https://developer.mozilla.org/ja/docs/Web/API/Crypto/getRandomValues)
  という方法がある。  
  * これは、引数に指定された
    [``TypedArray``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/TypedArray)
    を、ランダムなビットで埋める。
  * [``.toString()``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/TypedArray/toString)
    すると各要素を10進数表記したものを ``.join(",")`` したものが返される。  
    [``btoa()``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Math/random)
    しても
    [``.toString()``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/TypedArray/toString)
    したものを Base64 エンコーディングしたものが返る。  
    バッファそれ自体を連続ビットと見て Base64 なり 16進表記 なりする方法は自分にはまだわからない。