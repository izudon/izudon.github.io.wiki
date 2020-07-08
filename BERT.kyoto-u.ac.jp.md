[BERT日本語Pretrainedモデル - KUROHASHI-MURAWAKI LAB](http://nlp.ist.i.kyoto-u.ac.jp/index.php?BERT%E6%97%A5%E6%9C%AC%E8%AA%9EPretrained%E3%83%A2%E3%83%87%E3%83%AB)

1. [BERT導入手順おさらい個人メモ - Qiita](https://qiita.com/takahashi_yukou/items/b81319b8ef6cee13cb1b)
   * 京大モデルを解凍した中身
   * tokenization.py 中身の書き換え
   * **GOAL:**
     * extract_features.py 特徴量抽出
2. [pytorchでBERTの日本語学習済みモデルを利用する - 文章埋め込み編 - Out-of-the-box](https://yag-ays.github.io/project/pytorch_bert_japanese/)
3. [BERTによる文書分類 | CCT blog](https://blog2.cct-inc.co.jp/blog/machine-learning/bert/)
   * livedoor ニュースコーパスのタイトルと本文をモデルに食わせ  
     内部の適当な層を取り出して embedding とする（独自プログラム）。
   * これにより分類問題を解かせる。
   * SVM（サポートベクトルマシン）よりも正解率が高く出た？
4. [BERTの日本語事前学習済みモデルでテキスト埋め込みをやってみる | Developers.IO](https://dev.classmethod.jp/articles/bert-text-embedding/)
   * 1. の参照先。
   * tokenization.py 中身の書き換え
   * **GOAL:**
     * extract_features.py 特徴量抽出。
     * [Embedding projector](http://projector.tensorflow.org/) による次元削減＆可視化。
     * 意味的に近い文章が近い位置にあることを確認。
