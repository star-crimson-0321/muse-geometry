# muse-geometry

幾何学模様をランダムに生成して線画するWebページです。

## 機能

- 3モード切替: 万華鏡（放射対称）／タイル（敷き詰め）／フラクタル・螺旋
- ランダム生成、シード番号による再現
- 線を1本ずつ描くアニメーション、描く速さの調整（0.01×〜）
- 自動再生モード: 描き終わって待ち時間（設定可能）の後に次の新しい模様を描画。自動再生時はモードを複数選択可能
- モノクロ／カラーモード（カラーは6パレット）
- 線の太さ・複雑さ・対称の数の調整
- 全画面表示、コントロールの自動非表示（無操作でフェードアウト）
- PNG（2000px）／SVG保存

## 構成

| ファイル | 内容 |
|---|---|
| `index.html` | ページ本体（単一ファイル） |
| `build.mjs` | `index.html` と `favicon.svg` から `worker.js` を生成するビルドスクリプト |
| `worker.js` | ページを埋め込んで配信する Cloudflare Worker（ビルド生成物。直接編集しません） |
| `wrangler.toml` | Cloudflare Workers の設定 |
| `favicon.svg` | サイトアイコン |

## ビルドとデプロイ

```sh
node build.mjs        # worker.js を生成
npx wrangler deploy   # Cloudflare Workers へデプロイ
```

GitHub と Cloudflare Workers Builds を接続している場合は、`main` ブランチへの push で自動的にビルド（`node build.mjs`）とデプロイが行われます。

公開URL: https://muse-geometry.star-c.workers.dev/
ヘルスチェック: https://muse-geometry.star-c.workers.dev/health
