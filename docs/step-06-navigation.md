# Step 06: クライアントサイドナビゲーション

## 📋 このステップで学ぶこと

- `Link`コンポーネントによるクライアントサイドルーティング
- `useRouter`フックを使ったプログラマティックナビゲーション
- プリフェッチ（Prefetch）の仕組み
- ページ遷移の最適化

## 🎯 目的とユースケース

### 目的
- 高速なページ遷移を実現する
- ユーザー体験を向上させる
- サーバーへのリクエストを最小化する

### ユースケース

1. **ナビゲーションメニュー**
   - ヘッダーやサイドバーのリンク
   - 瞬時のページ遷移

2. **パンくずリスト**
   - 階層的なナビゲーション
   - 現在位置の表示

3. **フォーム送信後のリダイレクト**
   - 成功後の別ページへの遷移
   - プログラマティックなナビゲーション

4. **条件付きナビゲーション**
   - 認証状態によるリダイレクト
   - 権限チェック後の遷移

## 🏗️ 技術的原理：クライアントサイドルーティング

### 通常のaタグ vs Linkコンポーネント

```
【通常の <a> タグの動作】

┌────────────────────────────────────────┐
│ 🌐 Browser                            │
│                                        │
│ <a href="/about">About</a>            │
│        ↓ クリック                       │
└────────────────────────────────────────┘
            ⬇️ フルページリロード
┌────────────────────────────────────────┐
│ 1️⃣ 現在のページを破棄                  │
│    - JavaScriptの状態がすべてクリア     │
│    - メモリがリセット                   │
└────────────────────────────────────────┘
            ⬇️
┌────────────────────────────────────────┐
│ 2️⃣ サーバーへHTTPリクエスト             │
│    GET /about                          │
└────────────────────────────────────────┘
            ⬇️
┌────────────────────────────────────────┐
│ ☁️  Next.js Server                    │
│    HTMLを生成して返す                   │
└────────────────────────────────────────┘
            ⬇️
┌────────────────────────────────────────┐
│ 🌐 Browser                            │
│                                        │
│ 3️⃣ 新しいHTMLを受信                    │
│ 4️⃣ JavaScriptを再ダウンロード          │
│ 5️⃣ Reactを再実行                       │
│ 6️⃣ Hydration                          │
└────────────────────────────────────────┘

💔 遅い、状態が失われる、リソースの無駄


【Next.js <Link> コンポーネントの動作】

┌────────────────────────────────────────┐
│ 🌐 Browser - React App                │
│                                        │
│ <Link href="/about">About</Link>      │
│        ↓ クリック                       │
└────────────────────────────────────────┘
            ⬇️ JavaScript処理のみ
┌────────────────────────────────────────┐
│ 1️⃣ イベントのデフォルト動作をキャンセル  │
│    (e.preventDefault())                │
└────────────────────────────────────────┘
            ⬇️
┌────────────────────────────────────────┐
│ 2️⃣ Next.js Router が処理               │
│    (クライアント側のルーター)            │
│                                        │
│    - ブラウザのHistory APIを使用        │
│      window.history.pushState()       │
│    - URLを更新                         │
└────────────────────────────────────────┘
            ⬇️
┌────────────────────────────────────────┐
│ 3️⃣ 必要なデータのみフェッチ             │
│    (サーバーコンポーネントがある場合)    │
│                                        │
│    GET /about (JSON形式)               │
│    ※ HTMLではなく、コンポーネントデータ  │
└────────────────────────────────────────┘
            ⬇️
┌────────────────────────────────────────┐
│ 4️⃣ Reactコンポーネントの差分更新        │
│                                        │
│    - 既存のReactツリーを維持            │
│    - 変更部分のみ再レンダリング          │
│    - 状態は保持される                   │
└────────────────────────────────────────┘

💚 高速、状態保持、効率的
```

### プリフェッチの仕組み

```
【Linkコンポーネントのプリフェッチ】

ページロード時:
┌────────────────────────────────────────┐
│ 🌐 Browser                            │
│                                        │
│ <Link href="/about">About</Link>      │
│   ↓                                    │
│ ビューポート内に表示されている           │
└────────────────────────────────────────┘
            ⬇️ 自動的に
┌────────────────────────────────────────┐
│ Next.js Router                         │
│                                        │
│ バックグラウンドでデータをプリフェッチ   │
│ (ユーザーがクリックする前に)            │
│                                        │
│ fetch('/about', {                      │
│   priority: 'low' // 低優先度           │
│ })                                     │
└────────────────────────────────────────┘
            ⬇️
┌────────────────────────────────────────┐
│ キャッシュに保存                        │
│ (メモリ内)                             │
│                                        │
│ {                                      │
│   '/about': { ...data }                │
│ }                                      │
└────────────────────────────────────────┘

ユーザーがクリックした時:
┌────────────────────────────────────────┐
│ キャッシュからデータを取得              │
│ ↓                                      │
│ ほぼ瞬時にページ遷移                    │
└────────────────────────────────────────┘

💡 ネットワークリクエストなし！
```

### History APIの使用

```
【ブラウザのHistory API】

window.history (ブラウザ標準API)
├─ pushState()  - 新しい履歴エントリを追加
├─ replaceState() - 現在の履歴を置き換え
└─ back()       - 前のページに戻る

Next.js Routerがこれらを内部で使用:

┌──────────────────────────────────┐
│ useRouter()                      │
│                                  │
│ router.push('/about')            │
│   ↓                              │
│ window.history.pushState(        │
│   { ...state },                  │
│   '',                            │
│   '/about'                       │
│ )                                │
│                                  │
│ ブラウザの戻るボタンが使える       │
│ URLバーが更新される               │
│ でもページリロードなし            │
└──────────────────────────────────┘

実行場所:
🌐 ブラウザ (JavaScript Engine + Browser API)
```

### どこで何が実行されるか

```
【Link クリック時の処理の流れ】

┌─────────────────────────────────────┐
│ 🌐 Browser - JavaScript Engine     │
│                                     │
│ 1. イベントハンドラ実行              │
│    onClick={() => {...}}            │
│    (React Synthetic Event)          │
├─────────────────────────────────────┤
│ 🌐 Browser - History API            │
│                                     │
│ 2. URLの更新                        │
│    window.history.pushState()       │
│    (C++実装のブラウザAPI)            │
├─────────────────────────────────────┤
│ 🌐 Browser - React                  │
│                                     │
│ 3. コンポーネントの再レンダリング    │
│    仮想DOMの差分計算                 │
├─────────────────────────────────────┤
│ 🌐 Browser - DOM API                │
│                                     │
│ 4. 実DOMの更新                      │
│    document.getElementById().       │
│    innerHTML = ...                  │
└─────────────────────────────────────┘

すべてブラウザ内で完結
サーバーへの通信は最小限
```

## ✅ メリット

1. **高速なページ遷移**
   - フルページリロードなし
   - 必要なデータのみ取得

2. **状態の保持**
   - グローバルな状態が維持される
   - スクロール位置の記憶も可能

3. **プリフェッチによる最適化**
   - ユーザーがクリックする前にデータを取得
   - 体感速度の向上

4. **ブラウザの機能との統合**
   - 戻る/進むボタンが正常に動作
   - URLの共有が可能

5. **SEO対応**
   - 各URLは独立したページとして認識
   - クローラーも正しくインデックス

## ⚠️ デメリット

1. **初回バンドルサイズの増加**
   - ルーターのコードがバンドルに含まれる
   - JavaScript無効時は動作しない

2. **プリフェッチの帯域幅消費**
   - 使われないページもプリフェッチされる可能性
   - モバイルデータ通信への配慮が必要

3. **複雑なキャッシュ管理**
   - 古いデータが表示される可能性
   - 適切な再検証が必要

## 🛠️ ハンズオン

### 1. 基本的なLinkの使用

`app/components/Navigation.tsx`を更新（すでに作成済みの場合は参考に）：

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
    { href: '/demos', label: 'Demos' },
  ]

  return (
    <nav className="bg-gray-800 text-white p-4">
      <div className="max-w-7xl mx-auto flex items-center justify-between">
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

        <div className="text-xs text-gray-400">
          現在: {pathname}
        </div>
      </div>
    </nav>
  )
}
```

### 2. useRouterの使用

`app/components/LoginForm.tsx`を作成：

```bash
mkdir -p app/components
```

```tsx
'use client'

import { useState } from 'react'
import { useRouter } from 'next/navigation'

export default function LoginForm() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [loading, setLoading] = useState(false)
  const router = useRouter()

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)

    // 模擬的なログイン処理（実際はAPI呼び出し）
    await new Promise((resolve) => setTimeout(resolve, 1000))

    // ログイン成功後、ダッシュボードへリダイレクト
    router.push('/dashboard')

    // または replace を使うと履歴に残らない
    // router.replace('/dashboard')
  }

  return (
    <div className="max-w-md mx-auto p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-6">ログイン</h2>

      <form onSubmit={handleSubmit} className="space-y-4">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            メールアドレス
          </label>
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            required
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            パスワード
          </label>
          <input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            required
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <button
          type="submit"
          disabled={loading}
          className="w-full bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded disabled:opacity-50"
        >
          {loading ? 'ログイン中...' : 'ログイン'}
        </button>
      </form>

      <div className="mt-6 p-4 bg-blue-50 rounded text-sm">
        <p className="font-semibold">🔄 useRouter の使用:</p>
        <ul className="mt-2 space-y-1">
          <li>• <code className="bg-white px-1">router.push()</code> - 履歴に追加</li>
          <li>• <code className="bg-white px-1">router.replace()</code> - 履歴を置換</li>
          <li>• <code className="bg-white px-1">router.back()</code> - 前のページへ</li>
          <li>• <code className="bg-white px-1">router.forward()</code> - 次のページへ</li>
          <li>• <code className="bg-white px-1">router.refresh()</code> - 再読み込み</li>
        </ul>
      </div>
    </div>
  )
}
```

### 3. プリフェッチの制御

`app/components/LinkExamples.tsx`を作成：

```tsx
'use client'

import Link from 'next/link'

export default function LinkExamples() {
  return (
    <div className="p-6 bg-white rounded-lg shadow-md space-y-6">
      <h2 className="text-2xl font-bold">Link プリフェッチの例</h2>

      <div className="space-y-4">
        <div className="p-4 bg-gray-50 rounded">
          <h3 className="font-semibold mb-2">1. デフォルト（プリフェッチあり）</h3>
          <Link
            href="/about"
            className="text-blue-500 hover:underline"
          >
            About ページへ
          </Link>
          <p className="text-sm text-gray-600 mt-2">
            ビューポート内に表示されると自動的にプリフェッチされます
          </p>
        </div>

        <div className="p-4 bg-gray-50 rounded">
          <h3 className="font-semibold mb-2">2. プリフェッチ無効</h3>
          <Link
            href="/blog"
            prefetch={false}
            className="text-blue-500 hover:underline"
          >
            Blog ページへ（プリフェッチなし）
          </Link>
          <p className="text-sm text-gray-600 mt-2">
            クリック時にのみデータを取得します
          </p>
        </div>

        <div className="p-4 bg-gray-50 rounded">
          <h3 className="font-semibold mb-2">3. 外部リンク</h3>
          <Link
            href="https://nextjs.org"
            target="_blank"
            rel="noopener noreferrer"
            className="text-blue-500 hover:underline"
          >
            Next.js 公式サイト ↗
          </Link>
          <p className="text-sm text-gray-600 mt-2">
            外部リンクは通常のaタグとして動作します
          </p>
        </div>

        <div className="p-4 bg-gray-50 rounded">
          <h3 className="font-semibold mb-2">4. スクロール制御</h3>
          <Link
            href="/blog#comments"
            scroll={false}
            className="text-blue-500 hover:underline"
          >
            スクロール位置を維持したまま遷移
          </Link>
          <p className="text-sm text-gray-600 mt-2">
            <code className="bg-white px-1">scroll=false</code> でスクロールを無効化
          </p>
        </div>
      </div>

      <div className="mt-6 p-4 bg-green-50 rounded">
        <p className="font-semibold">✨ プリフェッチの確認方法:</p>
        <ol className="mt-2 text-sm space-y-1 list-decimal list-inside">
          <li>DevTools を開く（F12）</li>
          <li>Network タブを選択</li>
          <li>ページをスクロールして Link を表示</li>
          <li>バックグラウンドでのリクエストを確認</li>
        </ol>
      </div>
    </div>
  )
}
```

### 4. プログラマティックナビゲーション

`app/components/SearchWithRedirect.tsx`を作成：

```tsx
'use client'

import { useState } from 'react'
import { useRouter, useSearchParams } from 'next/navigation'

export default function SearchWithRedirect() {
  const [query, setQuery] = useState('')
  const router = useRouter()
  const searchParams = useSearchParams()

  const currentQuery = searchParams.get('q') || ''

  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault()
    if (query.trim()) {
      // クエリパラメータ付きでナビゲーション
      router.push(`/search?q=${encodeURIComponent(query)}`)
    }
  }

  const handleBack = () => {
    router.back()
  }

  const handleClearAndGo = () => {
    // 履歴を残さずにホームへ
    router.replace('/')
  }

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">検索とナビゲーション</h2>

      <form onSubmit={handleSearch} className="mb-4">
        <div className="flex gap-2">
          <input
            type="text"
            value={query}
            onChange={(e) => setQuery(e.target.value)}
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

      {currentQuery && (
        <div className="mb-4 p-3 bg-blue-50 rounded">
          <p>検索中: <strong>{currentQuery}</strong></p>
        </div>
      )}

      <div className="space-x-2">
        <button
          onClick={handleBack}
          className="bg-gray-500 hover:bg-gray-700 text-white font-bold py-2 px-4 rounded"
        >
          ← 戻る
        </button>
        <button
          onClick={handleClearAndGo}
          className="bg-red-500 hover:bg-red-700 text-white font-bold py-2 px-4 rounded"
        >
          ホームへ（履歴なし）
        </button>
      </div>

      <div className="mt-6 p-4 bg-purple-50 rounded text-sm">
        <p className="font-semibold">🎯 router メソッド:</p>
        <ul className="mt-2 space-y-1">
          <li>• <code className="bg-white px-1">push()</code> - 新しいページへ（履歴に追加）</li>
          <li>• <code className="bg-white px-1">replace()</code> - ページ置換（履歴に残らない）</li>
          <li>• <code className="bg-white px-1">back()</code> - ブラウザの戻るボタンと同じ</li>
          <li>• <code className="bg-white px-1">refresh()</code> - 現在のページを再取得</li>
        </ul>
      </div>
    </div>
  )
}
```

### 5. デモページ

`app/navigation-demo/page.tsx`を作成：

```bash
mkdir -p app/navigation-demo
```

```tsx
import LoginForm from '../components/LoginForm'
import LinkExamples from '../components/LinkExamples'
import SearchWithRedirect from '../components/SearchWithRedirect'

export default function NavigationDemoPage() {
  return (
    <main className="min-h-screen p-8 bg-gray-100">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-4xl font-bold mb-8 text-center">
          ナビゲーションデモ
        </h1>

        <div className="space-y-6">
          <section>
            <h2 className="text-2xl font-semibold mb-3">1. Link コンポーネント</h2>
            <LinkExamples />
          </section>

          <section>
            <h2 className="text-2xl font-semibold mb-3">2. useRouter フック</h2>
            <SearchWithRedirect />
          </section>

          <section>
            <h2 className="text-2xl font-semibold mb-3">3. ログインフォーム</h2>
            <LoginForm />
          </section>
        </div>

        <div className="mt-8 p-6 bg-yellow-50 rounded-lg">
          <h2 className="text-2xl font-semibold mb-4">🔍 確認ポイント</h2>
          <ol className="list-decimal list-inside space-y-2">
            <li>Link をクリックしてもページがリロードされない</li>
            <li>DevTools の Network タブでプリフェッチを確認</li>
            <li>ブラウザの戻る/進むボタンが正常に動作</li>
            <li>URL バーが更新される</li>
            <li>ページ遷移が瞬時に行われる</li>
          </ol>
        </div>
      </div>
    </main>
  )
}
```

## 🔍 重要な概念の整理

### Link vs a タグ

| 特徴 | `<Link>` | `<a>` |
|------|----------|-------|
| ページリロード | なし | あり |
| 状態の保持 | 保持される | 失われる |
| プリフェッチ | 自動 | なし |
| JavaScriptバンドル | 必要 | 不要 |
| 使用場面 | 内部リンク | 外部リンク |

### router.push vs router.replace

```tsx
// push: 履歴に追加（戻るボタンで戻れる）
router.push('/dashboard')
// ホーム → ログイン → ダッシュボード
//                  ↑ 戻るとここに

// replace: 履歴を置換（戻れない）
router.replace('/dashboard')
// ホーム → ダッシュボード
// ログインページは履歴に残らない
```

## 📝 振り返りクイズ

1. `Link`コンポーネントと`<a>`タグの最大の違いは何ですか？
2. プリフェッチはいつ実行されますか？
3. `router.push()`と`router.replace()`の違いは何ですか？
4. クライアントサイドルーティングはどのブラウザAPIを使用していますか？

<details>
<summary>解答例を見る</summary>

1. `Link`はフルページリロードを行わず、クライアント側でルーティングを処理します。これにより高速なページ遷移と状態の保持が可能です。

2. デフォルトでは、`Link`コンポーネントがビューポート内に表示されたときに自動的にプリフェッチされます。`prefetch={false}`で無効化できます。

3. `push()`は新しいエントリを履歴に追加し、戻るボタンで前のページに戻れます。`replace()`は現在の履歴を置き換えるため、戻るボタンで前のページには戻れません。

4. History API（`window.history.pushState`と`window.history.replaceState`）を使用しています。これはブラウザ標準のAPIです。

</details>

## 🎯 練習課題

以下の機能を実装してみましょう：

1. **パンくずリスト**
   - 現在のパスに基づいて自動生成
   - 各階層にLinkを設定

2. **タブナビゲーション**
   - タブ切り替えでURLも変更
   - アクティブなタブをハイライト

3. **モーダル with ルーティング**
   - モーダルを開くとURLが変更される
   - URLから直接モーダルを開ける
   - 戻るボタンでモーダルが閉じる

## 🚀 次のステップ

このステップでは、Next.jsのクライアントサイドナビゲーションを学びました。

次の[Step 07: クライアントサイドの状態管理](step-07-client-state.md)では、グローバルな状態管理の方法を学びます。

---

**ポイントのまとめ**
- ✅ `Link`でフルページリロードなしのナビゲーション
- ✅ 自動プリフェッチで体感速度向上
- ✅ `useRouter`でプログラマティックな遷移
- ✅ History APIでブラウザの戻る/進むをサポート
- ✅ すべてブラウザ内で完結、高速な UX
