# Next.js 完全ハンズオン教材

> React 18経験者向け - クライアントサイドから最新のサーバーサイド機能までを段階的に学ぶ

## 🎯 この教材の特徴

- **小さくインクリメンタルな学習**: 1ステップで1つの機能のみに集中
- **技術的原理の深い理解**: 各機能がブラウザ/OS/ネットワーク/Next.js/Reactのどの部分で動作しているかを図解
- **実行環境の明確化**: クライアント側（ブラウザ）とサーバー側（Vercel等）の処理を明確に区別
- **実践的な学習**: 各ステップに実際のコードサンプルとハンズオン課題
- **最新バージョン対応**: Next.js 15 + React 18/19の最新機能を網羅

## 📚 対象者

- React 18の経験がある方
- Next.jsは初心者、またはこれから始める方
- クライアントサイドからサーバーサイドまで体系的に学びたい方

## 🗂️ 教材の構成

### フェーズ1: クライアントサイドレンダリング（CSR）

まずはNext.js特有の機能を、クライアントサイドレンダリングを中心に学びます。

| ステップ | トピック | 学習内容 |
|---------|---------|---------|
| [Step 01](docs/step-01-setup-and-csr.md) | プロジェクトセットアップとCSR基礎 | Next.jsの初期設定、'use client'ディレクティブ |
| [Step 02](docs/step-02-app-router.md) | App Routerとルーティング | ファイルベースルーティングの仕組み |
| [Step 03](docs/step-03-client-components.md) | クライアントコンポーネント詳細 | イベントハンドラ、フックの使用 |
| [Step 04](docs/step-04-client-data-fetching.md) | クライアントサイドデータフェッチ | useEffect、SWR、React Query |
| [Step 05](docs/step-05-dynamic-routing.md) | 動的ルーティング | URLパラメータ、クエリパラメータ |
| [Step 06](docs/step-06-navigation.md) | クライアントサイドナビゲーション | Link、useRouter、プリフェッチ |
| [Step 07](docs/step-07-client-state.md) | 状態管理 | useState、useContext、Zustand |

### フェーズ2: サーバーサイドレンダリング（SSR）と最新機能

Next.jsの真価を発揮するサーバーサイド機能を学びます。

| ステップ | トピック | 学習内容 |
|---------|---------|---------|
| [Step 08](docs/step-08-server-components.md) | サーバーコンポーネント基礎 | デフォルトの動作、メリット・デメリット |
| [Step 09](docs/step-09-ssr.md) | サーバーサイドレンダリング | SSRの仕組みとデータフェッチング |
| [Step 10](docs/step-10-ssg-isr.md) | SSGとISR | 静的生成と段階的再生成 |
| [Step 11](docs/step-11-server-actions-forms.md) | Server Actions - フォーム | フォーム送信とサーバー処理 |
| [Step 12](docs/step-12-server-actions-mutations.md) | Server Actions - データ更新 | revalidateとキャッシュ制御 |
| [Step 13](docs/step-13-route-handlers.md) | Route Handlers（APIルート） | REST API、エンドポイント作成 |
| [Step 14](docs/step-14-middleware.md) | ミドルウェア | リクエストインターセプト、認証 |
| [Step 15](docs/step-15-streaming.md) | ストリーミングとSuspense | 段階的なページ読み込み |
| [Step 16](docs/step-16-parallel-intercept.md) | 並列・インターセプトルート | 高度なルーティングパターン |
| [Step 17](docs/step-17-optimization.md) | 画像最適化とメタデータ | Image、Font、SEO |
| [Step 18](docs/step-18-authentication.md) | 認証とセキュリティ | NextAuth.js、セッション管理 |
| [Step 19](docs/step-19-performance.md) | パフォーマンス最適化 | キャッシング戦略、分析 |
| [Step 20](docs/step-20-deployment.md) | Vercelデプロイ | 本番環境設定、環境変数 |

## 🔧 前提条件

```bash
# Node.js 18.17以降が必要
node --version  # v18.17.0以上

# npmまたはyarn、pnpmのいずれか
npm --version
```

## 🚀 はじめ方

1. このリポジトリをクローン
```bash
git clone <repository-url>
cd nextjs-demo
```

2. **デモアプリで動作を確認する（推奨）**
```bash
cd demo-app
npm install
npm run dev
```
ブラウザで http://localhost:3000 を開いて、実際のアプリを確認できます。

3. [Step 01](docs/step-01-setup-and-csr.md)から順番に学習を開始

## 📖 各ステップの構成

各ステップのドキュメントには以下の内容が含まれます：

1. **概要**: その機能が何であるか
2. **技術的原理**: 図解付きでシステム全体の動作を説明
   - ブラウザの役割
   - Next.jsの役割
   - Reactの役割
   - サーバー（Vercel等）の役割
   - OSとネットワークの関与
3. **メリット・デメリット**: いつ使うべきか、いつ避けるべきか
4. **目的とユースケース**: 実際の開発での利用場面
5. **ハンズオン**: 実際にコードを書いて動かす
6. **振り返りと次のステップ**: 学んだことの確認

## 🎨 図解の凡例

各ステップの図解では、以下のように処理がどこで実行されているかを明示します：

```
┌─────────────────────────────────────────────┐
│ 🌐 ブラウザ (クライアント)                    │
│  ├─ JavaScript Engine (V8)                 │
│  ├─ React (クライアントコンポーネント)        │
│  └─ DOM API                                │
└─────────────────────────────────────────────┘
           ⬇️ HTTP/HTTPS リクエスト
┌─────────────────────────────────────────────┐
│ ☁️  サーバー (Vercel / Node.js環境)         │
│  ├─ Next.js Server                         │
│  ├─ React (サーバーコンポーネント)           │
│  └─ Node.js APIs                           │
└─────────────────────────────────────────────┘
           ⬇️ データベース/API呼び出し
┌─────────────────────────────────────────────┐
│ 💾 外部リソース                              │
│  ├─ データベース                             │
│  ├─ 外部API                                 │
│  └─ ファイルシステム                         │
└─────────────────────────────────────────────┘
```

## 📝 学習のヒント

1. **順番に進める**: 各ステップは前のステップの知識を前提としています
2. **手を動かす**: 必ず自分でコードを書いて実行してみましょう
3. **図解を理解する**: どこで何が実行されているかを常に意識しましょう
4. **メリット・デメリットを考える**: なぜその機能を使うのか、理解を深めましょう
5. **実験する**: 教材のコードを変更して、動作を確認してみましょう

## 🤝 コントリビューション

誤字脱字の修正や内容の改善提案は大歓迎です！

## 📄 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

---

**それでは、[Step 01: プロジェクトセットアップとクライアントサイドレンダリング基礎](docs/step-01-setup-and-csr.md)から始めましょう！** 🚀
