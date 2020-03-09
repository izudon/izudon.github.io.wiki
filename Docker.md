# 勉強


## ２：ローカルリポジトリの作り方（ハンズオンで必須）

* [Deploy a registory server | Docker Documentation](https://docs.docker.com/registry/deploying/) <- [Google翻訳](https://translate.google.co.jp/translate?hl=ja&sl=auto&tl=ja&u=https%3A%2F%2Fdocs.docker.com%2Fregistry%2Fdeploying%2F) みてから原文読むと良い。


## １：入門

* [Docker入門 - さくらのナレッジ](https://knowledge.sakura.ad.jp/13265/)


### 個人的感想

* Ouch!（痛い思い）
  * stop しないで rm すると、使用不能になることがあることがわかった。  
    -> [対処法](https://nsmr.tk/removalinprogress.html) サービスを止めてディレクトリ /var/lib/docker/containers/(Container ID) を削除
  * docker stop は数秒かかる場合がある。Ctl-C すると不安定になる恐れ。気長に待つ。
  * docker stop するとコンテナ内で起動していた tomcat daemon も stop 。  
    次に docker start しても立ち上がってないので再度入って立ち上げる必要があった。
* Good!（感動した点）
  * centos:7 が 75MB にしかならない（全般的に軽量）。
  * あーんな簡単なコマンド２つで本当に WordPress が手元で動いた！
  * docker-compose を使えば勝手にローカルネットワークが作られる。
* 修正
  * rm?hello-world -> ? と出ているのは通常の半角スペースの文字化け。
  * tomcat 9.0.6 -> 9.0.31
  * docker run -it -> -i:interactive -t:tty


# インストール

* [Ubuntuにdockerをインストールする - Qiita](https://qiita.com/tkyonezu/items/0f6da57eb2d823d2611d)

