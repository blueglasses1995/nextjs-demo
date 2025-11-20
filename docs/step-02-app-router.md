# Step 02: App Routerとファイルベースルーティング

## 📋 このステップで学ぶこと

- Next.jsのApp Router（アプリケーションルーター）の仕組み
- ファイルシステムベースのルーティング
- `page.tsx`、`layout.tsx`、`loading.tsx`などの特殊ファイル
- ネストされたレイアウトの活用

## 🎯 目的とユースケース

### 目的
- React RouterやVue Routerのような設定ファイル不要のルーティングを理解する
- ファイル構造とURLの対応関係を把握する
- レイアウトの共有と階層構造を活用する

### ユースケース

1. **複数ページのWebサイト**
   - `/about`、`/contact`、`/blog`などの異なるページ
   - ファイルを作るだけで自動的にルートが生成される

2. **共通レイアウトの適用**
   - ヘッダーやフッターを複数ページで共有
   - セクションごとに異なるレイアウト（管理画面とフロントエンドなど）

3. **階層的なコンテンツ構造**
   - `/blog/[slug]` のようなネストされたルート
   - 親子関係のあるページ構成

## 🏗️ 技術的原理：ファイルベースルーティングの仕組み

### システム全体図

```
【ユーザーがURLにアクセス】
┌────────────────────────────────────────────┐
│ 🌐 Browser                                │
│ ユーザーが https://example.com/about へ     │
│ アクセス                                    │
└────────────────────────────────────────────┘
                  ⬇️
         HTTP GET /about
         (ネットワーク: TCP/IP)
                  ⬇️
┌────────────────────────────────────────────┐
│ ☁️  Next.js Server (Node.js)              │
│                                            │
│ ┌────────────────────────────────────┐    │
│ │ 1️⃣ Next.js App Router              │    │
│ │    (ファイルシステムルーティング)    │    │
│ │                                    │    │
│ │  リクエストパス: /about             │    │
│ │         ⬇️                          │    │
│ │  ファイルシステムスキャン             │    │
│ │  app/about/page.tsx を探す          │    │
│ └────────────────────────────────────┘    │
│                  ⬇️                        │
│ ┌────────────────────────────────────┐    │
│ │ 2️⃣ ファイル構造の解析               │    │
│ │                                    │    │
│ │  app/                              │    │
│ │  ├── layout.tsx  ← ルートレイアウト │    │
│ │  └── about/                        │    │
│ │      └── page.tsx ← 対象ページ     │    │
│ │                                    │    │
│ │  レイアウトの階層:                  │    │
│ │  RootLayout > AboutPage            │    │
│ └────────────────────────────────────┘    │
│                  ⬇️                        │
│ ┌────────────────────────────────────┐    │
│ │ 3️⃣ React Server Components        │    │
│ │    (サーバー側でReactをレンダリング) │    │
│ │                                    │    │
│ │  - layout.tsx を実行               │    │
│ │  - about/page.tsx を実行           │    │
│ │  - HTMLを生成                      │    │
│ └────────────────────────────────────┘    │
│                  ⬇️                        │
│ ┌────────────────────────────────────┐    │
│ │ 4️⃣ HTML + メタデータ生成           │    │
│ │                                    │    │
│ │ <html>                             │    │
│ │   <body>                           │    │
│ │     <header>共通ヘッダー</header>   │    │
│ │     <main>Aboutページ</main>       │    │
│ │     <footer>共通フッター</footer>   │    │
│ │   </body>                          │    │
│ │ </html>                            │    │
│ └────────────────────────────────────┘    │
└────────────────────────────────────────────┘
                  ⬇️
         HTTP Response (HTML)
                  ⬇️
┌────────────────────────────────────────────┐
│ 🌐 Browser                                │
│                                            │
│ HTMLを受信してレンダリング                   │
│ - CSSを適用                                │
│ - JavaScriptバンドルをロード                │
│ - (クライアントコンポーネントがあれば)       │
│   Hydration実行                            │
└────────────────────────────────────────────┘
```

### ファイルとURLの対応関係

```
app/
├── page.tsx                    → /
├── about/
│   └── page.tsx                → /about
├── blog/
│   ├── page.tsx                → /blog
│   └── [slug]/
│       └── page.tsx            → /blog/[任意の文字列]
│                                  例: /blog/hello-world
├── dashboard/
│   ├── layout.tsx              → /dashboard/* に適用されるレイアウト
│   ├── page.tsx                → /dashboard
│   ├── settings/
│   │   └── page.tsx            → /dashboard/settings
│   └── profile/
│       └── page.tsx            → /dashboard/profile
└── api/
    └── users/
        └── route.ts            → /api/users (APIエンドポイント)

処理の流れ:
┌─────────────────────┐
│ ユーザーのリクエスト  │
│ GET /blog/my-post   │
└─────────────────────┘
         ⬇️
┌─────────────────────┐
│ Next.js Router      │
│ パターンマッチング   │
└─────────────────────┘
         ⬇️
    /blog/[slug]
    ⬆️ このパターンに一致
         ⬇️
┌─────────────────────┐
│ app/blog/[slug]/    │
│     page.tsx        │
│ を実行              │
│ params.slug =       │
│   "my-post"         │
└─────────────────────┘
```

### 特殊ファイルの役割

Next.jsのApp Routerは、特定のファイル名に特別な意味を持たせています：

```
┌──────────────────────────────────────────────────┐
│ ファイル名        │ 役割                         │
├──────────────────────────────────────────────────┤
│ page.tsx          │ そのルートのメインコンテンツ  │
│                   │ これがないとURLは有効にならない│
├──────────────────────────────────────────────────┤
│ layout.tsx        │ 子ルートを囲むレイアウト      │
│                   │ 複数ページで共有される        │
├──────────────────────────────────────────────────┤
│ loading.tsx       │ ローディング中のUI            │
│                   │ Suspense境界を自動生成        │
├──────────────────────────────────────────────────┤
│ error.tsx         │ エラー発生時のUI              │
│                   │ Error Boundaryを自動生成      │
├──────────────────────────────────────────────────┤
│ not-found.tsx     │ 404エラーのUI                │
├──────────────────────────────────────────────────┤
│ route.ts          │ APIエンドポイント             │
│                   │ GET, POST等のHTTPメソッド処理 │
└──────────────────────────────────────────────────┘

実行順序（ネストされたルートの場合）:
app/
├── layout.tsx           ← 1️⃣ ルートレイアウト（全ページ共通）
└── dashboard/
    ├── layout.tsx       ← 2️⃣ Dashboardレイアウト
    └── settings/
        └── page.tsx     ← 3️⃣ 実際のページコンテンツ

レンダリング結果:
<RootLayout>           ← app/layout.tsx
  <DashboardLayout>    ← app/dashboard/layout.tsx
    <SettingsPage />   ← app/dashboard/settings/page.tsx
  </DashboardLayout>
</RootLayout>
```

### どこで何が実行されるか

```
【ファイルベースルーティング】

☁️  サーバー側（Node.js + Next.js）で実行:
┌─────────────────────────────────────────┐
│ - ファイルシステムのスキャン              │
│   (Node.js fs module)                   │
│ - URLパターンのマッチング                │
│   (Next.js Router)                      │
│ - 対応するpage.tsxの特定                 │
│ - layout.tsxの階層構造の解析             │
│ - サーバーコンポーネントのレンダリング    │
│   (React Server Components)             │
└─────────────────────────────────────────┘

🌐 ブラウザ側で実行:
┌─────────────────────────────────────────┐
│ - 受信したHTMLの表示                     │
│   (Browser Rendering Engine)            │
│ - クライアントコンポーネントがあれば:     │
│   - JavaScriptのダウンロード             │
│   - Hydration                           │
│   - イベントハンドラの有効化              │
└─────────────────────────────────────────┘

💡 ポイント:
ルーティングの判定自体はサーバー側で行われる
ブラウザはすでに適切なページのHTMLを受け取る
```

## ✅ メリット

1. **設定不要のルーティング**
   - ファイルを作るだけで自動的にルートが生成される
   - `routes.ts`のような設定ファイル不要

2. **直感的なURL構造**
   - ファイル構造がそのままURLになる
   - コードの場所が一目瞭然

3. **レイアウトの共有が簡単**
   - `layout.tsx`で複数ページの共通部分を定義
   - ネストしたレイアウトで柔軟な構成

4. **自動的なコード分割**
   - 各ページのコードは自動的に分割される
   - 必要なページのコードだけがロードされる

5. **型安全**
   - TypeScriptでパラメータの型が自動推論される

## ⚠️ デメリット

1. **ファイル名の制約**
   - `page.tsx`、`layout.tsx`など、決められた名前を使う必要がある
   - 自由な命名ができない

2. **学習コスト**
   - React Routerなど従来のルーターとは概念が異なる
   - 特殊ファイルの役割を覚える必要がある

3. **柔軟性の制限**
   - 動的なルーティングの設定に制約がある
   - 複雑なルーティングロジックは実装しづらい

4. **Pages Routerとの混在**
   - 古いPages Router（pages/ディレクトリ）との違いに注意
   - 移行時は両方の知識が必要

## 🛠️ ハンズオン

### 1. 基本的なルーティングを作成

プロジェクトのルートディレクトリで作業します：

```bash
# Step 01で作成したプロジェクトを使用
cd step-01-csr-demo

# 開発サーバーを起動（まだの場合）
npm run dev
```

### 2. Aboutページを作成

```bash
# aboutディレクトリとpage.tsxを作成
mkdir -p app/about
```

`app/about/page.tsx`を作成：

```tsx
'use client'

export default function AboutPage() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <div className="max-w-2xl">
        <h1 className="text-4xl font-bold mb-6">About Us</h1>
        <p className="text-lg text-gray-700 mb-4">
          これは /about ページです。
        </p>
        <div className="bg-blue-50 p-6 rounded-lg">
          <h2 className="text-2xl font-semibold mb-4">💡 仕組み</h2>
          <ul className="list-disc list-inside space-y-2">
            <li>このファイルは <code className="bg-white px-2 py-1">app/about/page.tsx</code> に配置</li>
            <li>自動的に <code className="bg-white px-2 py-1">/about</code> URLでアクセス可能に</li>
            <li>ルーティング設定ファイルは不要</li>
            <li><code className="bg-white px-2 py-1">'use client'</code> を使ってクライアントコンポーネントとして動作</li>
          </ul>
        </div>
      </div>
    </main>
  )
}
```

ブラウザで `http://localhost:3000/about` にアクセスして確認します。

### 3. Blogページを作成

```bash
mkdir -p app/blog
```

`app/blog/page.tsx`を作成：

```tsx
'use client'

export default function BlogPage() {
  const posts = [
    { id: 1, title: 'Next.jsを始めよう', date: '2024-01-01' },
    { id: 2, title: 'App Routerの使い方', date: '2024-01-05' },
    { id: 3, title: 'Server Componentsとは', date: '2024-01-10' },
  ]

  return (
    <main className="flex min-h-screen flex-col items-center p-24">
      <div className="max-w-4xl w-full">
        <h1 className="text-4xl font-bold mb-8">Blog</h1>

        <div className="space-y-4">
          {posts.map((post) => (
            <article
              key={post.id}
              className="border border-gray-200 rounded-lg p-6 hover:shadow-md transition"
            >
              <h2 className="text-2xl font-semibold mb-2">{post.title}</h2>
              <p className="text-gray-600">{post.date}</p>
            </article>
          ))}
        </div>

        <div className="mt-8 bg-green-50 p-6 rounded-lg">
          <h3 className="text-xl font-semibold mb-3">🗂️ ファイル構造</h3>
          <pre className="bg-white p-4 rounded overflow-x-auto">
{`app/
├── page.tsx           → /
├── about/
│   └── page.tsx       → /about
└── blog/
    └── page.tsx       → /blog (このページ)`}
          </pre>
        </div>
      </div>
    </main>
  )
}
```

`http://localhost:3000/blog` でアクセスできることを確認します。

### 4. 共通レイアウトを作成

ルートレイアウト（`app/layout.tsx`）を編集して、ナビゲーションを追加します：

```tsx
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";
import Navigation from './components/Navigation'

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "Next.js ハンズオン",
  description: "Next.jsを学ぶハンズオン教材",
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="ja">
      <body className={inter.className}>
        <Navigation />
        {children}
      </body>
    </html>
  );
}
```

### 5. ナビゲーションコンポーネントを作成

```bash
mkdir -p app/components
```

`app/components/Navigation.tsx`を作成：

```tsx
'use client'

import Link from 'next/link'
import { usePathname } from 'next/navigation'

export default function Navigation() {
  const pathname = usePathname()

  const links = [
    { href: '/', label: 'Home' },
    { href: '/about', label: 'About' },
    { href: '/blog', label: 'Blog' },
  ]

  return (
    <nav className="bg-gray-800 text-white">
      <div className="max-w-7xl mx-auto px-4">
        <div className="flex items-center justify-between h-16">
          <div className="flex items-center space-x-4">
            {links.map((link) => {
              const isActive = pathname === link.href
              return (
                <Link
                  key={link.href}
                  href={link.href}
                  className={`px-3 py-2 rounded-md text-sm font-medium transition ${
                    isActive
                      ? 'bg-gray-900 text-white'
                      : 'text-gray-300 hover:bg-gray-700 hover:text-white'
                  }`}
                >
                  {link.label}
                </Link>
              )
            })}
          </div>
        </div>
      </div>

      <div className="bg-gray-900 px-4 py-2">
        <p className="text-xs text-gray-400">
          💡 現在のパス: <code className="bg-gray-800 px-2 py-1">{pathname}</code>
          （クライアント側で取得）
        </p>
      </div>
    </nav>
  )
}
```

これで、全ページに共通のナビゲーションが表示されます。

### 6. ネストされたレイアウトを試す

Dashboardセクション用のレイアウトを作成します：

```bash
mkdir -p app/dashboard
```

`app/dashboard/layout.tsx`を作成：

```tsx
'use client'

import Link from 'next/link'
import { usePathname } from 'next/navigation'

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  const pathname = usePathname()

  const dashboardLinks = [
    { href: '/dashboard', label: 'Overview' },
    { href: '/dashboard/settings', label: 'Settings' },
    { href: '/dashboard/profile', label: 'Profile' },
  ]

  return (
    <div className="flex min-h-screen">
      {/* サイドバー */}
      <aside className="w-64 bg-gray-100 p-6">
        <h2 className="text-2xl font-bold mb-6">Dashboard</h2>
        <nav className="space-y-2">
          {dashboardLinks.map((link) => {
            const isActive = pathname === link.href
            return (
              <Link
                key={link.href}
                href={link.href}
                className={`block px-4 py-2 rounded ${
                  isActive
                    ? 'bg-blue-500 text-white'
                    : 'text-gray-700 hover:bg-gray-200'
                }`}
              >
                {link.label}
              </Link>
            )
          })}
        </nav>

        <div className="mt-8 p-4 bg-white rounded text-sm">
          <p className="font-semibold mb-2">🎨 レイアウトの階層</p>
          <pre className="text-xs overflow-x-auto">
{`RootLayout
└─ DashboardLayout
   └─ Page`}
          </pre>
        </div>
      </aside>

      {/* メインコンテンツ */}
      <main className="flex-1 p-8">
        {children}
      </main>
    </div>
  )
}
```

`app/dashboard/page.tsx`を作成：

```tsx
'use client'

export default function DashboardPage() {
  return (
    <div>
      <h1 className="text-3xl font-bold mb-6">Dashboard Overview</h1>
      <div className="grid grid-cols-3 gap-4">
        {[1, 2, 3].map((i) => (
          <div key={i} className="bg-white p-6 rounded-lg shadow">
            <h3 className="text-lg font-semibold">カード {i}</h3>
            <p className="text-gray-600 mt-2">データ表示エリア</p>
          </div>
        ))}
      </div>
    </div>
  )
}
```

`app/dashboard/settings/page.tsx`を作成：

```bash
mkdir -p app/dashboard/settings
```

```tsx
'use client'

import { useState } from 'react'

export default function SettingsPage() {
  const [notifications, setNotifications] = useState(true)

  return (
    <div>
      <h1 className="text-3xl font-bold mb-6">Settings</h1>

      <div className="bg-white p-6 rounded-lg shadow max-w-2xl">
        <div className="space-y-4">
          <div className="flex items-center justify-between">
            <div>
              <h3 className="font-semibold">通知を受け取る</h3>
              <p className="text-sm text-gray-600">新着情報をメールで受け取ります</p>
            </div>
            <button
              onClick={() => setNotifications(!notifications)}
              className={`relative inline-flex h-6 w-11 items-center rounded-full transition ${
                notifications ? 'bg-blue-600' : 'bg-gray-200'
              }`}
            >
              <span
                className={`inline-block h-4 w-4 transform rounded-full bg-white transition ${
                  notifications ? 'translate-x-6' : 'translate-x-1'
                }`}
              />
            </button>
          </div>
        </div>
      </div>

      <div className="mt-6 bg-purple-50 p-4 rounded">
        <p className="text-sm">
          💡 このページは <code className="bg-white px-2">/dashboard</code> レイアウト内に表示されています
        </p>
      </div>
    </div>
  )
}
```

`http://localhost:3000/dashboard` でアクセスして、左側のナビゲーションを試してみてください。

### 7. ファイル構造の確認

最終的なファイル構造：

```
app/
├── layout.tsx              ← 全ページ共通（ヘッダーナビゲーション）
├── page.tsx                ← / (ホーム)
├── about/
│   └── page.tsx            ← /about
├── blog/
│   └── page.tsx            ← /blog
├── dashboard/
│   ├── layout.tsx          ← Dashboard専用レイアウト
│   ├── page.tsx            ← /dashboard
│   └── settings/
│       └── page.tsx        ← /dashboard/settings
└── components/
    └── Navigation.tsx
```

## 🔍 重要な概念の整理

### レイアウトのネスト

```
URL: /dashboard/settings にアクセスした場合

実行される順序:
1️⃣ app/layout.tsx (RootLayout)
    ↓ children として渡される
2️⃣ app/dashboard/layout.tsx (DashboardLayout)
    ↓ children として渡される
3️⃣ app/dashboard/settings/page.tsx (SettingsPage)

レンダリング結果:
<RootLayout>
  <Navigation />
  <DashboardLayout>
    <Sidebar />
    <SettingsPage />
  </DashboardLayout>
</RootLayout>
```

### page.tsx の重要性

```
❌ これだけではルートにならない:
app/dashboard/layout.tsx

✅ page.tsx があって初めてルートになる:
app/dashboard/
├── layout.tsx    ← レイアウト（任意）
└── page.tsx      ← 必須！これがないと /dashboard は404
```

### どこで何が決まるか

| 何が | どこで決まるか | 担当 |
|------|-------------|------|
| URLとファイルの対応 | ビルド時 | Next.js |
| どのpage.tsxを使うか | リクエスト時 | Next.js Server |
| レイアウトの階層 | ファイル構造 | 開発者 |
| ページの内容 | page.tsx | 開発者 |

## 📝 振り返りクイズ

1. `app/products/new/page.tsx` はどのURLに対応しますか？
2. `layout.tsx` と `page.tsx` の違いは何ですか？
3. ネストされたレイアウトで、親レイアウトに子ページのコンテンツを渡すプロップスは何ですか？
4. ルートとして有効になるために、最低限必要なファイルは何ですか？

<details>
<summary>解答例を見る</summary>

1. `/products/new`。ファイルパスがそのままURLパスになります。

2. `layout.tsx`は複数のページで共有されるUI（ヘッダー、サイドバーなど）を定義し、`page.tsx`は特定のURLのメインコンテンツを定義します。`page.tsx`がないとそのパスはルートとして有効になりません。

3. `children` プロップス。親レイアウトは `{children}` の位置に子コンポーネント（子レイアウトまたはページ）をレンダリングします。

4. `page.tsx`。レイアウトは任意ですが、`page.tsx`がないとそのパスはルートになりません。

</details>

## 🎯 練習課題

以下の構造を持つページを作成してみましょう：

1. **製品一覧ページ**: `/products`
   - 3つの仮想的な製品を表示

2. **製品詳細ページ**: `/products/1`、`/products/2` など
   - 今は個別にファイルを作成（次のステップで動的ルートを学びます）

3. **製品専用レイアウト**: `/products/*` 全体に適用
   - サイドバーを表示
   - カテゴリーリンクを含める

<details>
<summary>ヒント</summary>

```
app/
└── products/
    ├── layout.tsx       ← 製品セクション専用レイアウト
    ├── page.tsx         ← /products (一覧)
    ├── 1/
    │   └── page.tsx     ← /products/1
    └── 2/
        └── page.tsx     ← /products/2
```

</details>

## 🚀 次のステップ

このステップでは、Next.jsのファイルベースルーティングとレイアウトシステムを学びました。

次の[Step 03: クライアントコンポーネントの詳細](step-03-client-components.md)では、`'use client'`を使ったインタラクティブなコンポーネントの作成について深掘りします。

---

**ポイントのまとめ**
- ✅ ファイル構造がそのままURLになる（ゼロコンフィグ）
- ✅ `page.tsx`でルートを定義、`layout.tsx`で共通UIを定義
- ✅ レイアウトはネスト可能で、`children`プロップスで子を受け取る
- ✅ ルーティング判定はサーバー側で実行される
- ✅ 自動的なコード分割で最適化される
