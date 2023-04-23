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

## 微調整設定

### １．Jest 環境の追加

* JavaScript の テスト環境である Jest の 設定がないために、  
  Jest のグローバル変数である ``test`` や ``expect`` が、  
  定義されていないといってエラーになってしまっている；。

```
./src/App.test.js
  5:1  error  'test' is not defined    no-undef
  8:3  error  'expect' is not defined  no-undef
```

* ``.eslint.[js|yml|json]`` に以下のように設定を追加する。

```javascript
{
  "env": {
    "browser": true,
    "es2021": true,
    "jest": true // これを追加
  },
  // 他の設定
}
```

### ２．prop-type の無視

```
./src/XxxProvider.js
  6:40  error  'children' is missing in props validation  react/prop-types
```

```
{
  "rules": {
    "react/prop-types": "off"
  }
}
```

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
