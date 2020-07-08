* [BERT日本語Pretrainedモデル - KUROHASHI-MURAWAKI LAB](http://nlp.ist.i.kyoto-u.ac.jp/index.php?BERT%E6%97%A5%E6%9C%AC%E8%AA%9EPretrained%E3%83%A2%E3%83%87%E3%83%AB)

----

解かせている問題の種類は以下の３つ

  1. マスク予測（Masked Language Model を解かせる）
  1. 文章分散表現の取得（文章埋め込み）（モデルの中を除きレイヤのパラメタを取得）
  1. 文書分類
     * run_classifier.py を利用
     * 分散表現を SVM（サポートベクトルマシン）に与え回帰分析

ファインチューニング

  * `5.` さんだけが実施（同梱プログラムを利用）

環境

  * 完全ローカル
  * Docker
  * Google Colaboratory

----

1. [BERT導入手順おさらい個人メモ - Qiita](https://qiita.com/takahashi_yukou/items/b81319b8ef6cee13cb1b)
   * 京大モデルを解凍した中身
   * tokenization.py 中身の書き換え
   * **GOAL:**
     * extract_features.py 特徴量抽出
2. [pytorchでBERTの日本語学習済みモデルを利用する - 文章埋め込み編 - Out-of-the-box](https://yag-ays.github.io/project/pytorch_bert_japanese/)
   * **GOAL:**
     * 文章埋め込み（文章の分散表現）の取得。
       * モデルの中身を覗いて最終層の一つ手前の重みを取り出す。
       * ソースコードは独自に書く。
   * BertWithJumanModel というクラスを[独自に作成](https://github.com/yagays/pytorch_bert_japanese)。
     1. JUMAN++ によるトークナイズ（形態素分割）
     1. モデルへの入力（引数で京大モデルを指定する）
     1. 分散表現の取得（モデルの中を覗きレイヤを取得する）
   * `3.` の参考先はおそらくこれ。
3. [BERTによる文書分類 | CCT blog](https://blog2.cct-inc.co.jp/blog/machine-learning/bert/)
   * **GOAL**
     * livedoor ニュースコーパスで文書分類のテスト。
     * 従来アルゴリズム（SVM: サポートベクトルマシン）と比較して  
       精度は高く出るか低く出るか？
   * 独自のソースコードを書いてテスト。
     * モデル内部の適当な層を取り出して 分散表現 とし、
     * 分散表現 を[SVN](https://github.com/cjlin1/liblinear)に与えて分類予測を行なっている。
4. [BERTの日本語事前学習済みモデルでテキスト埋め込みをやってみる | Developers.IO](https://dev.classmethod.jp/articles/bert-text-embedding/)
   * `1.` の参考先。
   * tokenization.py 中身の書き換え
   * **GOAL:**
     * extract_features.py 特徴量抽出。
     * [Embedding projector](http://projector.tensorflow.org/) による次元削減＆可視化。
     * 意味的に近い文章が近い位置にあることを確認。
5. [自然言語処理で注目のBERT ~取り敢えず動かしてみる編~ - Qiita](https://qiita.com/neonsk/items/27424d6122e00fe632b0)
   * Step by Step
   * **GOAL:**
     * 発言小町の文書分類
     * run_classifier.py を利用
   * **GOAL:**
     * 追加学習（ファインチューニング）
     * create_pretraining_data.py -> run_pretraining.py を利用
6. [pytorch-transformersを触ってみる② - 機械学習・自然言語処理の勉強メモ](http://kento1109.hatenablog.com/entry/2019/08/21/155810)
   * PyTorch から利用。
   * **GOAL:**
     * Masked Lanuguage Model を解かせる。
     * 僕が友達とやりたがっていることは何なのか？
       * -> `['話', '仕事', 'キス', 'ゲーム', 'サッカー']`
7. [すぐに試せる日本語BERTのDocker Imageを作ってみた - 機械学習 Memo φ(・ω・ )](https://yukoishizaki.hatenablog.com/entry/2019/11/27/151018)
   * **GOAL:**
     * マスク予測（Masked Lanuguage Model を解かせる）
     * どんなに勉強しても全然良くならないものは一体何か？
       * -> `['成績', '頭', '気持ち', '方', '態度']` by 京大モデル（JUMAN++）
       * -> `['愛', '心', '気', '方', '日']` by Google デフォルト（SentencePiece）
     * 形態素解析器はやはり重要だという・・・
   * **GOAL:**
     * 文章埋め込み（文章の分散表現の取得）
       * Transformers 利用。
       * 形態素解析器は JUMAN++
       * 最終レイヤを取って書き出す。
8. [BERTについて解説！日本語モデルを使って予測をしてみようー！｜スタビジ](https://toukei-lab.com/bert)
   * **GOAL:**
     * マスク予測（Masked Lanuguage Model を解かせる）
     * Google Colaboratory 上で実装
