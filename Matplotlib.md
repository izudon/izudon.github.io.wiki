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