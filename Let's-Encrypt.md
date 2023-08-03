# 結論

1. [Let's Encrypt](https://letsencrypt.org/ja/) は **ACME というプロトコル**で、  
   自動更新の SSL 証明書を発行する無料サービスである。
1. [Certbot](https://certbot.eff.org) は **ACME クライアント** であり、  
   Linux のディストリビューションにもパッケージとして含まれている。
1. 従って、ディストリビューションのパッケージから Certbot をインストールし、  
   **証明書署名要求（CSR）** を作成して Certbot のコマンドを叩けば、  
   ``/etc/letsencrypt/`` 配下に関係ファイルができ、  
   **証明書が取り寄せられ**、**自動更新も設定される**。
1. あとは署名された証明書のパスをウェブサーバなどの設定ファイルで指定するだけ。

# 具体

## Certbot のインストール

```shell
$ sudo apt install certbot
```

## 証明書と鍵の取得

```shell
$ sudo certbot certonly --standalone -d www.example.com
```

* メールアドレスを聞かれる。
* 瞬間 Port:80 を閉じてくれと言われる。
  * Let's Encrypt 側（インターネット側）から Port:80 にアクセスして、  
    何事かやっていると思われるので、パケットフィルタリングの設定は瞬間的にでも
    開けておく必要があるはず。

## nginx 等への設定

```
server {
    :
    ssl_certificate
        /etc/letsencrypt/live/www.example.com/fullchain.pem;
    ssl_certificate_key
        /etc/letsencrypt/live/www.example.com/privkey.pem;
    :
}
```

# 資料

* [はじめる - Let's Encrypt - フリーな SSL/TLS 証明書](https://letsencrypt.org/ja/getting-started/?utm_source=pocket_saves)
* [Let’s Encryptの使い方〜SSL証明書の取得から更新の自動化まで〜 - karakaram-blog](https://www.karakaram.com/letsencrypt-usage/)