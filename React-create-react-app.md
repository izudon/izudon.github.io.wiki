# [[yarn]] で ``create-react-app``

```shell
$ yarn create react-app my-app
```

* [yarnでcreate-react-appをするには？ - Qiita](https://qiita.com/RyosukeSomeya/items/974d4308c194a804162a)

## eslint を入れる

1. npm インストール
   ```shell
   $ yarn add --dev eslint
   ```
   * ```shell
     $ yarn run eslint src/
     ```
1. ``package.json`` に追記
   ```
   "scripts": {
     :
     "lint": "eslint ."
   }
   ```
   * ```
     $ yarn lint
     ```

# 資料

## 公式

* [Create React App](https://create-react-app.dev/)
* [facebook/create-react-app: Set up a modern web app by running one command.](https://github.com/facebook/create-react-app)