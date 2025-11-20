# Step 04: クライアントサイドデータフェッチング

## 📋 このステップで学ぶこと

- useEffectを使った非同期データ取得
- ローディング状態とエラーハンドリング
- SWR（Stale-While-Revalidate）ライブラリの使用
- クライアント側でのデータフェッチングの仕組み

## 🎯 目的とユースケース

### 目的
- ブラウザから直接APIを呼び出す方法を理解する
- ローディングとエラー状態を適切に管理する
- データフェッチングライブラリの利点を学ぶ

### ユースケース

1. **ユーザー固有のデータ表示**
   - ログインユーザーのプロフィール
   - 個人化されたダッシュボード

2. **リアルタイム更新が必要なデータ**
   - 株価、為替レート
   - チャットメッセージ
   - 通知カウント

3. **初回表示が不要なデータ**
   - タブ切り替え後に表示するコンテンツ
   - モーダル内のデータ
   - 遅延ロードされる画像や動画

4. **頻繁に変更されるデータ**
   - 在庫状況
   - 座席の空き状況
   - オンラインステータス

## 🏗️ 技術的原理：クライアントサイドデータフェッチング

### 完全な処理フロー

```
【ページロード → データ取得 → 表示】

1️⃣ 初回ページロード
┌──────────────────────────────────────────┐
│ 🌐 Browser                              │
│                                          │
│ GET https://example.com/dashboard       │
└──────────────────────────────────────────┘
            ⬇️ HTTP Request
┌──────────────────────────────────────────┐
│ ☁️  Next.js Server                      │
│                                          │
│ - 最小限のHTMLを生成                     │
│ - JavaScriptバンドルへの参照              │
│ - データは含まれていない                  │
└──────────────────────────────────────────┘
            ⬇️ HTTP Response (HTML)
┌──────────────────────────────────────────┐
│ 🌐 Browser                              │
│                                          │
│ - HTMLをレンダリング                      │
│ - JavaScriptをダウンロード                │
│ - Reactを実行                            │
│ - Hydration完了                          │
└──────────────────────────────────────────┘

2️⃣ useEffectが発火（コンポーネントマウント後）
┌──────────────────────────────────────────┐
│ 🌐 Browser - React Component            │
│                                          │
│ useEffect(() => {                        │
│   fetchData() // この関数が実行される     │
│ }, [])                                   │
│                                          │
│ ↓                                        │
│ ローディング状態を true に設定            │
└──────────────────────────────────────────┘

3️⃣ APIリクエストの送信
┌──────────────────────────────────────────┐
│ 🌐 Browser - Fetch API                  │
│ (ブラウザ標準API)                         │
│                                          │
│ fetch('https://api.example.com/users')   │
│                                          │
│ ┌──────────────────────────────┐        │
│ │ Browser Network Stack        │        │
│ │ (C++で実装されたブラウザ機能)  │        │
│ │                              │        │
│ │ HTTP/HTTPS リクエスト構築     │        │
│ │ ↓                            │        │
│ │ TLS/SSL暗号化 (HTTPS)        │        │
│ │ ↓                            │        │
│ │ TCP接続確立                   │        │
│ │ ↓                            │        │
│ │ OS Network Stack             │        │
│ └──────────────────────────────┘        │
└──────────────────────────────────────────┘
            ⬇️
    ネットワーク経由（インターネット）
            ⬇️
┌──────────────────────────────────────────┐
│ 🌍 外部API Server                       │
│ (例: https://api.example.com)           │
│                                          │
│ - リクエストを受信                        │
│ - データベースから情報を取得              │
│ - JSON形式でレスポンス                   │
└──────────────────────────────────────────┘
            ⬇️
    HTTP Response (JSON)
            ⬇️
┌──────────────────────────────────────────┐
│ 🌐 Browser - Fetch API                  │
│                                          │
│ Response受信                             │
│ ↓                                        │
│ .json() でパース                         │
│ (JavaScript Engine - V8等)              │
│ ↓                                        │
│ JavaScriptオブジェクトに変換              │
└──────────────────────────────────────────┘

4️⃣ 状態更新とUIの再レンダリング
┌──────────────────────────────────────────┐
│ 🌐 Browser - React                      │
│                                          │
│ setData(result)                          │
│ setLoading(false)                        │
│                                          │
│ ↓                                        │
│ React: 状態変更を検知                     │
│ ↓                                        │
│ 再レンダリングをスケジュール               │
│ ↓                                        │
│ 仮想DOMの差分計算                         │
│ ↓                                        │
│ 実DOMに反映                              │
│ (Browser DOM API)                        │
│                                          │
│ 画面にデータが表示される                  │
└──────────────────────────────────────────┘
```

### fetch APIの詳細

```
fetch()がどこで実行されるか:

┌────────────────────────────────────────┐
│ JavaScript (Your Code)                 │
│ fetch('https://api.example.com/data')  │
└────────────────────────────────────────┘
            ⬇️ 関数呼び出し
┌────────────────────────────────────────┐
│ Browser Fetch API                      │
│ (ブラウザの実装コード - C++)            │
│                                        │
│ - CORS チェック                        │
│ - Cookie の自動付与                    │
│ - キャッシュ制御                        │
└────────────────────────────────────────┘
            ⬇️
┌────────────────────────────────────────┐
│ OS Network Layer                       │
│ (Operating System)                     │
│                                        │
│ - TCP/IP プロトコル                    │
│ - DNS解決                              │
│ - ソケット通信                          │
└────────────────────────────────────────┘
            ⬇️
      ネットワークカード
            ⬇️
        インターネット
```

### SWRの仕組み

```
SWR (Stale-While-Revalidate)の動作:

┌────────────────────────────────────────┐
│ 1️⃣ 初回リクエスト                      │
│                                        │
│ useSWR('/api/user')                    │
│   ↓                                    │
│ キャッシュなし                          │
│   ↓                                    │
│ APIリクエスト送信                       │
│   ↓                                    │
│ データ取得                              │
│   ↓                                    │
│ キャッシュに保存（メモリ内）             │
└────────────────────────────────────────┘

┌────────────────────────────────────────┐
│ 2️⃣ 2回目以降のリクエスト                │
│                                        │
│ useSWR('/api/user')                    │
│   ↓                                    │
│ キャッシュから即座にデータ返却 (Stale)  │
│   ↓ 同時に                             │
│ バックグラウンドでAPIリクエスト          │
│   ↓                                    │
│ 新しいデータ取得 (Revalidate)           │
│   ↓                                    │
│ キャッシュ更新                          │
│   ↓                                    │
│ UIを再レンダリング（必要な場合）         │
└────────────────────────────────────────┘

メモリ内のキャッシュ構造:
┌─────────────────────────────────┐
│ SWR Cache (JavaScript Object)   │
│                                 │
│ {                               │
│   '/api/user': {                │
│     data: {...},                │
│     error: null,                │
│     isValidating: false         │
│   },                            │
│   '/api/posts': {               │
│     data: [...],                │
│     error: null,                │
│     isValidating: true          │
│   }                             │
│ }                               │
└─────────────────────────────────┘
💾 ブラウザのメモリ上に存在
🔄 ページリロードでクリアされる
```

## ✅ メリット

1. **最新データの取得**
   - ページロード後の最新情報を表示
   - サーバーサイドビルド時の古いデータを回避

2. **ユーザー固有のデータ**
   - 認証トークンを使った個人データ
   - サーバー側では取得できない情報

3. **柔軟な更新タイミング**
   - ユーザー操作後のリフェッチ
   - 定期的な自動更新

4. **プログレッシブな体験**
   - ページは即座に表示
   - データは後から読み込み

## ⚠️ デメリット

1. **初回表示が遅い**
   - 2段階のリクエスト（HTML → データ）
   - データ表示までの待ち時間

2. **SEOに不利**
   - クローラーはJavaScript実行を待たない場合がある
   - 初期HTMLにコンテンツが含まれない

3. **ローディング状態の管理が必要**
   - UI/UXの複雑化
   - エラーハンドリングのコード量増加

4. **API呼び出しの露出**
   - ブラウザのDevToolsで見える
   - APIエンドポイントやパラメータが丸見え

5. **CORS問題の可能性**
   - 外部APIを直接呼ぶ場合は設定が必要
   - プロキシサーバーが必要になる場合も

## 🛠️ ハンズオン

### 1. 基本的なfetchの実装

`app/components/BasicFetch.tsx`を作成：

```tsx
'use client'

import { useState, useEffect } from 'react'

interface User {
  id: number
  name: string
  email: string
}

export default function BasicFetch() {
  const [users, setUsers] = useState<User[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        setLoading(true)
        setError(null)

        // JSONPlaceholder API（無料の公開API）を使用
        const response = await fetch('https://jsonplaceholder.typicode.com/users')

        if (!response.ok) {
          throw new Error('データの取得に失敗しました')
        }

        const data = await response.json()
        setUsers(data.slice(0, 5)) // 最初の5件のみ
      } catch (err) {
        setError(err instanceof Error ? err.message : '不明なエラー')
      } finally {
        setLoading(false)
      }
    }

    fetchUsers()
  }, []) // 空配列 = マウント時に1回だけ実行

  if (loading) {
    return (
      <div className="p-6 bg-white rounded-lg shadow-md">
        <div className="animate-pulse">
          <div className="h-4 bg-gray-200 rounded w-3/4 mb-4"></div>
          <div className="h-4 bg-gray-200 rounded w-1/2"></div>
        </div>
      </div>
    )
  }

  if (error) {
    return (
      <div className="p-6 bg-red-50 border border-red-200 rounded-lg">
        <p className="text-red-700">エラー: {error}</p>
        <button
          onClick={() => window.location.reload()}
          className="mt-2 text-red-600 underline"
        >
          再読み込み
        </button>
      </div>
    )
  }

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">ユーザー一覧</h2>
      <ul className="space-y-3">
        {users.map((user) => (
          <li key={user.id} className="p-3 bg-gray-50 rounded">
            <p className="font-semibold">{user.name}</p>
            <p className="text-sm text-gray-600">{user.email}</p>
          </li>
        ))}
      </ul>

      <div className="mt-4 p-3 bg-blue-50 rounded text-sm">
        <p className="font-semibold">💡 処理の流れ:</p>
        <ol className="list-decimal list-inside mt-2 space-y-1">
          <li>コンポーネントがマウントされる</li>
          <li>useEffectが発火</li>
          <li>fetch APIでデータ取得（ブラウザ→外部API）</li>
          <li>setUsers()で状態更新</li>
          <li>Reactが再レンダリング</li>
          <li>UIにデータが表示される</li>
        </ol>
      </div>
    </div>
  )
}
```

### 2. SWRライブラリのインストールと使用

まず、SWRをインストールします：

```bash
npm install swr
```

`app/components/SWRFetch.tsx`を作成：

```tsx
'use client'

import useSWR from 'swr'

interface Post {
  userId: number
  id: number
  title: string
  body: string
}

// fetcher関数（SWRが内部で使用）
const fetcher = (url: string) => fetch(url).then((res) => res.json())

export default function SWRFetch() {
  const { data, error, isLoading } = useSWR<Post[]>(
    'https://jsonplaceholder.typicode.com/posts?_limit=5',
    fetcher
  )

  if (error) {
    return (
      <div className="p-6 bg-red-50 border border-red-200 rounded-lg">
        <p className="text-red-700">データの読み込みに失敗しました</p>
      </div>
    )
  }

  if (isLoading) {
    return (
      <div className="p-6 bg-white rounded-lg shadow-md">
        <div className="animate-pulse space-y-3">
          {[1, 2, 3].map((i) => (
            <div key={i} className="h-20 bg-gray-200 rounded"></div>
          ))}
        </div>
      </div>
    )
  }

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">投稿一覧 (SWR)</h2>
      <div className="space-y-4">
        {data?.map((post) => (
          <article key={post.id} className="p-4 bg-gray-50 rounded">
            <h3 className="font-semibold text-lg mb-2">{post.title}</h3>
            <p className="text-gray-700 text-sm">{post.body}</p>
          </article>
        ))}
      </div>

      <div className="mt-4 p-3 bg-green-50 rounded text-sm">
        <p className="font-semibold">✨ SWRの利点:</p>
        <ul className="list-disc list-inside mt-2 space-y-1">
          <li>自動的なキャッシュ管理</li>
          <li>再検証（Revalidation）の自動化</li>
          <li>フォーカス時の自動リフェッチ</li>
          <li>ネットワーク再接続時の自動リフェッチ</li>
          <li>コード量の削減（useState不要）</li>
        </ul>
      </div>
    </div>
  )
}
```

### 3. 手動リフェッチとミューテーション

`app/components/MutationExample.tsx`を作成：

```tsx
'use client'

import useSWR, { mutate } from 'swr'
import { useState } from 'react'

interface Todo {
  userId: number
  id: number
  title: string
  completed: boolean
}

const fetcher = (url: string) => fetch(url).then((res) => res.json())

export default function MutationExample() {
  const [newTodo, setNewTodo] = useState('')
  const { data, error, isLoading } = useSWR<Todo[]>(
    'https://jsonplaceholder.typicode.com/todos?_limit=5',
    fetcher
  )

  const handleAdd = async () => {
    if (!newTodo.trim()) return

    // 楽観的更新（Optimistic Update）
    const optimisticTodo: Todo = {
      userId: 1,
      id: Date.now(),
      title: newTodo,
      completed: false,
    }

    // キャッシュを即座に更新（APIレスポンスを待たない）
    mutate(
      'https://jsonplaceholder.typicode.com/todos?_limit=5',
      [...(data || []), optimisticTodo],
      false // revalidate = false (すぐには再取得しない)
    )

    setNewTodo('')

    // 実際のAPI呼び出し（本番環境では必要）
    // この例では、JSONPlaceholderは実際には保存しない
    try {
      await fetch('https://jsonplaceholder.typicode.com/todos', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(optimisticTodo),
      })

      // 成功したら再検証
      mutate('https://jsonplaceholder.typicode.com/todos?_limit=5')
    } catch (err) {
      console.error('Failed to add todo:', err)
      // エラー時はロールバック
      mutate('https://jsonplaceholder.typicode.com/todos?_limit=5')
    }
  }

  if (error) return <div>エラーが発生しました</div>
  if (isLoading) return <div>読み込み中...</div>

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">TODO リスト (Mutation)</h2>

      <div className="flex mb-4">
        <input
          type="text"
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && handleAdd()}
          placeholder="新しいタスク"
          className="flex-1 px-4 py-2 border border-gray-300 rounded-l focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          onClick={handleAdd}
          className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-6 rounded-r"
        >
          追加
        </button>
      </div>

      <ul className="space-y-2">
        {data?.map((todo) => (
          <li
            key={todo.id}
            className="flex items-center gap-2 p-3 bg-gray-50 rounded"
          >
            <input
              type="checkbox"
              checked={todo.completed}
              readOnly
              className="w-5 h-5"
            />
            <span className={todo.completed ? 'line-through text-gray-500' : ''}>
              {todo.title}
            </span>
          </li>
        ))}
      </ul>

      <div className="mt-4 p-3 bg-purple-50 rounded text-sm">
        <p className="font-semibold">🔄 Mutation (mutate):</p>
        <ul className="list-disc list-inside mt-2 space-y-1">
          <li>キャッシュの手動更新が可能</li>
          <li>楽観的更新（Optimistic Update）を実現</li>
          <li>API呼び出しを待たずにUIを更新</li>
          <li>エラー時はロールバック可能</li>
        </ul>
      </div>
    </div>
  )
}
```

### 4. デモページの作成

`app/fetch-demo/page.tsx`を作成：

```bash
mkdir -p app/fetch-demo
```

```tsx
import BasicFetch from '../components/BasicFetch'
import SWRFetch from '../components/SWRFetch'
import MutationExample from '../components/MutationExample'

export default function FetchDemoPage() {
  return (
    <main className="min-h-screen p-8 bg-gray-100">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-4xl font-bold mb-8 text-center">
          クライアントサイドデータフェッチング
        </h1>

        <div className="space-y-6">
          <section>
            <h2 className="text-2xl font-semibold mb-3">1. 基本的なfetch</h2>
            <BasicFetch />
          </section>

          <section>
            <h2 className="text-2xl font-semibold mb-3">2. SWRライブラリ</h2>
            <SWRFetch />
          </section>

          <section>
            <h2 className="text-2xl font-semibold mb-3">3. Mutation（更新）</h2>
            <MutationExample />
          </section>
        </div>

        <div className="mt-8 p-6 bg-yellow-50 rounded-lg">
          <h2 className="text-2xl font-semibold mb-4">🔍 確認方法</h2>
          <ol className="list-decimal list-inside space-y-2">
            <li>ブラウザのDevToolsを開く（F12）</li>
            <li>Networkタブを開く</li>
            <li>ページをリロード</li>
            <li>jsonplaceholder.typicode.com へのリクエストを確認</li>
            <li>Responseタブでデータの内容を見る</li>
            <li>別のタブに移動して戻ってくる（SWRの自動リフェッチを確認）</li>
          </ol>
        </div>
      </div>
    </main>
  )
}
```

`http://localhost:3000/fetch-demo`でアクセスして動作を確認します。

## 🔍 重要な概念の整理

### fetchのライフサイクル

```tsx
useEffect(() => {
  const fetchData = async () => {
    // 1. ローディング開始
    setLoading(true)

    try {
      // 2. APIリクエスト送信（ブラウザ→外部サーバー）
      const response = await fetch(url)

      // 3. レスポンス受信
      if (!response.ok) {
        throw new Error('Network response was not ok')
      }

      // 4. JSONパース（ブラウザのJavaScript Engine）
      const data = await response.json()

      // 5. 状態更新（React）
      setData(data)
    } catch (err) {
      // 6. エラーハンドリング
      setError(err)
    } finally {
      // 7. ローディング終了
      setLoading(false)
    }
  }

  fetchData()
}, [])
```

### SWR vs 手動fetch

| 特徴 | 手動fetch | SWR |
|------|-----------|-----|
| コード量 | 多い | 少ない |
| キャッシュ | 手動実装 | 自動 |
| 再検証 | 手動実装 | 自動 |
| ローディング状態 | useState必要 | 組み込み |
| エラーハンドリング | try-catch | 組み込み |
| 重複削除 | なし | 自動 |

## 📝 振り返りクイズ

1. useEffect内でfetchを実行する場合、依存配列を空`[]`にするとどうなりますか？
2. SWRの「Stale-While-Revalidate」とは何ですか？
3. クライアントサイドデータフェッチングとサーバーサイドデータフェッチングの違いは？
4. 楽観的更新（Optimistic Update）とは何ですか？

<details>
<summary>解答例を見る</summary>

1. コンポーネントのマウント時に1回だけfetchが実行されます。依存配列に値を入れると、その値が変更されるたびに再実行されます。

2. 古い（Stale）データをまず表示し、同時にバックグラウンドで最新データを取得（Revalidate）する戦略。ユーザーは即座にデータを見られ、かつ最新情報も取得できます。

3. クライアント側はブラウザがAPIを呼び出す（2段階のリクエスト、SEO不利）。サーバー側はNext.jsサーバーがAPIを呼び出してHTMLに含める（初回から完全なHTML、SEO有利）。Step 08以降で学習します。

4. API呼び出しの完了を待たずに、先にUIを更新する手法。ユーザーには即座に反映されたように見え、バックグラウンドで実際のAPI呼び出しを行います。失敗時はロールバックします。

</details>

## 🎯 練習課題

以下の機能を実装してみましょう：

1. **自動リフレッシュ**
   - 30秒ごとにデータを自動更新
   - setIntervalとuseEffectを組み合わせる

2. **検索機能**
   - 入力欄に応じてAPIパラメータを変更
   - debounce（入力の一時停止後に検索）を実装

3. **無限スクロール**
   - スクロール位置を監視
   - 下部到達時に次のページを読み込み

## 🚀 次のステップ

このステップでは、クライアント側でのデータ取得方法を学びました。

次の[Step 05: 動的ルーティング](step-05-dynamic-routing.md)では、URLパラメータを使った動的なページ生成について学びます。

---

**ポイントのまとめ**
- ✅ useEffect内でfetchを実行してクライアント側でデータ取得
- ✅ ローディング・エラー状態の管理が必須
- ✅ SWRでキャッシュと再検証を自動化
- ✅ mutateで楽観的更新を実現
- ✅ すべてブラウザから外部APIへ直接リクエスト
