# Next.js ハンズオン デモアプリ

このプロジェクトは、Next.jsのハンズオン教材で使用するデモアプリケーションです。

## 📚 対応する教材

- [メインREADME](../README.md) - 教材全体の概要
- [Step 01-08](../docs/) - クライアントサイド機能の詳細教材
- [Step 09-20](../docs/) - サーバーサイド機能と高度な機能の詳細教材

## 🚀 はじめ方

### 開発サーバーの起動

```bash
npm run dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) を開きます。

### ビルド

```bash
npm run build
```

### 本番環境で実行

```bash
npm run start
```

## 📂 プロジェクト構造

```
demo-app/
├── app/                    # App Router
│   ├── layout.tsx         # ルートレイアウト
│   ├── page.tsx           # トップページ
│   ├── blog/              # ブログ機能（SSG/ISR）
│   ├── ssr-demo/          # SSRデモ
│   ├── api/               # Route Handlers
│   └── ...                # その他のページ
├── public/                # 静的ファイル
├── next.config.ts         # Next.js設定
└── tailwind.config.ts     # Tailwind CSS設定
```

## 🎯 実装されている機能

### クライアントサイド（Step 01-07）
- ✅ クライアントコンポーネント（'use client'）
- ✅ ファイルベースルーティング
- ✅ 動的ルーティング
- ✅ クライアントサイドナビゲーション
- ✅ SWRによるデータフェッチング
- ✅ Zustandによる状態管理

### サーバーサイド（Step 08-20）
- ✅ サーバーコンポーネント（デフォルト）
- ✅ SSR（Server-Side Rendering）
- ✅ SSG（Static Site Generation）
- ✅ ISR（Incremental Static Regeneration）
- ✅ Server Actions
- ✅ Route Handlers（API）
- ✅ ミドルウェア
- ✅ ストリーミングとSuspense

## 🛠️ 使用技術

- **Next.js 15** - Reactフレームワーク
- **React 18/19** - UIライブラリ
- **TypeScript** - 型安全な開発
- **Tailwind CSS** - ユーティリティファーストCSS
- **SWR** - データフェッチングライブラリ
- **Zustand** - 軽量な状態管理

## 📖 学習の進め方

1. 教材ドキュメント（`../docs/`）を順番に読む
2. このデモアプリで実際の動作を確認
3. 自分でコードを書いてみる
4. 練習課題に取り組む

## 🔗 参考リンク

- [Next.js公式ドキュメント](https://nextjs.org/docs)
- [React公式ドキュメント](https://react.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [SWR](https://swr.vercel.app/)
- [Zustand](https://github.com/pmndrs/zustand)

## 📝 ライセンス

MIT
