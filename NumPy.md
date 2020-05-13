* [[ゼロから作る Deep Learning]]
* [[ゼロから作る Deep Learning 2]]

上記書籍を読んだ限りで抑えておくべき知識を整理する。

# Ｎ次元配列

* NumPy には Ｎ次元配列という概念はある。
* が、行列とか、行ベクトル、列ベクトル、Ｎ次元べクトルといった概念は、ないか、
  あってもサブ的な概念ポジションでしかないらしい。

```python
>>> x = np.array([1,2,3])
>>> x.__class__
<class 'numpy.ndarray'>
>>> x.shape  #-- 要素数３の
(3,)
>>> x.ndim   #-- １次元配列
1

>>> x = np.array([[1,2,3]]) #-- [] が２重に増えただけだが・・・
>>> x.__class__
<class 'numpy.ndarray'>
>>> x.shape  #-- 一次要素数１、二次要素数３の・・・
(1, 3)
>>> x.ndim   #-- ２次元配列
2

>>> x = np.array([[[1,2,3]]]) #-- ３重にしてみる
>>> x.__class__
<class 'numpy.ndarray'>
>>> x.shape  #-- 一次要素数１、二次要素数１、三次要素数３の・・・
(1, 1, 3)
>>> x.ndim   #-- ３次元配列
3

>>> W = np.array([[1,2,3],[4,5,6]])
>>> W.__class__
<class 'numpy.ndarray'>
>>> W.shape  #-- 一次要素数２、二次要素数３の・・・
(2, 3)
>>> x.ndim   #-- ２次元配列（-> いわゆる行列）
2
```
