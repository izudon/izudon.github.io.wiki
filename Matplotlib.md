# 出力をファイルに保存する

* 仮想サーバなどで Matplotlib を動かしていて画面には出せない場合などに。
* ホストマシンで X を動かせばいいじゃないかという議論はおいておく。

## 解

ズバリ `plt.show()` する前に `plt.savefig('<filename>')`

* そののち `plt.show()` すると、ファイルに出力される。
* 出力されたファイルはホストマシンからブラウザで確認する（僕の場合）。  
    `$ python3 -m http.server 8888 &`
* ファイル形式は png, svg, pdf などから選択できる。  
  出力指定したファイル名の拡張子から自動判別している。  
  解像度などをオプションで指定できる。

![](https://izudon.github.io/images/b.svg)

```python
plt.plot(y)
plt.savefig('out_graph.png', dpi=300, orientation='portrait', transparent=False, pad_inches=0.0)
plt.savefig('out_graph2.pdf', orientation='portrait', transparent=False, bbox_inches=None, frameon=None)
plt.show()
```

# 参考

* [matplotlibで作成したプロットを画像ファイルに保存する方法 - Qiita](https://qiita.com/koichifukushima/items/e63e642431db92178188)
* [python グラフプロットとファイル保存 - Qiita](https://qiita.com/taiko1/items/85dec473dcfe75cd1a07)