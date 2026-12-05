# Blockly-Hat

ビジュアルプログラミングライブラリ [Blockly](https://developers.google.com/blockly) を使って、関数型プログラミング言語 **Hat** を学習するための Web アプリケーションです。

ブロックを組み合わせてプログラムを作ると、対応する Hat のソースコードが自動生成され、そのままブラウザ上で実行できます。テキストでの記述に慣れていなくても、Hat の考え方（継続渡しスタイル・再帰・リスト処理など）をブロック操作を通して体験できます。

## 主な機能

- **main 定義エリア**：プログラムの本体（`main` 関数）をブロックで組み立てる
- **関数定義エリア**：再帰関数など、独自の関数をブロックで定義する
- **Hat コードの表示**：組み立てたブロックから Hat のソースコードを生成して表示する
- **コードの実行**：生成した Hat コードをブラウザ上のインタプリタで実行し、結果を出力エリアに表示する

### 用意されているブロックのカテゴリ

| カテゴリ | 内容 |
| --- | --- |
| 標準 | 代入、文字列、数値、出力、演算子 など |
| リスト | リストの作成、先頭要素の追加・取得、残りの取得、空判定 など |
| 配列 | 配列の作成、要素の参照 など |
| 繰り返し | ループ、条件付きループ、break |
| 計算 | 加算などの計算 |
| 分岐 | if / else |
| 変数 | 変数の作成・参照 |
| 関数呼び出し | 定義した関数の呼び出し、引数、戻り値 |
| 組み立て済み | よく使う関数定義のテンプレート（関数定義エリア） |

## 動作環境

- Docker / Docker Compose
- モダンブラウザ（Google Chrome 推奨）

ビルド工程はなく、静的ファイルを Web サーバで配信するだけで動作します。Docker 環境では nginx を使って配信します。

## セットアップ

1. リポジトリをクローン

   ```sh
   git clone https://github.com/KazumaOmura/blockly-hat.git
   cd blockly-hat
   ```

2. Docker コンテナを起動

   ```sh
   docker compose up -d
   ```

   ※ 古い Docker 環境では `docker-compose up -d` を使用してください。

3. ブラウザでアクセス

   <http://localhost:7777/>

ポート `7777` が他のアプリケーションと競合している場合は、[docker-compose.yml](docker-compose.yml) の `ports` を空いているポート番号（例：`8080:80`）に書き換えてから、再度コンテナを起動してください。

停止するときは以下を実行します。

```sh
docker compose down
```

### Docker を使わない場合

静的ファイルのみで構成されているため、任意の Web サーバで配信できます。例：

```sh
python3 -m http.server 7777
```

※ `index.html` をファイルとして直接開くと、Hat のライブラリファイル（`.sch`）の読み込みに失敗する場合があるため、Web サーバ経由でアクセスしてください。

## 使い方

1. 「main定義エリア」にツールボックスからブロックをドラッグして、プログラム本体を組み立てます。
2. 必要に応じて「関数定義エリア」で独自の関数を定義します。
3. 「ソースコードを表示する」ボタンで、生成された Hat コードを確認できます。
4. 「コードを実行する」ボタンで、コードが実行され「Hat出力エリア」に結果が表示されます。

## ディレクトリ構成

```
.
├── index.html               # アプリ本体（ツールボックス定義を含む）
├── index.js                 # ワークスペース初期化、コード生成・実行処理
├── style.css                # スタイル
├── block_def/               # カテゴリごとのブロック定義と Hat コードジェネレータ
├── CategoryCallback/        # ツールボックスのカテゴリ用コールバック（現在は未使用）
├── hat.js                   # Hat インタプリタ
├── hat.sch                  # Hat で記述された基本関数群
├── util.sch                 # ユーティリティ関数群（入出力など）
├── sexpr-plus.js            # S式パーサ
├── taterm.js                # 出力エリア用の簡易ターミナル
├── lib/
│   ├── google-blockly/      # Blockly 本体と Hat 用ジェネレータ
│   └── js-interpreter/      # JS-Interpreter
├── nginx/nginx.conf         # nginx 設定
└── docker-compose.yml       # Docker 環境定義
```

## ブロックを追加するには

1. `block_def/` 内の該当カテゴリのファイルに、ブロックの定義（`Blockly.Blocks.ブロック名`）と Hat コードの生成処理（`Blockly.Hat.ブロック名`）を追加します。
2. `index.html` のツールボックス（`toolbox_main` または `toolbox_function`）に `<block type="...">` を追加します。
3. 新しくファイルを作成した場合は、`index.html` 末尾の `<script>` タグにも追加してください。

## 使用しているライブラリ

本リポジトリには、以下のサードパーティ製ライブラリが同梱されています。各ライブラリのライセンスはそれぞれの配布元に従います。

- [Blockly](https://github.com/google/blockly)（Apache License 2.0）
- [JS-Interpreter](https://github.com/NeilFraser/JS-Interpreter)（Apache License 2.0）
- [sexpr-plus](https://www.npmjs.com/package/sexpr-plus)
- [store.js](https://github.com/marcuswestin/store.js)（CDN から読み込み）

## 貢献

不具合の報告や改善提案は Issue で受け付けています。Pull Request も歓迎します。

## ライセンス

[MIT License](LICENSE)

ただし、`lib/` 配下などに同梱しているサードパーティ製ライブラリは、それぞれのライセンスに従います。
