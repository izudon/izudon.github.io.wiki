


# Rails アプリを systemd で起動する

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


# ``.service`` ファイルの書き方

## ``[Unit]`` セクション

* ``Description``
* ``After``


## ``[Service]`` セクション

* ``Type``
* ``WorkingDirectory``
* ``Environment``
* ``ExecStart``
* ``ExecStop``
* ``ExecReload``
* ``TimeoutSec``
* ``Restart``


## ``[Install]`` セクション

* ``WantedBy``

