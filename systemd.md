


# Rails アプリを systemd で起動する

## puma を systemd で起動する

* [puma/systemd.md at master · puma/puma](https://github.com/puma/puma/blob/master/docs/systemd.md)  
  puma のドキュメントにそのための説明があったという。

### 良いサンプル

* [Rails5のpumaをsystemdで起動するメモ - Qiita](https://qiita.com/AQeNku/items/81ddae388d8615125a24?utm_source=pocket_saves)
* [Pumaをsystemdで起動するメモ - Qiita](https://qiita.com/shouta-dev/items/2310220822caeeac4760?utm_source=pocket_saves)
* [systemd のユニットファイルの作り方 | 晴耕雨読](https://tex2e.github.io/blog/linux/create-my-systemd-service?utm_source=pocket_saves)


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

