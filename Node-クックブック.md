[![Node クックブック](https://images-na.ssl-images-amazon.com/images/P/4873116066.09._PC__.jpg)](https://amazon.jp/dp/4873116066)


# ２章 HTTP オブジェクトをより深く

## 2.1 POST データを処理する

* PHP では `$_POST['fieldname']` を使える。
  * POST データを `$_POST[]` に格納するまでブロッキングされているため。
* Node ではどうやるかはすべて開発者に委ねられている。



# １章 Webサーバを立てる

## 1.5 ファイルシステムをハッキングから守る

Node はミニマリストアプローチのため堅牢さは実装者に大きく依存する（！！）。

* `path.noemalize()`
  * パスの正規化により **相対ディレクトリ攻撃** と **ヌルバイト攻撃** を  
    回避しようとするもの。
	* 相対ディレクトリ攻撃 `http://server.name/../../../../../passwd`
	* ヌルバイト攻撃 `http://server.name/secure.js%00/index.html`
* `path.basename()`
  * ベースネームのみ取得（前回までのコード）= 比較的安全

### 1.5.1 ホワイトリスト

* 請求できるファイル名をこちらから限定してしまう。

### 1.5.2 node-static

* キャッシュ機能を備えた、成熟したモジュール。
* RFC2616（HTTP 1.1）準拠。


## 1.4 ストリーミングによりパフォーマンスを最適化する

データをディスクから全部読み込んでしまうのではなく  
`response` に pipe することができる。

* `fs.createReadStream()` <- readStresm オブジェクトを返す。
* `fs.createReadStream().on( 'open', function(){ ... } );`
  * オープン時にイベントハンドラを仕掛ける。
* `fs.createReadStream().once( 'open', function(){ ... } );`
  * オープン時に１度しか使わない処理なので .once() で仕掛ける。
  * イベントが発生してイベントハンドラの実行が終わり次第イベントリスナは解放。
* `fs.createReadStream().once( 'error', function( e ){ ... } );`
  * エラーハンドラを仕掛けられる。
* `stream.pipe( response )`
  * これでフローを制御しながら延々とやっておいてくれる。
* `readStream` クラス
  * `EventEmitter` クラスを継承
  * -> 豊富なイベントハンドラ
* `readStream` クラス
  * `inputStream` クラスの子クラス？
  * -> `pipe()` メソッドで `outputStream` にパイプできる？
* `stream.on( 'data', function( data ){ ... } );`
  * `data` イベントは、ディスクから１チャンクデータを取得するたびに呼ばれる。  
    １チャンクのデフォルトは 64KB。
* Buffer クラス
  * インスタンス生成時にサイズ指定してまとまった大きさのメモリを確保できる。  
    変数の代わりにここに今回は溜めこんでる。
  * ここでは `stat()` したときの `stats.size` つまりファイルサイズ分の  
    領域をあらかじめ確保し、`data` イベント毎に１チャンク分を足していってる。
  * -> あまりにも大きいファイルがあると領域確保失敗の恐れ。  
    （バッファオーバーフロー：次項で対策）

### 1.4.1 システムをバッファオーバーフローから守る

* キャッシュをもうクラスとして実装しちゃった。
* サイズ上限を決めそれ以下のファイルのみキャッシュすることにした。

### 補足：

* JavaScript の変数は関数スコープ。
* ブロックスコープではない！
* 中途半端な場所に現れた変数宣言（`var s;` 等）はすべて  
  関数冒頭に引っ張り上げられて解釈される。
* 書籍『[[インタラクティブ・データビジュアライゼーション]]』に書いてあった。


## 1.3 コンテンツキャッシュによる高速配信

* スクリプト内変数に情報を貯めておけば、次のセッションでも使いまわせる。

### 1.3.1 コンテンツの変更を反映する

* `Date.now()` で現在日時、  
  `fs.stat()` でファイル最終更新日時等（ctime, mtime, atime）が取得できる。


## 1.2 スタティックファイルを配信する

* fs モジュール
  * ファイルシステムのファイルを扱うモジュール。
  * `fs.exists( <pathname>, function( exists ){ ... } );`
	* `<pathname>` のファイルが存在するか調べる。
	* 相対パス指定の起点はスクリプト（`server.js`）の実行ディレクトリ。
	* 存在すれば `true` 存在しなければ `false` を引数に入れて  
	  コールバック関数を呼び出す。
  * `fs.readFile( <pathname>, function( err, data ){ ... } );`
	* `<pathname>` のファイルを読み込み、コールバック関数を呼ぶ。
	* `err` なんらかのエラーがあれば `true` が格納。
	* `data` 読み込んだデータが格納。


## 1.1 URLルーティング

* decodeURI()
  * `%20` などを解釈してデコードする
* http モジュール
  * HTTP リクエストとレスポンスを処理する。
  * `http.createServer( function( request, response ){ ... } ).listen(8080);`
	* HTTP サーバプロセスを作成し、ポート 8080番 を開いて接続を待つ。
	* 具体的な処理はコールバック関数の中に。
  * `request.url`
	* リクエストのURLが格納されてくる。
  * `response.writeHead( 200, { 'Content-Type': 'text/html' } )`
	* ステータスコード 200 番で応答を作成。
	* Content-Type などその他もろもろのヘッダ情報は第２引数のハッシュに指定。
  * `response.end( 'Wahoo!' )`
	* 'Wahoo!' と出力してレスポンスを終える。  
	  `response.finished` が `true` になる。
* path モジュール
  * path.baseneme() でベースネームを取り出せる。
  * `path.basename( '/foo/bar/baz.html' )` -> `baz.html`
  * `path.basename( '/foo/bar/baz.html', '.html' )` -> `baz`
* url モジュール
  * クエリストリングを取り出せる。
  * `url.parse( decodeURL( request.url ), true ).query.id`
  
