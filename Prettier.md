* See also [[ESLint]]

[![](https://images-na.ssl-images-amazon.com/images/P/4873119383.09._PC__.jpg)](https://www.oreilly.co.jp/books/9784873119380/)

10.2 節に詳しい。


# インストール

```shell
$ npm  install --save-dev prettier
```

```shell
$ yarn     add --dev      prettier
```


# 設定

``.prettierrc``
```javascript
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": false,
  "printWidth": 80
}
```

* ``semi``: 行末（文の終わり）にセミコロンをつけるか。
* ``trailingComma``: 配列等の最終要素の末にコンマを付けるか。
* ``singleQuote``: 引用符を ``'`` にするか（``false`` にすると ``"`` になる）。
* ``printWidth``: １行の文字数。


# 利用

* チェックのみ
  ```shell
  $ npx         prettier --check 〈ファイルまたはフォルダ〉
  ```
  ```shell
  $ yarn run -s prettier --check 〈ファイルまたはフォルダ〉
  ```
* 書き換える
  ```shell
  $ npx         prettier --write 〈ファイルまたはフォルダ〉
  ```
  ```shell
  $ yarn run -s prettier --write 〈ファイルまたはフォルダ〉
  ```


# スクリプトに登録

* ``package.json``
  ```json
    "scripts": {
      "eslint": "prettier --write 'src/**/*.js'"
    },
  ```

```shell
$ npm  run prettier
```

```shell
$ yarn run prettier
```


# 資料

* ``2022.10.12``
  [ESLint、Prettierによりソースコードを自動整形してみた](https://note.com/rescuenow_hr/n/n198e1ab0c72b)
* ``2022.09.08``
  [Prettierの導入方法 - フロントエンド開発で必須のコード整形ツール - ICS MEDIA](https://ics.media/entry/17030/)
* ``2022.05.31``
  [ESLint・Prettierを併用してコードスタイルのチェックはPrettierにまかせてみた｜SHIFT](https://note.com/shift_tech/n/n2a0b5561c27b)
* ``2019.12.07``
  [ESLint / Prettier について学んだことまとめ - Qiita](https://qiita.com/katu_/items/db16c9da044850910b29)
* ``2018.02.22``
  [Prettier 入門 ～ESLintとの違いを理解して併用する～ - Qiita](https://qiita.com/soarflat/items/06377f3b96964964a65d)
* [npmとyarnのコマンド早見表 - Qiita](https://qiita.com/rubytomato@github/items/1696530bb9fd59aa28d8)

[![Code Formatting with Prettier in Visual Studio Code](https://img.youtube.com/vi/h3PJjP0nE98/mqdefault.jpg)](https://youtu.be/h3PJjP0nE98)