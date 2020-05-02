# 基本的な使い方

* [[ゼロから作る Deep Learning]] の [練習用コード](https://github.com/oreilly-japan/deep-learning-from-scratch) から理解できる範囲のことをまとめてみた。


## 2D描画

基本の流れ：

1. x（定義域）に配列、y に「取った値」の配列を格納（y は複数種類でも良い）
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

![](https://izudon.github.io/assets/images/deep-learning-from-scratch/b.svg)


## 3D描画

* [matplotlibで3Dグラフを描画する - white wheelsのメモ](https://white-wheels.hatenadiary.org/entry/20100327/p3) が参考になる。
* てかこんな大事なこと [コードの隅](https://github.com/oreilly-japan/deep-learning-from-scratch/blob/master/ch04/gradient_2d.py) なんかにさらっと書かんでくれ。

1. x と y（定義域）を配列で用意する。
   ```python
   x = np.arange(-3, 3, 0.25)
   y = np.arange(-3, 3, 0.25)
   ```
1. 定義域配列を行列に変換する。  
   x を 行ベクトルとみて縦方向に y の要素数分並べた（だけの）行列 X と  
   y を 列ベクトルとみて横方向に x の要素数分並べた（だけの）行列 Y 。  
   NumPy はベクトル演算を基本「要素毎」に処理するので、    
   定義域の (x, y) を全種類用意できるよう縦横に展開する。
   ```python
   X, Y = np.meshgrid(x, y)
   ```
1. 取った値を格納する。２次元配列である。
   ```python
   Z = np.sin(X)+ np.cos(Y)
   ```
1. あとはプロット。
   ```python
   fig = plt.figure()
   ax = Axes3D(fig)
   ax.plot_wireframe(X,Y,Z)
   ```

```python
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.pyplot as plt
import numpy as np

x = np.arange(-3, 3, 0.25)
y = np.arange(-3, 3, 0.25)
X, Y = np.meshgrid(x, y)
Z = np.sin(X)+ np.cos(Y)

fig = plt.figure()
ax = Axes3D(fig)
ax.plot_wireframe(X,Y,Z) #<---ここでplot

plt.show()
```

![](https://izudon.github.io/assets/images/deep-learning-from-scratch/plot3d.svg)


## 2Dベクトル描画

* [これ](https://github.com/oreilly-japan/deep-learning-from-scratch/blob/master/ch04/gradient_2d.py) よく読む。
* [`plt.quiver(X,Y,U,V,**kw)`](https://matplotlib.org/3.1.0/api/_as_gen/matplotlib.pyplot.quiver.html)
  がベクトル場を描画する関数。

```python
x0 = np.arange(-2, 2.5, 0.25)
x1 = np.arange(-2, 2.5, 0.25)
X, Y = np.meshgrid(x0, x1)

X = X.flatten()
Y = Y.flatten()

grad = numerical_gradient(function_2, np.array([X, Y]).T).T

plt.figure()
plt.quiver(X, Y, -grad[0], -grad[1], angles="xy", color="#666666")
plt.xlim([-2, 2])
plt.ylim([-2, 2])
plt.xlabel('x0')
plt.ylabel('x1')
plt.grid()
plt.draw()
plt.show()
```

![](https://izudon.github.io/assets/images/deep-learning-from-scratch/plot2dvector.svg)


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