# 三林研究室 Webサイト

神戸大学 三林研究室のWebサイトです。

## 開発

Node.js 22.19以降を使用してください。

```sh
npm install
npm run dev -- --host 127.0.0.1 --port 8885
```

## ビルド

```sh
npm run build
```

掲載内容は `src/data/site.ts`、ページは `src/pages/index.astro` で管理します。

## Google Analytics 4

GA4の測定IDはGitHub Actionsのデプロイ設定に `PUBLIC_GA_MEASUREMENT_ID` として登録し、全ページで計測します。ローカルで計測を確認する場合は、同名の環境変数を設定してからビルドしてください。
