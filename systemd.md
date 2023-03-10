


# Rails アプリを systemd で起動する

## 結論

1. こう書いて ``/etc/systemd/system/multi-user.target.wants/redmica.service``
   として配置する。
1. ``sudo systemctl enable redmica`` を実行する。
   * ``/etc/systemd/system/multi-user.target.wants/redmica.service``
     から  
     ``/etc/systemd/system/redmica.service`` 
     にシンボリックリンクが張られ、  
     起動と同時に立ち上がるようになる。

```
#
# Redmica
# https://www.redmica.jp
#
[Unit]
Description=The future Redmine you can get today
After=network.target nss-lookup.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/web-app/redmica
ExecStart=/var/www/web-app/redmica/bin/rails s -d -p 4001 -b 127.0.0.1 -e production
TimeoutStopSec=15

[Install]
WantedBy=multi-user.target
```

## puma を systemd で起動する

* [puma/systemd.md at master · puma/puma](https://github.com/puma/puma/blob/master/docs/systemd.md)  
  puma のドキュメントにそのための説明があったという。

### 良いサンプル

* [Manage Puma with systemd and rbenv](https://gist.github.com/arteezy/5d53d99f6ee617fae1f0db0576fdd418) Thx a lot!
* [Rails5のpumaをsystemdで起動するメモ - Qiita](https://qiita.com/AQeNku/items/81ddae388d8615125a24)
* [Pumaをsystemdで起動するメモ - Qiita](https://qiita.com/shouta-dev/items/2310220822caeeac4760)
* [systemd のユニットファイルの作り方 | 晴耕雨読](https://tex2e.github.io/blog/linux/create-my-systemd-service)

その他

* [systemd - .socket 編 - インゲージ開発者ブログ](https://blog.ingage.jp/entry/2020/12/03/080000?utm_source=pocket_saves)
* [【systemd】StandardOutput=fileはログをファイルに出力できるけど追記されない | 純規の暇人趣味ブログ](https://jyn.jp/systemd-log-to-file/?utm_source=pocket_saves)

## ``rails s`` コマンドのオプション

* ``-d`` デーモンモードで起動（今回は指定しない）
* ``-e production``
* ``-p portNo``
* ``-b bindAddress``
* ``--log-to-stdout`` ログを標準出力に出す（今回は指定しない）


# ``.service`` ファイルの書き方

## ``[Unit]`` セクション

* ``Description``
  * そのサービスの（説明書きというよりも）名称。
* ``After``
  * ``network.target`` としているものが多いためそれで良いと思われる。
    * ``nss-lookup.target`` これはサーバの名前引きが有効になった後という意味になるぽい。
    * 複数書き並べるときは ``After=network.target nss-lookup.target`` スペースで切る。
  * 詳しくは [これを読もう](https://happy-nap.hatenablog.com/entry/2022/05/17/001357#3-networktarget-重要) 。

## ``[Service]`` セクション

* ``Type``
  * ``simple`` としているものが多いためそれで良いと思われる。
  * ``fork`` や ``exec`` と何が違うか気になるが深掘らないでおこう。
* ``User``
  * そのサービスの起動ユーザ。
  * 省略すれば ``root`` になるのか・・・どうかはわからない。
  * Ubuntu なら ``www-data``、CentOS なら ``apache`` が良いのではないか。  
    （``root`` は強すぎる懸念あり－＞ウェブサーバの権限が良いのではないかと）。
* ``Group``
  * そのサービスの起動グループ。
  * 省略すれば当該ユーザのデフォルトのグループになると思われる。
* ``WorkingDirectory``
  * プロセスのワーキングディレクトリを **フルパス** で書く。
* ``Environment``
  * 起動時の環境変数を指定できる、
    * ``Environment="RAILS_ENV=production"``
    * ``Environment="PORT=3000"``
  * 但し ``rails`` コマンドはコマンドラインオプションで、  
    ポートも（バインドアドレスも）起動モードも指定できるので、  
    環境変数でなくコマンドラインオプションを使う選択もアリだ。
* ``ExecStart``
  * デーモンの起動コマンドを **フルパス** で書く。
  * ``WorkingDirectory`` をしていてもフルパスでないとコケる時がある。
* ``ExecStop``
  * 設定しなければ単に ``ExecStart`` した時のプロセスが　``kill`` されるのみ。  
    （プロセス番号は起動時にファイルシステム上にちゃんと記録されている）。
* ``ExecReload``
  * ``systemctl`` の ``reload``（プロセスを終了させないまま設定ファイルを再読込して  
    起動し直す）に対応できる場合はその時のコマンドを **フルパス** で書く。
* ``TimeoutSec``
  * ``TimeoutStartSec`` この時間内に立ち上がらなければ失敗と見做される。
  * ``TimeoutStopSec`` この時間内に終了できなければ失敗と見做される。
  * ``TimeoutSec`` この両者を同じ値で一度にセットするためのもの。
* ``Restart``
  * ``always`` としているものが多いためそれで良いと思われる。
  * こうしておくと、なんらかの原因でプロセスが落ちた場合に勝手に再立ち上げしてくれる。  
    （``systemctl`` コマンドで人為的に停めた場合をもちろん除く）。
* ``KillMode``
  * **デフォルト** で良いと思われる（つまりこれは書かなくて良い）。  
    （``nginx`` などは子プロセスを多く引き連れるから定義してある）。
  * ``control-group`` デフォルト コントロールグループ内のすべてのプロセスを殺す。  
    （``ExecStop=`` で定義されたストップコマンドが起こったのちに）
  * ``mixed`` メインプロセスに ``SIGTERM``、以外のグループないプロセスに ``SIGKILL``。
  * ``process`` メインプロセスだけが殺される（おすすめはしない）。
  * ``none`` 何も殺さない（やめておくことを強くお勧めする）。  
    （``ExecStop=`` で定義されたストップコマンドが起こるだけ）
  * [参考](https://iww.hateblo.jp/entry/20190921/killmode) /
    [公式ドキュメント](https://www.freedesktop.org/software/systemd/man/systemd.kill.html#KillMode=)

## ``[Install]`` セクション

* ``WantedBy``
  * ``multi-user.target`` としているものが多いためそれで良いのではないか。
  * この指定により、マルチユーザモードになったタイミングで起動するようになる。  
    （つまりシングルユーザモードなどで起動した際には起動しない）。
