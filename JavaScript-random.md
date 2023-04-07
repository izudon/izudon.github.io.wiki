# 概要

* [``Math.random()``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Math/random)
  （ ``0`` から ``1`` までの適当な値を浮動小数点数で返す ） が有名。
* [``crypto.getRandomValues()``](https://developer.mozilla.org/ja/docs/Web/API/Crypto/getRandomValues)
  という方法がある。  
  * これは、引数に指定された
    [``TypedArray``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/TypedArray)
    を、ランダムなビットで埋める。
    ```javascript
    const ary = new Uint32Array(4);
    crypto.getRandomValues(ary).join("-");
    //=> '3881914314-1197039356-218537310-172348544' など。
    ```
  * [``.toString()``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/TypedArray/toString)
    すると各要素を10進数表記したものを ``.join(",")`` したものが返される。  
    [``btoa()``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Math/random)
    しても
    [``.toString()``](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/TypedArray/toString)
    したものを Base64 エンコーディングしたものが返る。  
    バッファそれ自体を連続ビットと見て Base64 なり 16進表記 なりするには、  
    各要素を逐次的に 16進変換 したものを連結する以外にはないらしい。
    ```javascript
    let str = btoa(ary);
    //=> 'Mzg4MTkxNDMxNCwxMTk3MDM5MzU2LDIxODUzNzMxMCwxNzIzNDg1NDQ='
    atob(str);
    //=> '3881914314-1197039356-218537310-172348544'
    ["",...ary].reduce((a,b)=>a+b.toString(16));
    //=> 'e7614fca47595efcd069d5ea45d480'
    ["",...ary].reduce((a,b)=>a+("00000000"+b.toString(16)).substr(-8));
    //=> 'e7614fca47595efc0d069d5e0a45d480'
    ```