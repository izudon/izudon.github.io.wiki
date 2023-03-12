# Tips

## タイムアウトを長くする

### サーバ側で対処

``/etc/ssh/sshd_config``

```
ClientAliveInterval 30
ClientAliveCountMax 5
```

* 30秒ごとに５回確認して応答がなければ切断する設定になっている。
* ``30`` と ``５`` をそれぞれもう少し多くして、``60`` ``90`` などとすれば、  
  90分はタイムアウトしなくなる。

### 資料

* [「Write failed: Broken pipe」によりsshが切断される場合の対処法 - Qiita](https://qiita.com/taknya/items/98f77a1e0459622e7e93)
