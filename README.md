# Puroken_web

Astro と Tailwind CSS を使った静的サイトです。

## 開発

プロジェクトルートで次のコマンドを実行します。

```sh
pnpm install
pnpm dev
```

pnpm 12.30.1 と Node.js 24.24.0 を package.json で指定しています。
初回インストール時に pnpm がプロジェクト用の Node.js を取得します。

開発サーバーは通常 http://localhost:4321/ で起動します。
トップページは `src/pages/index.astro`、共通スタイルは `src/styles/global.css` で編集できます。

## 本番ビルド

`pnpm build` で `dist/` に出力し、`pnpm preview` で確認できます。
