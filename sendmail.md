


# Gmail からメール送信できるようにする

さくら VPN などのインターネットに位置するサーバに、  
Gmail を通じて（SMTP）メール送信できるように設定する方法。

ポイント

* SASL に対応する必要がある。

## 1. ``Postfix`` をインストールする

```shell
$ sudo apt install postfix
```

* Please select the mail server configuration type...  
  （ｅメールのコンフィギュレーションタイプを聞かれる）
  * Internet Site（インターネットサイト）を選択。
* FQDN を入れてくれと聞かれる。
  * 普通に答える。

