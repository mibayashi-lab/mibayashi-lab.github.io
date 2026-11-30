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

GA4の測定IDをGitHubリポジトリの Actions variables に `PUBLIC_GA_MEASUREMENT_ID` として登録すると、全ページで計測します。測定IDが未設定の場合、計測コードは出力されません。ローカルで計測を確認する場合は、同名の環境変数を設定してからビルドしてください。
