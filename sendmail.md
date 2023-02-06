# Gmail からメール送信できるようにする

さくら VPN などのインターネット上に位置するサーバに、  
Gmail を通じて（SMTP）メール送信できるように設定する方法。

ポイント

* SASL に対応する必要がある。

## ＊＊＊ 重要 ＊＊＊

> 2022.05.30 より、ユーザ名とパスワードだけで Google アカウントを  
> 利用しようとするアプリケーションは弾かれるようになった。
>
> * [email - Cannot send mail from command line, sasl authentication error - Ask Ubuntu](https://askubuntu.com/questions/1132353/cannot-send-mail-from-command-line-sasl-authentication-error)
> * [Less secure app access](https://myaccount.google.com/lesssecureapps)
> * [Less secure apps & your Google Account - Google Account Help](https://support.google.com/accounts/answer/6010255?hl=en&visit_id=638112827493428446-1825292928&p=less-secure-apps&rd=1)
> 
> ```
> Feb  6 21:09:24 os3-373-19946 postfix/smtp[67248]: 4EC406642C: SASL authenticati
> on failed; server smtp.gmail.com[64.233.189.109] said: 534-5.7.9 Application-spe
> cific password required. Learn more at?534 5.7.9  https://support.google.com/mai
> l/?p=InvalidSecondFactor cj23-20020a056a00299700b0058ba2ebee1bsm6927934pfb.213 -
>  gsmtp
> ```


## 1. ``Postfix`` をインストールする

```shell
$ sudo apt install postfix
```

* Please select the mail server configuration type...  
  （ｅメールのコンフィギュレーションタイプを聞かれる）
  * Internet Site（インターネットサイト）を選択。
* FQDN を入れてくれと聞かれる。
  * 普通に答える。

## 2. SASL の設定ファイルを用意する

### パスワードを記載したファイルを用意する

```shell
$ sudo touch           /etc/postfix/sasl/sasl_passwd
$ sudo chown root:root /etc/postfix/sasl/sasl_passwd
$ sudo chmod 600       /etc/postfix/sasl/sasl_passwd
$ sudo vi              /etc/postfix/sasl/sasl_passwd
```

``/etc/postfix/sasl/sasl_passwd``
```shell
[smtp.gmail.com]:587 xxx@gmail.com:P@ssW0rd
```

* サーバ名、ポート番号、アカウント名、パスワード、を記載。

```shell
$ sudo postmap /etc/postfix/sasl/sasl_passwd
$ sudo ls      /etc/postfix/sasl/
```

* ``/etc/postfix/sasl/sasl_passwd.db`` というファイルができている。

### 3. ``Postfix`` の設定ファイルに記載する

```shell
$ sudo vi /etc/postfix/main.cf
```

1. ``relayhost = `` という行を見つけそこに、  
   ``relayhost = [smtp.gmail.com]:587`` のように追記。
1. ファイル末尾に SASL 利用の設定を追記。  
   ```
   # Enable SASL password
   smtp_sasl_auth_enable = yes
   smtp_sasl_security_options = noanonymous
   smtp_sasl_password_maps = hash:/etc/postfix/sasl/sasl_passwd
   smtp_tls_security_level = encrypt
   smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
   ```
   * ``/etc/ssl/certs/ca-certificates.crt`` は、  
     OSプリインストールのおそらくルート証明書の束。
1. Postfix 再起動  
   ```shell
   $ sudo systemctl restart postfix
   ```

## 4. 以上で普通に ``sendmail`` でメール送信できるようになる

```shell
$ sendmail someone@some.domain
Subject: somesubject

Hello.
$
```

----
```
inet_interfaces = loopback-only
```

## 資料

[![](https://img.youtube.com/vi/uNss377DK88/mqdefault.jpg)](https://youtu.be/uNss377DK88)

[![](https://img.youtube.com/vi/mmnnV-hARj4/mqdefault.jpg)](https://youtu.be/mmnnV-hARj4)

