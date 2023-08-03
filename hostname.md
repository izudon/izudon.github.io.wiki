# ホスト名の変更

```shell
$ sudo hostname <new-name>
```

再起動するとホスト名がリセットされる問題の解決

``/etc/cloud/cloud.cfg`` を編集。

before:
```
preserve_hostname: false
```

after:
```
preserve_hostname: true
```



## 資料

* [インスタンスが再起動するとホスト名の設定がリセットされる原因と対策 - モヒカンメモ](https://blog.pinkumohikan.com/entry/hostname-will-be-changed-after-rebooting)