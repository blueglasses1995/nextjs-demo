# Step 08: サーバーコンポーネント基礎

## 📋 このステップで学ぶこと

- サーバーコンポーネント（React Server Components）とは何か
- クライアントコンポーネントとの違い
- サーバー側でのデータフェッチング
- async/awaitを使ったコンポーネント

## 🎯 目的とユースケース

### 目的
- サーバー側でHTMLを生成し、高速な初回表示を実現する
- JavaScriptバンドルサイズを削減する
- SEO対策を強化する
- データベースやAPIへの直接アクセス

### ユースケース

1. **静的コンテンツの表示**
   - ブログ記事、ドキュメント
   - 初回から完全なHTMLが必要

2. **データベース直接アクセス**
   - ユーザーに見せたくないAPIキー
   - バックエンドリソースへの直接接続

3. **SEO重視のページ**
   - 商品詳細ページ
   - ランディングページ

4. **大きなライブラリの使用**
   - Markdown パーサー
   - 画像処理ライブラリ
   - （クライアントに送らない）

## 🏗️ 技術的原理：サーバーコンポーネントの仕組み

### サーバーコンポーネント vs クライアントコンポーネント

```
【サーバーコンポーネント（デフォルト）】

ユーザーのリクエスト
      ⬇️
┌──────────────────────────────────────────┐
│ ☁️  Next.js Server (Vercel / Node.js)   │
│                                          │
│ ┌──────────────────────────────────┐    │
│ │ 1. コンポーネントを実行            │    │
│ │    (Node.js環境)                  │    │
│ │                                  │    │
│ │ async function ServerComponent() {│   │
│ │   const data = await fetch(...)  │    │
│ │   return <div>{data}</div>       │    │
│ │ }                                │    │
│ └──────────────────────────────────┘    │
│           ⬇️                             │
│ ┌──────────────────────────────────┐    │
│ │ 2. データベース/API呼び出し        │    │
│ │    (サーバー内部ネットワーク)      │    │
│ │                                  │    │
│ │ - 環境変数アクセス可能            │    │
│ │ - APIキーを安全に使用             │    │
│ │ - データベース直接接続             │    │
│ └──────────────────────────────────┘    │
│           ⬇️                             │
│ ┌──────────────────────────────────┐    │
│ │ 3. HTMLを生成                     │    │
│ │    (React Server Rendering)      │    │
│ │                                  │    │
│ │ <div>                            │    │
│ │   <h1>タイトル</h1>               │    │
│ │   <p>コンテンツ</p>               │    │
│ │ </div>                           │    │
│ │                                  │    │
│ │ 💡 完全なHTMLがレスポンスに含まれる│   │
│ └──────────────────────────────────┘    │
└──────────────────────────────────────────┘
      ⬇️ HTTP Response
┌──────────────────────────────────────────┐
│ 🌐 Browser                              │
│                                          │
│ - 完全なHTMLを即座に表示                  │
│ - JavaScriptなしでもコンテンツが見える    │
│ - SEOクローラーもコンテンツを認識         │
│ - 初回表示が高速                         │
└──────────────────────────────────────────┘


【クライアントコンポーネント ('use client')】

ユーザーのリクエスト
      ⬇️
┌──────────────────────────────────────────┐
│ ☁️  Next.js Server                      │
│                                          │
│ - 最小限のHTMLを生成                      │
│ - JavaScriptバンドルへの参照              │
│ - コンポーネントのコードは実行しない       │
└──────────────────────────────────────────┘
      ⬇️ HTTP Response (HTML + JS参照)
┌──────────────────────────────────────────┐
│ 🌐 Browser                              │
│                                          │
│ ┌──────────────────────────────────┐    │
│ │ 1. JavaScriptダウンロード          │    │
│ │ 2. Reactを実行                    │    │
│ │ 3. コンポーネントをレンダリング     │    │
│ │ 4. DOMを更新                      │    │
│ └──────────────────────────────────┘    │
│                                          │
│ - 初回表示が遅い                         │
│ - JavaScript必須                         │
│ - バンドルサイズが大きい                  │
│ - でもインタラクティブ                    │
└──────────────────────────────────────────┘
```

### サーバーコンポーネントの実行環境

```
【どこで何が実行されるか】

┌────────────────────────────────────────────┐
│ ☁️  Vercel / Node.js Server               │
│                                            │
│ ┌────────────────────────────────────┐    │
│ │ Next.js Runtime                    │    │
│ │                                    │    │
│ │ - React Server Components Engine   │    │
│ │ - Node.js APIs (fs, path, etc.)    │    │
│ │ - 環境変数 (process.env.*)          │    │
│ └────────────────────────────────────┘    │
│           ⬇️                               │
│ ┌────────────────────────────────────┐    │
│ │ データソースへのアクセス             │    │
│ │                                    │    │
│ │ - データベース (Postgres, MySQL)    │    │
│ │ - ファイルシステム                  │    │
│ │ - 内部API                          │    │
│ │ - 外部API (サーバー側から)          │    │
│ └────────────────────────────────────┘    │
│                                            │
│ 💡 ユーザーのブラウザには到達しない        │
│ 💡 セキュアな処理が可能                    │
└────────────────────────────────────────────┘
```

### async/await の使用

```
サーバーコンポーネントは非同期関数にできる:

// ✅ サーバーコンポーネント
export default async function Page() {
  const data = await fetch('https://api.example.com/data')
  const json = await data.json()

  return <div>{json.title}</div>
}

実行場所: ☁️  Next.js Server
処理タイミング: リクエストごと

// ❌ クライアントコンポーネント
'use client'
export default async function Page() {  // エラー！
  // クライアントコンポーネントは async にできない
}

代わりに useEffect でフェッチする必要がある
```

## ✅ メリット

1. **高速な初回表示**
   - サーバーで生成された完全なHTMLを即座に表示
   - JavaScriptのダウンロード・実行を待たない

2. **バンドルサイズの削減**
   - サーバーコンポーネントのコードはクライアントに送られない
   - 大きなライブラリを気にせず使用可能

3. **SEO最適化**
   - クローラーが完全なコンテンツを取得できる
   - メタタグも含まれる

4. **セキュリティ**
   - APIキーやシークレットを安全に使用
   - データベースへの直接アクセス

5. **データフェッチングの簡潔さ**
   - useEffectやuseStateが不要
   - async/awaitで直接データ取得

## ⚠️ デメリット

1. **インタラクティブ性なし**
   - useState、useEffectなどのフックは使えない
   - イベントハンドラも使えない

2. **ブラウザAPIへのアクセス不可**
   - window、documentは存在しない
   - localStorage、sessionStorageも使えない

3. **リクエストごとの実行**
   - ユーザーごとに毎回サーバーで実行される
   - サーバー負荷に注意（キャッシング戦略が重要）

4. **デバッグが難しい場合も**
   - サーバー側のログを確認する必要
   - ブラウザDevToolsでは見えない

## 🛠️ ハンズオン

### 1. 基本的なサーバーコンポーネント

`app/server-demo/page.tsx`を作成：

```bash
mkdir -p app/server-demo
```

```tsx
// 'use client' がない = サーバーコンポーネント

async function getPosts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5')
  if (!res.ok) throw new Error('Failed to fetch')
  return res.json()
}

export default async function ServerDemoPage() {
  const posts = await getPosts()

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">サーバーコンポーネントデモ</h1>

      <div className="bg-white rounded-lg shadow-md p-6 mb-6">
        <h2 className="text-2xl font-semibold mb-4">投稿一覧</h2>
        <div className="space-y-4">
          {posts.map((post: any) => (
            <article key={post.id} className="p-4 bg-gray-50 rounded">
              <h3 className="font-semibold text-lg mb-2">{post.title}</h3>
              <p className="text-gray-700 text-sm">{post.body}</p>
            </article>
          ))}
        </div>
      </div>

      <div className="bg-blue-50 border-l-4 border-blue-500 p-6">
        <h3 className="font-bold text-lg mb-3">⚙️ このページの特徴:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ <code className="bg-white px-2">'use client'</code> ディレクティブなし</li>
          <li>✅ <code className="bg-white px-2">async/await</code> が直接使える</li>
          <li>✅ サーバー側でデータ取得 → HTMLに含めて送信</li>
          <li>✅ クライアントのJavaScriptバンドルに含まれない</li>
          <li>✅ 初回から完全なコンテンツが表示される</li>
        </ul>
      </div>

      <div className="mt-6 bg-green-50 border-l-4 border-green-500 p-6">
        <h3 className="font-bold text-lg mb-3">🔍 確認方法:</h3>
        <ol className="list-decimal list-inside space-y-2 text-sm">
          <li>ブラウザでJavaScriptを無効にしてみる</li>
          <li>それでもコンテンツが表示される（サーバーレンダリング）</li>
          <li>ページのソースを表示（右クリック → ページのソースを表示）</li>
          <li>HTMLに投稿内容が含まれていることを確認</li>
        </ol>
      </div>
    </main>
  )
}
```

### 2. サーバーとクライアントの組み合わせ

`app/server-demo/components/LikeButton.tsx`を作成：

```bash
mkdir -p app/server-demo/components
```

```tsx
'use client'

import { useState } from 'react'

export default function LikeButton({ postId }: { postId: number }) {
  const [likes, setLikes] = useState(0)
  const [liked, setLiked] = useState(false)

  const handleLike = () => {
    setLikes(likes + (liked ? -1 : 1))
    setLiked(!liked)
  }

  return (
    <button
      onClick={handleLike}
      className={`px-4 py-2 rounded font-semibold transition ${
        liked
          ? 'bg-red-500 text-white'
          : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
      }`}
    >
      {liked ? '❤️' : '🤍'} {likes}
    </button>
  )
}
```

`app/server-demo/hybrid/page.tsx`を作成：

```bash
mkdir -p app/server-demo/hybrid
```

```tsx
// サーバーコンポーネント
import LikeButton from '../components/LikeButton'

async function getPosts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=3')
  return res.json()
}

export default async function HybridPage() {
  const posts = await getPosts()

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">
        サーバー + クライアントコンポーネント
      </h1>

      <div className="space-y-6">
        {posts.map((post: any) => (
          <article key={post.id} className="bg-white rounded-lg shadow-md p-6">
            <h2 className="text-2xl font-semibold mb-3">{post.title}</h2>
            <p className="text-gray-700 mb-4">{post.body}</p>

            {/* クライアントコンポーネント */}
            <LikeButton postId={post.id} />
          </article>
        ))}
      </div>

      <div className="mt-8 bg-purple-50 border-l-4 border-purple-500 p-6">
        <h3 className="font-bold text-lg mb-3">🎯 ハイブリッド構成:</h3>
        <div className="space-y-3 text-sm">
          <div>
            <p className="font-semibold">📄 このページ (サーバーコンポーネント):</p>
            <ul className="ml-4 mt-1 space-y-1">
              <li>• データフェッチング</li>
              <li>• 投稿内容の表示</li>
              <li>• SEO対応のHTML生成</li>
            </ul>
          </div>
          <div>
            <p className="font-semibold">🔘 LikeButton (クライアントコンポーネント):</p>
            <ul className="ml-4 mt-1 space-y-1">
              <li>• インタラクティブなUI</li>
              <li>• useState で状態管理</li>
              <li>• onClick イベントハンドラ</li>
            </ul>
          </div>
        </div>
      </div>

      <div className="mt-6 bg-yellow-50 border-l-4 border-yellow-500 p-6">
        <h3 className="font-bold text-lg mb-3">💡 ベストプラクティス:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ デフォルトはサーバーコンポーネント</li>
          <li>✅ インタラクティブな部分だけクライアントコンポーネント</li>
          <li>✅ できるだけ葉（leaf）でクライアントコンポーネントを使う</li>
          <li>✅ サーバーで取得したデータをpropsでクライアントに渡す</li>
        </ul>
      </div>
    </main>
  )
}
```

### 3. サーバー専用コードの使用

`app/server-demo/server-only/page.tsx`を作成：

```bash
mkdir -p app/server-demo/server-only
```

```tsx
// サーバーコンポーネント
// 実際の本番環境では server-only パッケージを使用することを推奨
// npm install server-only

async function getSecretData() {
  // 環境変数（サーバーでのみアクセス可能）
  const apiKey = process.env.SECRET_API_KEY || 'demo-key'

  // 実際のアプリではデータベースやAPIから取得
  return {
    serverTime: new Date().toISOString(),
    apiKey: apiKey.substring(0, 4) + '****', // 一部のみ表示
    nodeVersion: process.version,
    platform: process.platform,
  }
}

export default async function ServerOnlyPage() {
  const data = await getSecretData()

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">サーバー専用機能</h1>

      <div className="bg-white rounded-lg shadow-md p-6 mb-6">
        <h2 className="text-2xl font-semibold mb-4">サーバー情報</h2>
        <dl className="space-y-3">
          <div className="flex border-b pb-2">
            <dt className="font-semibold w-1/3">サーバー時刻:</dt>
            <dd className="w-2/3">{data.serverTime}</dd>
          </div>
          <div className="flex border-b pb-2">
            <dt className="font-semibold w-1/3">API Key（一部）:</dt>
            <dd className="w-2/3 font-mono">{data.apiKey}</dd>
          </div>
          <div className="flex border-b pb-2">
            <dt className="font-semibold w-1/3">Node.jsバージョン:</dt>
            <dd className="w-2/3">{data.nodeVersion}</dd>
          </div>
          <div className="flex">
            <dt className="font-semibold w-1/3">プラットフォーム:</dt>
            <dd className="w-2/3">{data.platform}</dd>
          </div>
        </dl>
      </div>

      <div className="bg-red-50 border-l-4 border-red-500 p-6">
        <h3 className="font-bold text-lg mb-3">🔒 セキュリティ:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ <code className="bg-white px-2">process.env</code> はサーバーでのみアクセス可能</li>
          <li>✅ APIキーなどの機密情報を安全に使用</li>
          <li>✅ クライアントのJavaScriptバンドルには含まれない</li>
          <li>✅ ブラウザのDevToolsで見られることはない</li>
        </ul>
      </div>

      <div className="mt-6 bg-gray-50 border-l-4 border-gray-500 p-6">
        <h3 className="font-bold text-lg mb-3">⚠️ 注意:</h3>
        <p className="text-sm mb-2">
          クライアントコンポーネントでは <code className="bg-white px-2">process.env.NEXT_PUBLIC_*</code> の
          プレフィックスがついた環境変数のみアクセス可能です。
        </p>
        <p className="text-sm">
          <code className="bg-white px-2">NEXT_PUBLIC_</code> がない環境変数は
          サーバーコンポーネントでのみ使用してください。
        </p>
      </div>
    </main>
  )
}
```

## 🔍 重要な概念の整理

### サーバー vs クライアント比較表

| 特徴 | サーバーコンポーネント | クライアントコンポーネント |
|------|---------------------|------------------------|
| ディレクティブ | なし（デフォルト） | `'use client'` |
| 実行場所 | ☁️  サーバー | 🌐 ブラウザ |
| async/await | ✅ 可能 | ❌ 不可 |
| Reactフック | ❌ 使えない | ✅ 使える |
| イベントハンドラ | ❌ 使えない | ✅ 使える |
| ブラウザAPI | ❌ アクセス不可 | ✅ アクセス可能 |
| Node.js API | ✅ アクセス可能 | ❌ アクセス不可 |
| バンドルサイズ | 影響なし | 増加する |
| SEO | ✅ 最適 | ⚠️  要工夫 |

## 📝 振り返りクイズ

1. サーバーコンポーネントで`useState`を使うとどうなりますか？
2. サーバーコンポーネントはいつ実行されますか？
3. クライアントコンポーネントをサーバーコンポーネント内でimportできますか？
4. 環境変数`process.env.SECRET_KEY`はクライアントコンポーネントでアクセスできますか？

<details>
<summary>解答例を見る</summary>

1. エラーになります。サーバーコンポーネントではReactフック（useState、useEffectなど）は使用できません。

2. ユーザーがページにアクセスするたび、サーバー側で実行されます。各リクエストごとにサーバーで処理されます。

3. はい、できます。サーバーコンポーネントはクライアントコンポーネントを子として持つことができます。逆（クライアントがサーバーをimport）は基本的にできません。

4. いいえ、できません。`NEXT_PUBLIC_`プレフィックスがない環境変数はサーバー側でのみアクセス可能です。クライアント側で使いたい場合は`NEXT_PUBLIC_SECRET_KEY`のように命名する必要がありますが、これは推奨されません（機密情報がブラウザに露出します）。

</details>

## 🎯 練習課題

以下を実装してみましょう：

1. **ブログ記事の詳細ページ**
   - サーバーコンポーネントでデータ取得
   - クライアントコンポーネントでコメントフォーム

2. **商品一覧ページ**
   - サーバーで商品データ取得
   - クライアント側でフィルタリングUI

3. **現在時刻の表示**
   - サーバーで取得した時刻（固定）
   - クライアントで動的に更新される時刻
   - 両方を比較表示

## 🚀 次のステップ

このステップでは、サーバーコンポーネントの基礎を学びました。

次の[Step 09: サーバーサイドレンダリング（SSR）](step-09-ssr.md)では、動的なSSRとデータフェッチングについてさらに深く学びます。

---

**ポイントのまとめ**
- ✅ Next.jsのデフォルトはサーバーコンポーネント
- ✅ async/await が直接使えて簡潔
- ✅ サーバー側で実行、完全なHTMLを生成
- ✅ バンドルサイズ削減とSEO最適化
- ✅ インタラクティブな部分だけクライアントコンポーネント
