# Step 05: 動的ルーティング

## 📋 このステップで学ぶこと

- 動的セグメント `[param]` の使い方
- URLパラメータの取得方法
- 複数の動的セグメント
- Catch-all ルートとOptional catch-all ルート

## 🎯 目的とユースケース

### 目的
- 同じテンプレートで複数のページを生成する
- URLからパラメータを取得してコンテンツを動的に変更する
- 柔軟なルーティング構造を実現する

### ユースケース

1. **ブログ記事の詳細ページ**
   - `/blog/post-1`、`/blog/post-2` など
   - 同じレイアウトで異なるコンテンツ

2. **商品詳細ページ**
   - `/products/123`、`/products/456` など
   - 商品IDに基づいてデータを表示

3. **ユーザープロフィール**
   - `/users/john`、`/users/alice` など
   - ユーザー名やIDでページを特定

4. **カテゴリとサブカテゴリ**
   - `/categories/electronics/phones`
   - 階層的なURL構造

## 🏗️ 技術的原理：動的ルーティングの仕組み

### ファイルとURLのマッピング

```
【動的セグメントの命名規則】

app/
├── blog/
│   └── [slug]/
│       └── page.tsx        → /blog/* (任意の文字列)
│
│       URL例:
│       /blog/hello-world   → slug = "hello-world"
│       /blog/nextjs-tips   → slug = "nextjs-tips"
│       /blog/123           → slug = "123"

├── products/
│   └── [id]/
│       └── page.tsx        → /products/* (任意の文字列)
│
│       URL例:
│       /products/1         → id = "1"
│       /products/abc       → id = "abc"

└── shop/
    └── [...slug]/
        └── page.tsx        → /shop/* (複数セグメント)

        URL例:
        /shop/clothes       → slug = ["clothes"]
        /shop/clothes/mens  → slug = ["clothes", "mens"]
        /shop/a/b/c/d       → slug = ["a", "b", "c", "d"]
```

### リクエストから表示までの完全なフロー

```
【例: /blog/hello-world へのアクセス】

1️⃣ ユーザーのリクエスト
┌────────────────────────────────────────┐
│ 🌐 Browser                            │
│                                        │
│ GET /blog/hello-world                 │
└────────────────────────────────────────┘
            ⬇️ HTTP Request
┌────────────────────────────────────────┐
│ ☁️  Next.js Server (Node.js)          │
│                                        │
│ ┌────────────────────────────────┐    │
│ │ 1. Router がパスを解析          │    │
│ │                                │    │
│ │ /blog/hello-world              │    │
│ │   ↓                            │    │
│ │ パターンマッチング              │    │
│ │   ↓                            │    │
│ │ /blog/[slug] に一致            │    │
│ └────────────────────────────────┘    │
│                                        │
│ ┌────────────────────────────────┐    │
│ │ 2. パラメータの抽出             │    │
│ │                                │    │
│ │ [slug] = "hello-world"         │    │
│ │   ↓                            │    │
│ │ params オブジェクトを作成       │    │
│ │ { slug: "hello-world" }        │    │
│ └────────────────────────────────┘    │
│                                        │
│ ┌────────────────────────────────┐    │
│ │ 3. page.tsxコンポーネント実行   │    │
│ │                                │    │
│ │ function Page({ params }) {    │    │
│ │   // params.slug が利用可能    │    │
│ │   return <div>{params.slug}</div>│  │
│ │ }                              │    │
│ └────────────────────────────────┘    │
│                                        │
│ ┌────────────────────────────────┐    │
│ │ 4. HTMLの生成                  │    │
│ │                                │    │
│ │ <html>                         │    │
│ │   <body>                       │    │
│ │     <div>hello-world</div>     │    │
│ │   </body>                      │    │
│ │ </html>                        │    │
│ └────────────────────────────────┘    │
└────────────────────────────────────────┘
            ⬇️ HTTP Response
┌────────────────────────────────────────┐
│ 🌐 Browser                            │
│                                        │
│ HTMLを受信・表示                        │
│ JavaScriptをロード                     │
│ (クライアントコンポーネントがあれば)     │
└────────────────────────────────────────┘
```

### パラメータの型と取得方法

```
Next.js 15 (App Router)のパラメータ取得:

┌──────────────────────────────────────┐
│ サーバーコンポーネント                 │
├──────────────────────────────────────┤
│ export default function Page({       │
│   params,                            │
│   searchParams                       │
│ }: {                                 │
│   params: { slug: string }           │
│   searchParams: { [key: string]: string }│
│ }) {                                 │
│   // params.slug でアクセス          │
│ }                                    │
│                                      │
│ 実行場所: ☁️  サーバー側               │
└──────────────────────────────────────┘

┌──────────────────────────────────────┐
│ クライアントコンポーネント              │
├──────────────────────────────────────┤
│ 'use client'                         │
│                                      │
│ import { useParams, useSearchParams }│
│                                      │
│ export default function Page() {    │
│   const params = useParams()        │
│   const searchParams = useSearchParams()│
│   // params.slug でアクセス          │
│ }                                    │
│                                      │
│ 実行場所: 🌐 ブラウザ側                │
└──────────────────────────────────────┘
```

### Catch-all ルートの詳細

```
【通常の動的セグメント vs Catch-all】

┌─────────────────────────────────────┐
│ [slug]  (単一セグメント)             │
├─────────────────────────────────────┤
│ /blog/hello        ✅ OK            │
│ /blog/hello/world  ❌ 404           │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ [...slug]  (Catch-all)              │
├─────────────────────────────────────┤
│ /blog              ❌ 404           │
│ /blog/hello        ✅ OK            │
│ /blog/hello/world  ✅ OK            │
│ /blog/a/b/c/d      ✅ OK            │
│                                     │
│ params.slug = string[]              │
│ 配列で渡される                       │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ [[...slug]]  (Optional Catch-all)   │
├─────────────────────────────────────┤
│ /blog              ✅ OK (slug=[])  │
│ /blog/hello        ✅ OK            │
│ /blog/hello/world  ✅ OK            │
│                                     │
│ ルート自体もマッチする               │
└─────────────────────────────────────┘
```

## ✅ メリット

1. **DRY原則（Don't Repeat Yourself）**
   - 1つのテンプレートで無数のページ
   - コードの重複を避ける

2. **スケーラブル**
   - 新しいコンテンツの追加が容易
   - ファイルを増やす必要がない

3. **型安全**
   - TypeScriptでパラメータの型を定義できる
   - コンパイル時にエラーを検出

4. **SEO対応**
   - 各URLは独立したページとして認識される
   - 動的でも静的生成が可能（Step 10で学習）

## ⚠️ デメリット

1. **404ハンドリングが必要**
   - 存在しないIDへのアクセス処理
   - not-found.tsxの実装が必要

2. **バリデーションが必要**
   - パラメータの形式チェック
   - 不正な値への対応

3. **パフォーマンス考慮**
   - すべてのパターンを事前レンダリングできない
   - 動的な場合はサーバー負荷

## 🛠️ ハンズオン

### 1. 基本的な動的ルート

`app/blog/[slug]/page.tsx`を作成：

```bash
mkdir -p app/blog/[slug]
```

```tsx
'use client'

import { useParams } from 'next/navigation'
import { useEffect, useState } from 'react'

interface Post {
  id: number
  title: string
  body: string
}

export default function BlogPostPage() {
  const params = useParams()
  const slug = params.slug as string

  const [post, setPost] = useState<Post | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    // 実際のアプリではslugをIDに変換する処理が必要
    const postId = slug.split('-').pop() // "hello-world-1" → "1"

    fetch(`https://jsonplaceholder.typicode.com/posts/${postId}`)
      .then((res) => res.json())
      .then((data) => {
        setPost(data)
        setLoading(false)
      })
      .catch(() => setLoading(false))
  }, [slug])

  if (loading) {
    return <div className="p-8">読み込み中...</div>
  }

  if (!post) {
    return <div className="p-8">記事が見つかりません</div>
  }

  return (
    <main className="max-w-4xl mx-auto p-8">
      <article className="bg-white rounded-lg shadow-md p-8">
        <h1 className="text-4xl font-bold mb-4">{post.title}</h1>
        <div className="text-gray-700 leading-relaxed">{post.body}</div>
      </article>

      <div className="mt-6 p-4 bg-blue-50 rounded">
        <p className="font-semibold">📊 パラメータ情報:</p>
        <ul className="mt-2 space-y-1 text-sm">
          <li>URL: <code className="bg-white px-2">/blog/{slug}</code></li>
          <li>params.slug: <code className="bg-white px-2">{slug}</code></li>
          <li>投稿ID: <code className="bg-white px-2">{post.id}</code></li>
        </ul>
      </div>
    </main>
  )
}
```

### 2. ブログ一覧ページ

`app/blog/page.tsx`を作成：

```tsx
'use client'

import Link from 'next/link'
import { useEffect, useState } from 'react'

interface Post {
  id: number
  title: string
  body: string
}

export default function BlogPage() {
  const [posts, setPosts] = useState<Post[]>([])

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts?_limit=10')
      .then((res) => res.json())
      .then((data) => setPosts(data))
  }, [])

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">ブログ記事一覧</h1>

      <div className="space-y-4">
        {posts.map((post) => (
          <Link
            key={post.id}
            href={`/blog/post-${post.id}`}
            className="block p-6 bg-white rounded-lg shadow hover:shadow-md transition"
          >
            <h2 className="text-2xl font-semibold mb-2">{post.title}</h2>
            <p className="text-gray-600 line-clamp-2">{post.body}</p>
          </Link>
        ))}
      </div>

      <div className="mt-8 p-4 bg-green-50 rounded">
        <p className="font-semibold">🔗 動的ルーティング:</p>
        <p className="mt-2 text-sm">
          各記事のリンク先は <code className="bg-white px-2">/blog/[slug]</code> パターンにマッチします
        </p>
      </div>
    </main>
  )
}
```

### 3. 複数パラメータの使用

`app/products/[category]/[id]/page.tsx`を作成：

```bash
mkdir -p app/products/[category]/[id]
```

```tsx
'use client'

import { useParams } from 'next/navigation'

export default function ProductPage() {
  const params = useParams()
  const { category, id } = params as { category: string; id: string }

  return (
    <main className="max-w-4xl mx-auto p-8">
      <div className="bg-white rounded-lg shadow-md p-8">
        <h1 className="text-4xl font-bold mb-6">商品詳細</h1>

        <div className="space-y-4">
          <div className="p-4 bg-gray-50 rounded">
            <p className="text-sm text-gray-600">カテゴリ</p>
            <p className="text-2xl font-semibold">{category}</p>
          </div>

          <div className="p-4 bg-gray-50 rounded">
            <p className="text-sm text-gray-600">商品ID</p>
            <p className="text-2xl font-semibold">{id}</p>
          </div>
        </div>

        <div className="mt-6 p-4 bg-purple-50 rounded">
          <p className="font-semibold">🎯 URLパターン:</p>
          <code className="block mt-2 bg-white p-2 rounded">
            /products/[category]/[id]
          </code>
          <p className="mt-2 text-sm">例:</p>
          <ul className="mt-1 text-sm space-y-1">
            <li>• /products/electronics/123</li>
            <li>• /products/clothes/abc</li>
            <li>• /products/books/xyz</li>
          </ul>
        </div>
      </div>
    </main>
  )
}
```

### 4. Catch-all ルート

`app/docs/[[...slug]]/page.tsx`を作成：

```bash
mkdir -p app/docs/[[...slug]]
```

```tsx
'use client'

import { useParams } from 'next/navigation'

export default function DocsPage() {
  const params = useParams()
  const slug = params.slug as string[] | undefined

  const path = slug ? slug.join('/') : 'home'
  const breadcrumbs = slug || ['home']

  return (
    <main className="max-w-4xl mx-auto p-8">
      <div className="bg-white rounded-lg shadow-md p-8">
        <nav className="mb-6 text-sm">
          <ol className="flex items-center space-x-2 text-gray-600">
            {breadcrumbs.map((crumb, index) => (
              <li key={index} className="flex items-center">
                {index > 0 && <span className="mx-2">/</span>}
                <span className="capitalize">{crumb}</span>
              </li>
            ))}
          </ol>
        </nav>

        <h1 className="text-4xl font-bold mb-6">ドキュメント</h1>

        <div className="prose max-w-none">
          <p className="text-lg">現在のパス: <code>{path}</code></p>
        </div>

        <div className="mt-8 p-4 bg-yellow-50 rounded">
          <p className="font-semibold">✨ Optional Catch-all ルート:</p>
          <code className="block mt-2 bg-white p-2 rounded">
            [[...slug]]
          </code>
          <p className="mt-3 text-sm">このルートがマッチするURL:</p>
          <ul className="mt-2 text-sm space-y-1">
            <li>• /docs → slug = undefined</li>
            <li>• /docs/getting-started → slug = ["getting-started"]</li>
            <li>• /docs/api/reference → slug = ["api", "reference"]</li>
            <li>• /docs/a/b/c/d → slug = ["a", "b", "c", "d"]</li>
          </ul>
        </div>
      </div>

      <div className="mt-6 grid grid-cols-2 gap-4">
        <a
          href="/docs/getting-started"
          className="p-4 bg-blue-50 rounded hover:bg-blue-100 transition"
        >
          <h3 className="font-semibold">Getting Started</h3>
          <p className="text-sm text-gray-600">基本的な使い方</p>
        </a>
        <a
          href="/docs/api/reference"
          className="p-4 bg-blue-50 rounded hover:bg-blue-100 transition"
        >
          <h3 className="font-semibold">API Reference</h3>
          <p className="text-sm text-gray-600">APIドキュメント</p>
        </a>
      </div>
    </main>
  )
}
```

### 5. searchParamsの使用

`app/search/page.tsx`を作成：

```bash
mkdir -p app/search
```

```tsx
'use client'

import { useSearchParams } from 'next/navigation'
import { useState } from 'react'

export default function SearchPage() {
  const searchParams = useSearchParams()
  const query = searchParams.get('q') || ''
  const category = searchParams.get('category') || 'all'

  const [searchInput, setSearchInput] = useState(query)

  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault()
    const params = new URLSearchParams()
    if (searchInput) params.set('q', searchInput)
    if (category !== 'all') params.set('category', category)
    window.history.pushState({}, '', `/search?${params.toString()}`)
  }

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">検索</h1>

      <form onSubmit={handleSearch} className="mb-8">
        <div className="flex gap-2">
          <input
            type="text"
            value={searchInput}
            onChange={(e) => setSearchInput(e.target.value)}
            placeholder="検索キーワード"
            className="flex-1 px-4 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
          <button
            type="submit"
            className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-6 rounded"
          >
            検索
          </button>
        </div>
      </form>

      <div className="bg-white rounded-lg shadow-md p-6">
        <h2 className="text-2xl font-semibold mb-4">検索結果</h2>
        {query ? (
          <p>「{query}」の検索結果（カテゴリ: {category}）</p>
        ) : (
          <p className="text-gray-500">検索キーワードを入力してください</p>
        )}
      </div>

      <div className="mt-6 p-4 bg-green-50 rounded">
        <p className="font-semibold">🔍 クエリパラメータ:</p>
        <ul className="mt-2 text-sm space-y-1">
          <li>q: <code className="bg-white px-2">{query || '(なし)'}</code></li>
          <li>category: <code className="bg-white px-2">{category}</code></li>
        </ul>
        <p className="mt-3 text-xs text-gray-600">
          URLは /search?q=...&category=... の形式
        </p>
      </div>
    </main>
  )
}
```

## 🔍 重要な概念の整理

### パラメータの種類

| 種類 | 構文 | 取得方法 | 例 |
|------|------|---------|-----|
| 動的セグメント | `[param]` | `params.param` | `/blog/[slug]` |
| Catch-all | `[...param]` | `params.param` (配列) | `/docs/[...slug]` |
| Optional Catch-all | `[[...param]]` | `params.param` (配列 or undefined) | `/docs/[[...slug]]` |
| クエリパラメータ | `?key=value` | `searchParams.get('key')` | `/search?q=test` |

## 📝 振り返りクイズ

1. `[slug]` と `[...slug]` の違いは何ですか？
2. クライアントコンポーネントでパラメータを取得するフックは何ですか？
3. `/blog/hello/world` にマッチするファイル構造を2つ答えてください
4. Optional Catch-allルート `[[...slug]]` の特徴は何ですか？

<details>
<summary>解答例を見る</summary>

1. `[slug]`は単一セグメント（`/blog/hello`）のみマッチ。`[...slug]`は複数セグメント（`/blog/hello/world`など）にマッチし、配列で渡されます。

2. `useParams()`でパスパラメータ、`useSearchParams()`でクエリパラメータを取得します。

3. ①`app/blog/[slug]/[id]/page.tsx` ②`app/blog/[...slug]/page.tsx`

4. ルート自体にもマッチする点。`/docs`も`/docs/getting-started`も同じコンポーネントで処理できます。パラメータがない場合は`undefined`になります。

</details>

## 🎯 練習課題

以下の機能を実装してみましょう：

1. **ユーザープロフィールページ**
   - `/users/[username]` でアクセス
   - 存在しないユーザーは404表示

2. **カテゴリフィルター**
   - `/shop/[...categories]` でネストされたカテゴリ
   - パンくずリストを表示

3. **ページネーション**
   - `/posts?page=2&limit=10` でページ番号と件数を制御
   - 前へ・次へボタンを実装

## 🚀 次のステップ

このステップでは、動的ルーティングとパラメータの取得方法を学びました。

次の[Step 06: クライアントサイドナビゲーション](step-06-navigation.md)では、`Link`コンポーネントと`useRouter`を使ったページ遷移について学びます。

---

**ポイントのまとめ**
- ✅ `[param]`でファイル名を囲むと動的ルートになる
- ✅ `useParams()`でパラメータを取得（クライアント側）
- ✅ `[...param]`で複数セグメントをキャッチ
- ✅ `[[...param]]`でルート自体にもマッチ
- ✅ クエリパラメータは`useSearchParams()`で取得
