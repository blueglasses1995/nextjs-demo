# Step 07: クライアントサイドの状態管理

## 📋 このステップで学ぶこと

- useStateとuseContextによるローカル・グローバル状態管理
- Context APIの適切な使用方法
- Zustandライブラリによる簡潔な状態管理
- 状態管理のベストプラクティス

## 🎯 目的とユースケース

### 目的
- コンポーネント間でデータを共有する
- プロップドリリングを避ける
- アプリケーション全体の状態を効率的に管理する

### ユースケース

1. **認証状態の管理**
   - ログイン/ログアウト状態
   - ユーザー情報の保持

2. **テーマ切り替え**
   - ダークモード/ライトモード
   - 全コンポーネントに影響

3. **ショッピングカート**
   - カートアイテムの追加/削除
   - 複数ページで同じカート情報を表示

4. **通知システム**
   - トースト通知の表示
   - グローバルアラート

## 🏗️ 技術的原理：状態管理の仕組み

### ローカル状態 vs グローバル状態

```
【ローカル状態（useState）】

┌──────────────────────────────────┐
│ Component A                      │
│                                  │
│ const [count, setCount] = useState(0)│
│                                  │
│ この状態は Component A 内だけで有効│
│ 他のコンポーネントからはアクセス不可│
└──────────────────────────────────┘

実行場所: 🌐 ブラウザ (React - JavaScript Engine)
保存場所: React Fiber ツリー内のメモリ


【グローバル状態（Context API）】

┌──────────────────────────────────────┐
│ Context Provider                     │
│ (アプリケーション全体を囲む)          │
│                                      │
│  ┌────────────────────────┐          │
│  │ Component A            │          │
│  │ const value = useContext()│       │
│  └────────────────────────┘          │
│                                      │
│  ┌────────────────────────┐          │
│  │ Component B            │          │
│  │ const value = useContext()│       │
│  └────────────────────────┘          │
│                                      │
│  どちらも同じ値にアクセス可能         │
└──────────────────────────────────────┘

実行場所: 🌐 ブラウザ (React Context)
保存場所: Context インスタンス内のメモリ
```

### Context APIの動作フロー

```
【Context作成から使用まで】

1️⃣ Contextの作成
┌────────────────────────────────────┐
│ createContext()                    │
│ (React API)                        │
│                                    │
│ const ThemeContext = createContext()│
│                                    │
│ 空のContextオブジェクトを作成       │
└────────────────────────────────────┘

2️⃣ Providerでラップ
┌────────────────────────────────────┐
│ <ThemeContext.Provider value={theme}>│
│   <App />                          │
│ </ThemeContext.Provider>           │
│                                    │
│ 配下のコンポーネントすべてが         │
│ theme にアクセス可能                │
└────────────────────────────────────┘

3️⃣ 子コンポーネントで使用
┌────────────────────────────────────┐
│ function ChildComponent() {        │
│   const theme = useContext(ThemeContext)│
│   return <div>{theme}</div>        │
│ }                                  │
│                                    │
│ Providerの value を取得             │
└────────────────────────────────────┘

4️⃣ 値の更新
┌────────────────────────────────────┐
│ Providerの value が変更される       │
│        ⬇️                           │
│ Contextを使用しているすべての        │
│ コンポーネントが再レンダリング       │
└────────────────────────────────────┘

💡 注意: value が変わると、useContext を
   使っているすべてのコンポーネントが
   再レンダリングされる（パフォーマンス影響）
```

### Zustandの仕組み

```
【Zustandのストア】

┌──────────────────────────────────────┐
│ Zustand Store (外部ストア)           │
│                                      │
│ const useStore = create((set) => ({  │
│   count: 0,                          │
│   increment: () => set(state => ({   │
│     count: state.count + 1           │
│   }))                                │
│ }))                                  │
│                                      │
│ React の外でも使える                  │
│ 軽量・シンプル                        │
└──────────────────────────────────────┘
            ⬇️
┌──────────────────────────────────────┐
│ Component A                          │
│ const count = useStore(s => s.count) │
│                                      │
│ 必要な値だけを取得                    │
│ count が変更されたときだけ再レンダリング│
└──────────────────────────────────────┘
            ⬇️
┌──────────────────────────────────────┐
│ Component B                          │
│ const increment = useStore(s => s.increment)│
│                                      │
│ 関数だけを取得                        │
│ 関数は変わらないので再レンダリングなし  │
└──────────────────────────────────────┘

メリット:
- Providerラッパー不要
- 選択的な購読（必要な部分だけ）
- TypeScript フレンドリー
- ボイラープレート最小限
```

### メモリ上での状態管理

```
【ブラウザのメモリ構造】

┌─────────────────────────────────────┐
│ 🌐 Browser Memory (Heap)           │
│                                     │
│ ┌─────────────────────────────┐    │
│ │ React Fiber Tree            │    │
│ │ (コンポーネントツリー)        │    │
│ │                             │    │
│ │ ├─ Component A              │    │
│ │ │  └─ useState: { value: 0 }│    │
│ │ └─ Component B              │    │
│ │    └─ useState: { value: "" }│   │
│ └─────────────────────────────┘    │
│                                     │
│ ┌─────────────────────────────┐    │
│ │ Context Objects             │    │
│ │                             │    │
│ │ ThemeContext: { theme: "dark" }│ │
│ │ UserContext: { user: {...} }│    │
│ └─────────────────────────────┘    │
│                                     │
│ ┌─────────────────────────────┐    │
│ │ Zustand Store               │    │
│ │                             │    │
│ │ { count: 5, items: [...] }  │    │
│ └─────────────────────────────┘    │
└─────────────────────────────────────┘

すべてブラウザのメモリ上
ページリロードでクリアされる
永続化にはlocalStorageなどが必要
```

## ✅ メリット

### Context API
1. **React公式の機能**
   - 追加ライブラリ不要
   - 標準的なパターン

2. **シンプルな小規模アプリに最適**
   - 学習コストが低い
   - 設定が簡単

### Zustand
1. **最小限のボイラープレート**
   - Providerラッパー不要
   - シンプルなAPI

2. **高パフォーマンス**
   - 選択的な購読
   - 不要な再レンダリングを防ぐ

3. **開発者体験**
   - TypeScript完全サポート
   - DevToolsとの統合

## ⚠️ デメリット

### Context API
1. **パフォーマンス問題**
   - value変更で全子コンポーネント再レンダリング
   - 最適化が難しい

2. **複雑なネスト**
   - 複数のProviderでコードが読みづらい
   - "Provider地獄"

### Zustand
1. **学習コストデバッグ用ツールセットアップが必要
   - 公式ではないため、情報が少ない場合も

2. **追加の依存関係**
   - バンドルサイズの増加（ただし非常に軽量）

## 🛠️ ハンズオン

### 1. Context APIによるテーマ管理

`app/contexts/ThemeContext.tsx`を作成：

```bash
mkdir -p app/contexts
```

```tsx
'use client'

import { createContext, useContext, useState, ReactNode } from 'react'

type Theme = 'light' | 'dark'

interface ThemeContextType {
  theme: Theme
  toggleTheme: () => void
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined)

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light')

  const toggleTheme = () => {
    setTheme((prev) => (prev === 'light' ? 'dark' : 'light'))
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  )
}

export function useTheme() {
  const context = useContext(ThemeContext)
  if (context === undefined) {
    throw new Error('useTheme must be used within a ThemeProvider')
  }
  return context
}
```

`app/components/ThemeToggle.tsx`を作成：

```tsx
'use client'

import { useTheme } from '../contexts/ThemeContext'

export default function ThemeToggle() {
  const { theme, toggleTheme } = useTheme()

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">テーマ切り替え</h2>

      <div className={`p-6 rounded-lg ${theme === 'dark' ? 'bg-gray-800 text-white' : 'bg-gray-100 text-black'}`}>
        <p className="text-lg mb-4">
          現在のテーマ: <strong>{theme === 'dark' ? 'ダーク' : 'ライト'}</strong>
        </p>
        <button
          onClick={toggleTheme}
          className={`px-6 py-2 rounded font-semibold ${
            theme === 'dark'
              ? 'bg-white text-black hover:bg-gray-200'
              : 'bg-black text-white hover:bg-gray-800'
          }`}
        >
          テーマを切り替え
        </button>
      </div>

      <div className="mt-4 p-4 bg-blue-50 rounded text-sm">
        <p className="font-semibold">🎨 Context API の使用:</p>
        <ul className="mt-2 space-y-1">
          <li>• <code className="bg-white px-1">ThemeProvider</code> でアプリ全体をラップ</li>
          <li>• <code className="bg-white px-1">useTheme()</code> でどこからでもアクセス</li>
          <li>• プロップドリリング不要</li>
        </ul>
      </div>
    </div>
  )
}
```

### 2. Zustandのインストールと使用

```bash
npm install zustand
```

`app/stores/cartStore.ts`を作成：

```bash
mkdir -p app/stores
```

```typescript
import { create } from 'zustand'

interface CartItem {
  id: number
  name: string
  price: number
  quantity: number
}

interface CartStore {
  items: CartItem[]
  addItem: (item: Omit<CartItem, 'quantity'>) => void
  removeItem: (id: number) => void
  updateQuantity: (id: number, quantity: number) => void
  clearCart: () => void
  total: () => number
}

export const useCartStore = create<CartStore>((set, get) => ({
  items: [],

  addItem: (item) =>
    set((state) => {
      const existingItem = state.items.find((i) => i.id === item.id)
      if (existingItem) {
        return {
          items: state.items.map((i) =>
            i.id === item.id ? { ...i, quantity: i.quantity + 1 } : i
          ),
        }
      }
      return { items: [...state.items, { ...item, quantity: 1 }] }
    }),

  removeItem: (id) =>
    set((state) => ({
      items: state.items.filter((item) => item.id !== id),
    })),

  updateQuantity: (id, quantity) =>
    set((state) => ({
      items: state.items.map((item) =>
        item.id === id ? { ...item, quantity } : item
      ),
    })),

  clearCart: () => set({ items: [] }),

  total: () => {
    const state = get()
    return state.items.reduce((sum, item) => sum + item.price * item.quantity, 0)
  },
}))
```

`app/components/ShoppingCart.tsx`を作成：

```tsx
'use client'

import { useCartStore } from '../stores/cartStore'

export default function ShoppingCart() {
  const items = useCartStore((state) => state.items)
  const addItem = useCartStore((state) => state.addItem)
  const removeItem = useCartStore((state) => state.removeItem)
  const updateQuantity = useCartStore((state) => state.updateQuantity)
  const clearCart = useCartStore((state) => state.clearCart)
  const total = useCartStore((state) => state.total())

  const sampleProducts = [
    { id: 1, name: 'ノートPC', price: 120000 },
    { id: 2, name: 'マウス', price: 3000 },
    { id: 3, name: 'キーボード', price: 8000 },
  ]

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">ショッピングカート</h2>

      <div className="mb-6">
        <h3 className="font-semibold mb-3">商品を追加:</h3>
        <div className="grid grid-cols-3 gap-2">
          {sampleProducts.map((product) => (
            <button
              key={product.id}
              onClick={() => addItem(product)}
              className="p-3 bg-blue-50 hover:bg-blue-100 rounded text-sm"
            >
              <div className="font-semibold">{product.name}</div>
              <div className="text-gray-600">¥{product.price.toLocaleString()}</div>
            </button>
          ))}
        </div>
      </div>

      <div className="border-t pt-4">
        <h3 className="font-semibold mb-3">カート内容:</h3>
        {items.length === 0 ? (
          <p className="text-gray-500 py-4">カートは空です</p>
        ) : (
          <>
            <div className="space-y-2 mb-4">
              {items.map((item) => (
                <div
                  key={item.id}
                  className="flex items-center justify-between p-3 bg-gray-50 rounded"
                >
                  <div>
                    <p className="font-semibold">{item.name}</p>
                    <p className="text-sm text-gray-600">
                      ¥{item.price.toLocaleString()} × {item.quantity}
                    </p>
                  </div>
                  <div className="flex items-center gap-2">
                    <input
                      type="number"
                      min="1"
                      value={item.quantity}
                      onChange={(e) => updateQuantity(item.id, parseInt(e.target.value))}
                      className="w-16 px-2 py-1 border rounded"
                    />
                    <button
                      onClick={() => removeItem(item.id)}
                      className="text-red-500 hover:text-red-700 font-bold"
                    >
                      削除
                    </button>
                  </div>
                </div>
              ))}
            </div>

            <div className="border-t pt-4">
              <div className="flex justify-between items-center mb-4">
                <span className="text-xl font-bold">合計:</span>
                <span className="text-2xl font-bold text-blue-600">
                  ¥{total.toLocaleString()}
                </span>
              </div>
              <button
                onClick={clearCart}
                className="w-full bg-red-500 hover:bg-red-700 text-white font-bold py-2 px-4 rounded"
              >
                カートをクリア
              </button>
            </div>
          </>
        )}
      </div>

      <div className="mt-4 p-4 bg-green-50 rounded text-sm">
        <p className="font-semibold">⚡ Zustand の利点:</p>
        <ul className="mt-2 space-y-1">
          <li>• Provider不要、どこからでも<code className="bg-white px-1">useCartStore()</code></li>
          <li>• 必要な値だけ購読（選択的レンダリング）</li>
          <li>• TypeScript完全サポート</li>
          <li>• 軽量（約1KB）</li>
        </ul>
      </div>
    </div>
  )
}
```

### 3. 複数ストアの組み合わせ

`app/stores/userStore.ts`を作成：

```typescript
import { create } from 'zustand'

interface User {
  id: number
  name: string
  email: string
}

interface UserStore {
  user: User | null
  isAuthenticated: boolean
  login: (user: User) => void
  logout: () => void
}

export const useUserStore = create<UserStore>((set) => ({
  user: null,
  isAuthenticated: false,

  login: (user) => set({ user, isAuthenticated: true }),

  logout: () => set({ user: null, isAuthenticated: false }),
}))
```

`app/components/UserProfile.tsx`を作成：

```tsx
'use client'

import { useState } from 'react'
import { useUserStore } from '../stores/userStore'

export default function UserProfile() {
  const user = useUserStore((state) => state.user)
  const isAuthenticated = useUserStore((state) => state.isAuthenticated)
  const login = useUserStore((state) => state.login)
  const logout = useUserStore((state) => state.logout)

  const [name, setName] = useState('')
  const [email, setEmail] = useState('')

  const handleLogin = (e: React.FormEvent) => {
    e.preventDefault()
    login({
      id: Date.now(),
      name,
      email,
    })
    setName('')
    setEmail('')
  }

  if (isAuthenticated && user) {
    return (
      <div className="p-6 bg-white rounded-lg shadow-md">
        <h2 className="text-2xl font-bold mb-4">ユーザープロフィール</h2>

        <div className="p-4 bg-green-50 rounded mb-4">
          <p className="text-sm text-gray-600 mb-1">ログイン中</p>
          <p className="text-xl font-semibold">{user.name}</p>
          <p className="text-gray-600">{user.email}</p>
        </div>

        <button
          onClick={logout}
          className="w-full bg-red-500 hover:bg-red-700 text-white font-bold py-2 px-4 rounded"
        >
          ログアウト
        </button>
      </div>
    )
  }

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">ログイン</h2>

      <form onSubmit={handleLogin} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">名前</label>
          <input
            type="text"
            value={name}
            onChange={(e) => setName(e.target.value)}
            required
            className="w-full px-3 py-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">メール</label>
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            required
            className="w-full px-3 py-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <button
          type="submit"
          className="w-full bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
        >
          ログイン
        </button>
      </form>
    </div>
  )
}
```

### 4. デモページ

`app/state-demo/page.tsx`を作成：

```bash
mkdir -p app/state-demo
```

```tsx
'use client'

import { ThemeProvider } from '../contexts/ThemeContext'
import ThemeToggle from '../components/ThemeToggle'
import ShoppingCart from '../components/ShoppingCart'
import UserProfile from '../components/UserProfile'

export default function StateDemoPage() {
  return (
    <ThemeProvider>
      <main className="min-h-screen p-8 bg-gray-100">
        <div className="max-w-4xl mx-auto">
          <h1 className="text-4xl font-bold mb-8 text-center">
            状態管理デモ
          </h1>

          <div className="space-y-6">
            <section>
              <h2 className="text-2xl font-semibold mb-3">1. Context API - テーマ</h2>
              <ThemeToggle />
            </section>

            <section>
              <h2 className="text-2xl font-semibold mb-3">2. Zustand - カート</h2>
              <ShoppingCart />
            </section>

            <section>
              <h2 className="text-2xl font-semibold mb-3">3. Zustand - ユーザー</h2>
              <UserProfile />
            </section>
          </div>

          <div className="mt-8 p-6 bg-yellow-50 rounded-lg">
            <h2 className="text-2xl font-semibold mb-4">📊 比較</h2>
            <table className="w-full text-sm">
              <thead>
                <tr className="border-b">
                  <th className="text-left py-2">特徴</th>
                  <th className="text-left py-2">Context API</th>
                  <th className="text-left py-2">Zustand</th>
                </tr>
              </thead>
              <tbody>
                <tr className="border-b">
                  <td className="py-2">Provider必要</td>
                  <td className="py-2">✅ 必要</td>
                  <td className="py-2">❌ 不要</td>
                </tr>
                <tr className="border-b">
                  <td className="py-2">ボイラープレート</td>
                  <td className="py-2">多い</td>
                  <td className="py-2">少ない</td>
                </tr>
                <tr className="border-b">
                  <td className="py-2">パフォーマンス</td>
                  <td className="py-2">最適化が必要</td>
                  <td className="py-2">デフォルトで最適</td>
                </tr>
                <tr>
                  <td className="py-2">学習コスト</td>
                  <td className="py-2">低い</td>
                  <td className="py-2">低〜中</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </main>
    </ThemeProvider>
  )
}
```

## 🔍 重要な概念の整理

### いつContext、いつZustand？

```
Context API を使う場合:
- シンプルな状態（テーマ、言語設定など）
- 更新頻度が低い
- Reactの標準機能で済ませたい

Zustand を使う場合:
- 複雑な状態（カート、フォームなど）
- 更新頻度が高い
- パフォーマンスが重要
- 複数のストアを分割したい
```

## 📝 振り返りクイズ

1. Context APIで全コンポーネントが再レンダリングされるのはいつですか？
2. Zustandの最大の利点は何ですか？
3. useContextを使う前に必要な条件は何ですか？
4. 状態はどこに保存されていますか？

<details>
<summary>解答例を見る</summary>

1. Providerの`value`プロップが変更されたとき、そのProviderの下にあるすべての`useContext`を使用しているコンポーネントが再レンダリングされます。

2. 選択的な購読により、必要な値だけを取得でき、その値が変更されたときだけ再レンダリングされる点です。またProvider不要でコードがシンプルになります。

3. 対応するProviderコンポーネントでラップされている必要があります。Providerの外で使うとエラーになります。

4. ブラウザのメモリ（Heap）上に保存されています。Reactのコンポーネントツリー、Contextオブジェクト、またはZustandストアとして保持されます。ページをリロードすると失われます。

</details>

## 🎯 練習課題

以下を実装してみましょう：

1. **通知システム**
   - Zustandでトースト通知を管理
   - 自動で消える通知
   - 複数の通知を同時表示

2. **フォーム状態管理**
   - 複数ステップのフォーム
   - 各ステップの入力を保持
   - バリデーション状態も管理

3. **永続化**
   - ZustandのmiddlewareでlocalStorageに保存
   - ページリロード後も状態を復元

## 🚀 次のステップ

おめでとうございます！クライアントサイドフェーズを完了しました。

次の[Step 08: サーバーコンポーネント基礎](step-08-server-components.md)では、Next.jsの真価であるサーバーサイドレンダリングについて学び始めます。

---

**ポイントのまとめ**
- ✅ useStateはローカル、Contextはグローバル状態管理
- ✅ Context APIはシンプルだがパフォーマンスに注意
- ✅ Zustandは軽量で高パフォーマンス、Provider不要
- ✅ すべてブラウザのメモリ上で管理される
- ✅ 適切なツールを適切な場面で使い分ける
