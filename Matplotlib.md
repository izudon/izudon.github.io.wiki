# 基本的な使い方

* [[ゼロから作る Deep Learning]] の [練習用コード](https://github.com/oreilly-japan/deep-learning-from-scratch) から理解できる範囲のことをまとめてみた。


## 2Dプロット

基本の流れ：

1. x に配列、y に対応する値の配列を格納（y は複数種類でも良い）
1. plot 命令（同時に、ラインスタイル（実線・破線等）、ラベルなどの指定）
1. 軸、軸ラベル、標題、凡例などの指定
1. 描画（画面またはファイルへの出力）

```python
# coding: utf-8
import numpy as np
import matplotlib.pyplot as plt

# データの作成
x = np.arange(0, 6, 0.1) # 0から6まで0.1刻みで生成
y1 = np.sin(x)
y2 = np.cos(x)

# グラフの描画
plt.plot(x, y1, label="sin") # label -> 凡例などで拾われる
plt.plot(x, y2, linestyle = "--", label="cos") # 破線
plt.xlabel("x") # x軸のラベル
plt.ylabel("y") # y軸のラベル
plt.ylim( -1.1, 1.1 ) # y軸の描画範囲
plt.title('sin & cos') # 標題
plt.legend() # 凡例
plt.show()
```


## 3D描画

* [matplotlibで3Dグラフを描画する - white wheelsのメモ](https://white-wheels.hatenadiary.org/entry/20100327/p3) が参考になる。
* てかこんな大事なこと [コードの隅](https://github.com/oreilly-japan/deep-learning-from-scratch/blob/master/ch04/gradient_2d.py) なんかにさらっと書かんでくれ。


## 2Dベクトル描画

* [これ](https://github.com/oreilly-japan/deep-learning-from-scratch/blob/master/ch04/gradient_2d.py) よく読む。



# 出力をファイルに保存する

* 仮想サーバなどで Matplotlib を動かしていて画面には出せない場合などに。
* ホストマシンで X を動かせばいいじゃないかという議論はおいておく。

## 解

* ズバリ `plt.show()` のかわりに `plt.savefig('<filename>')` を呼び出す。
* ただし `matplotlib.pylab` を `import` する前段で `matplotlib.use('Agg')` しておく。
  * なんでもこれは「バックエンドの指定」をしているらしく、  
    バックエンドの指定は `matplotlib.pylab` が `import` される前にやらないと  
    後だと既に指定されてしまっているとのことだ（エラーメッセージによれば）。

```python
import numpy as np
import matplotlib
matplotlib.use('Agg')  #-- これ
import matplotlib.pylab as plt
   :
   :
plt.plot( x, y )
plt.ylim( -0.1, 1.1 )
plt.savefig( 'a.svg' ) #-- ここでファイルに吐かれる
```

* 出力されたファイルはホストマシンからブラウザで確認する（僕の場合）。  
    `$ python3 -m http.server 8888 &`
* ファイル形式は png, svg, pdf などから選択できる。  
  出力指定したファイル名の拡張子から自動判別している。  
  解像度などをオプションで指定できる。
  * -> [matplotlib.pyplot.savefig — Matplotlib 3.1.2 documentation](https://matplotlib.org/3.1.1/api/_as_gen/matplotlib.pyplot.savefig.html) 公式Doc

![](https://izudon.github.io/assets/images/deep-learning-from-scratch/b.svg)

```python
plt.plot(y)
plt.savefig('out_graph.png', dpi=300, orientation='portrait', transparent=False, pad_inches=0.0)
plt.savefig('out_graph2.pdf', orientation='portrait', transparent=False, bbox_inches=None, frameon=None)
plt.show()
```

# 参考

* [matplotlibで作成したプロットを画像ファイルに保存する方法 - Qiita](https://qiita.com/koichifukushima/items/e63e642431db92178188)
* [python グラフプロットとファイル保存 - Qiita](https://qiita.com/taiko1/items/85dec473dcfe75cd1a07)