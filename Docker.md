# Docker

* [Docker入門 - さくらのナレッジ](https://knowledge.sakura.ad.jp/13265/)


## 個人的感想

* Bad!（痛い思い）
  * stop しないで rm すると、使用不能になることがあることがわかった。
* Good!（感動した点）
  * centos:7 が 75MB にしかならない（全般的に軽量）。
  * コンテナ同士でネットワークを組める。
* 修正
  * rm?hello-world -> ? と出ているのは通常の半角スペースの文字化け。
  * tomcat 9.0.6 -> 9.0.31
  * docker run -it -> -i:interactive -t:tty
