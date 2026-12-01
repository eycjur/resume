# resume

GitHub Pages で公開している、履歴書・ポートフォリオの静的サイトです。ビルドは不要で、HTML・CSS・JS をそのまま配信します。

公開URL: https://eycjur.github.io/resume/

## ディレクトリ構成

```
.
├── index.html        # ブラウザの言語に応じて ja/ か en/ へ移動するルート
├── ja/
│   ├── index.html    # 日本語ページ
│   ├── products/     # プロダクト紹介
│   └── card/         # 名刺ページ
├── en/
│   └── index.html    # 英語ページ
├── assets/           # 共通の CSS・JS、OGP 画像、card/ と products/ の画像・動画
├── Makefile          # ローカルプレビュー用
└── .nojekyll         # GitHub Pages の Jekyll 処理を無効化
```

## ローカルプレビュー

```sh
make serve
```

`python3 -m http.server 4000` が起動します。http://localhost:4000 で確認できます。

## Apple Wallet パスの署名用ファイル

名刺ページ用の Apple Wallet パス（Pass Type ID `pass.com.kmuto.card`）の証明書と秘密鍵は、リポジトリには置いていません。1Password のドキュメントアイテムに保存しています。

| アイテム名 | 内容 |
| --- | --- |
| `Apple Wallet Pass key (pass.com.kmuto.card)` | 秘密鍵 |
| `Apple Wallet Pass cert (pass.com.kmuto.card)` | 証明書 |

取り出すときは、リポジトリの外に出力します。

```sh
op document get "Apple Wallet Pass key (pass.com.kmuto.card)" --out-file /tmp/pass-key.pem
```

使い終わったら `/tmp/pass-key.pem` を削除してください。

証明書の有効期限は 2027-12-03 です。
