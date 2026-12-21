# Shizuka JP

日本語の読みやすさを優先した Typora のテーマです。ライト（Shizuka JP）とダーク（Shizuka JP Night）があります。

## 入れ方

1. Typora の 環境設定 → 外観 →「テーマフォルダを開く」を押す
2. `shizuka-jp.css` と `shizuka-jp-night.css` をそのフォルダに置く
3. Typora を開き直し、メニューの テーマ から Shizuka JP（または Shizuka JP Night）を選ぶ

## コードブロックのコピーボタン（HTML に書き出すとき）

HTML に書き出したページのコードブロックに、コピーボタンを付けられます。テーマの CSS を変える必要はありません。

1. Typora の 環境設定 → 一般 → 詳細設定 の「Append in `<body/>`」に、`copy-code.html` の `<script>` タグ全体を貼る
2. HTML に書き出す

特定のファイルだけに付けたいときは、YAML front matter の `append-body-extra` に貼っても使えます。PDF の書き出しでは動きません（印刷では表示されません）。

## ライセンス

[LICENSE](LICENSE) を見てください。
