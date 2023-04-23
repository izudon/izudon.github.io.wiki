* See also [[Prettier]]

[![](https://images-na.ssl-images-amazon.com/images/P/4873119383.09._PC__.jpg)](https://www.oreilly.co.jp/books/9784873119380/)

10.1 節に詳しい。


# インストール

```shell
$ npm  install --save-dev eslint
```

```shell
$ yarn     add --dev      eslint
```

# 設定

```shell
$ yarn run eslint --init
```

* 対話形式で設定。結果は ``.eslint.[js|yml|json]`` に保存。


# 利用

```shell
$ npx         eslint 〈ファイルまたはフォルダ〉
```

```shell
$ yarn run -s eslint 〈ファイルまたはフォルダ〉
```


# スクリプトに登録

* ``package.json``
  ```json
    "scripts": {
      "eslint": "eslint 'src/**/*.js'"
    },
  ```


```shell
$ npm  run eslint
```

```shell
$ yarn run eslint
```


# 資料

* [Solution for ‘children’ is missing in props validation eslint](https://forhjy.medium.com/react-solution-for-children-is-missing-in-props-validation-eslint-react-prop-types-2e11bc6043c7)
* [npmとyarnのコマンド早見表 - Qiita](https://qiita.com/rubytomato@github/items/1696530bb9fd59aa28d8)
