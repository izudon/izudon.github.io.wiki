


# Rails アプリを systemd で起動する

## puma を systemd で起動する

* [puma/systemd.md at master · puma/puma](https://github.com/puma/puma/blob/master/docs/systemd.md)  
  puma のドキュメントにそのための説明があったという。

### 良いサンプル

* [Manage Puma with systemd and rbenv](https://gist.github.com/arteezy/5d53d99f6ee617fae1f0db0576fdd418) Thx a lot!
* [Rails5のpumaをsystemdで起動するメモ - Qiita](https://qiita.com/AQeNku/items/81ddae388d8615125a24)
* [Pumaをsystemdで起動するメモ - Qiita](https://qiita.com/shouta-dev/items/2310220822caeeac4760)
* [systemd のユニットファイルの作り方 | 晴耕雨読](https://tex2e.github.io/blog/linux/create-my-systemd-service)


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

