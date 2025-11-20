# Step 03: クライアントコンポーネントの詳細

## 📋 このステップで学ぶこと

- クライアントコンポーネントの定義と特徴
- Reactフックの使用（useState、useEffect、useRef等）
- イベントハンドリングとユーザーインタラクション
- クライアント専用APIの活用

## 🎯 目的とユースケース

### 目的
- `'use client'`を使ったコンポーネントの特性を深く理解する
- Reactの標準機能をNext.jsでフル活用する
- インタラクティブなUIを実装できるようになる

### ユースケース

1. **フォーム入力とバリデーション**
   - リアルタイムのエラー表示
   - 入力値の即座のフィードバック

2. **モーダル・ドロップダウンなどのUI要素**
   - ユーザー操作で開閉するコンポーネント
   - ローカルな状態管理が必要

3. **アニメーションとトランジション**
   - ユーザー操作に応じた視覚効果
   - スムーズなUI遷移

4. **サードパーティライブラリの統合**
   - チャート、マップ、エディタなど
   - DOMを直接操作するライブラリ

## 🏗️ 技術的原理：クライアントコンポーネントの実行環境

### 完全な実行フロー

```
【初回ページロード】

1️⃣ サーバー側の処理
┌─────────────────────────────────────────────┐
│ ☁️  Next.js Server (Node.js環境)            │
│                                             │
│ ┌─────────────────────────────────────┐    │
│ │ クライアントコンポーネントの検出       │    │
│ │                                     │    │
│ │ 'use client' ディレクティブを発見    │    │
│ │         ↓                           │    │
│ │ このコンポーネントはバンドルに含める  │    │
│ │ サーバー側では実行しない             │    │
│ └─────────────────────────────────────┘    │
│                                             │
│ ┌─────────────────────────────────────┐    │
│ │ 初期HTMLの生成                       │    │
│ │                                     │    │
│ │ <div id="__next">                   │    │
│ │   <!-- プレースホルダー -->           │    │
│ │ </div>                              │    │
│ │ <script src="/chunks/client.js">    │    │
│ └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
                    ⬇️
            HTTP Response
                    ⬇️
2️⃣ ブラウザ側の処理
┌─────────────────────────────────────────────┐
│ 🌐 Browser Environment                     │
│                                             │
│ ┌─────────────────────────────────────┐    │
│ │ HTML受信 & レンダリング              │    │
│ │ (Browser Rendering Engine)          │    │
│ │                                     │    │
│ │ - DOMツリー構築                      │    │
│ │ - CSSOMツリー構築                    │    │
│ │ - レイアウト計算                     │    │
│ │ - Paint (初期表示)                   │    │
│ └─────────────────────────────────────┘    │
│                    ⬇️                       │
│ ┌─────────────────────────────────────┐    │
│ │ JavaScriptバンドルのダウンロード      │    │
│ │ (Network Stack)                     │    │
│ │                                     │    │
│ │ GET /_next/static/chunks/client.js  │    │
│ │ - HTTP/2 over TLS                   │    │
│ │ - OS TCP/IP stack使用               │    │
│ └─────────────────────────────────────┘    │
│                    ⬇️                       │
│ ┌─────────────────────────────────────┐    │
│ │ JavaScript実行                       │    │
│ │ (JavaScript Engine - V8等)          │    │
│ │                                     │    │
│ │ React.createElement() 実行           │    │
│ │         ↓                           │    │
│ │ 仮想DOMの構築                        │    │
│ │         ↓                           │    │
│ │ Reconciliation (差分計算)            │    │
│ └─────────────────────────────────────┘    │
│                    ⬇️                       │
│ ┌─────────────────────────────────────┐    │
│ │ Hydration (水和処理)                 │    │
│ │                                     │    │
│ │ 既存のDOMノードに機能を付与:          │    │
│ │ - イベントリスナーをアタッチ          │    │
│ │   (Browser Event API)               │    │
│ │ - Reactファイバーツリーを構築        │    │
│ │ - useState の初期化                  │    │
│ │ - useEffect の実行                   │    │
│ └─────────────────────────────────────┘    │
│                    ⬇️                       │
│ ┌─────────────────────────────────────┐    │
│ │ インタラクティブなUIの完成            │    │
│ │                                     │    │
│ │ ユーザーがボタンをクリック可能に      │    │
│ └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘

【ユーザーインタラクション後】

┌─────────────────────────────────────────────┐
│ 🌐 Browser (すべてクライアント側で完結)      │
│                                             │
│ ┌─────────────────────────────────────┐    │
│ │ 1️⃣ イベント発火                      │    │
│ │ (Browser Event System)              │    │
│ │                                     │    │
│ │ onClick イベント                     │    │
│ │    ↓                                │    │
│ │ Event Handler実行                    │    │
│ └─────────────────────────────────────┘    │
│                    ⬇️                       │
│ ┌─────────────────────────────────────┐    │
│ │ 2️⃣ 状態更新                          │    │
│ │ (React - useState)                  │    │
│ │                                     │    │
│ │ setCount(count + 1)                 │    │
│ │    ↓                                │    │
│ │ Reactのスケジューラーがキュー          │    │
│ └─────────────────────────────────────┘    │
│                    ⬇️                       │
│ ┌─────────────────────────────────────┐    │
│ │ 3️⃣ 再レンダリング                    │    │
│ │ (React Reconciliation)              │    │
│ │                                     │    │
│ │ 新しい仮想DOMツリーを生成             │    │
│ │    ↓                                │    │
│ │ 差分計算 (Diffing Algorithm)         │    │
│ │    ↓                                │    │
│ │ 最小限の変更を特定                   │    │
│ └─────────────────────────────────────┘    │
│                    ⬇️                       │
│ ┌─────────────────────────────────────┐    │
│ │ 4️⃣ DOM更新                           │    │
│ │ (Browser DOM API)                   │    │
│ │                                     │    │
│ │ element.textContent = newValue      │    │
│ │    ↓                                │    │
│ │ レンダリングエンジンが再描画          │    │
│ │    ↓                                │    │
│ │ 画面に変更が反映される                │    │
│ └─────────────────────────────────────┘    │
│                                             │
│ 💡 サーバーへの通信は発生しない              │
└─────────────────────────────────────────────┘
```

### Reactフックの実行環境

```
各Reactフックがどこで実行されるか:

┌──────────────────────────────────────────────┐
│ useState                                     │
├──────────────────────────────────────────────┤
│ 🌐 ブラウザ (JavaScript Engine)              │
│ - Reactのファイバーツリーに状態を保存         │
│ - メモリ上に状態を保持                        │
│ - 再レンダリング時も状態は保持される           │
└──────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│ useEffect                                    │
├──────────────────────────────────────────────┤
│ 🌐 ブラウザ (JavaScript Engine)              │
│ - コンポーネントのレンダリング後に実行        │
│ - ブラウザAPIに自由にアクセス可能             │
│ - 依存配列の変更を監視                        │
│ - クリーンアップ関数も実行                    │
└──────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│ useRef                                       │
├──────────────────────────────────────────────┤
│ 🌐 ブラウザ (JavaScript Engine)              │
│ - DOM要素への参照を保持                       │
│ - refObject.current でアクセス               │
│ - 変更しても再レンダリングされない            │
└──────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│ useContext                                   │
├──────────────────────────────────────────────┤
│ 🌐 ブラウザ (JavaScript Engine)              │
│ - Reactのコンテキストツリーから値を取得       │
│ - プロバイダーの値の変更を監視                │
└──────────────────────────────────────────────┘
```

### イベントハンドリングの詳細

```
ボタンクリックの処理フロー:

<button onClick={handleClick}>クリック</button>

1️⃣ ユーザーがクリック
    ↓
2️⃣ OSがマウスイベントをキャプチャ
    (OS Event System)
    ↓
3️⃣ ブラウザがイベントを受信
    (Browser Event System)
    ↓
4️⃣ Reactの合成イベント(SyntheticEvent)に変換
    (React Event Delegation)
    - クロスブラウザ互換性を確保
    - イベントプーリングで最適化
    ↓
5️⃣ handleClick 関数が実行される
    (JavaScript Engine)
    ↓
6️⃣ 状態更新や副作用が発生
    ↓
7️⃣ 必要に応じて再レンダリング
```

## ✅ メリット

1. **Reactの全機能を使用可能**
   - すべてのフック（useState、useEffect、useMemoなど）
   - カスタムフックも自由に使える

2. **リッチなユーザー体験**
   - 即座のフィードバック
   - サーバーラウンドトリップなしの高速な応答

3. **既存のReact知識が活かせる**
   - 従来のReact開発と同じ
   - コンポーネントライブラリも使用可能

4. **ブラウザAPIへのフルアクセス**
   - localStorage、IndexedDB
   - Canvas API、WebGL
   - Geolocation、MediaDevices

## ⚠️ デメリット

1. **JavaScriptバンドルサイズの増加**
   - すべてのコードがクライアントに送信される
   - パフォーマンスに影響

2. **初回レンダリングが遅い**
   - JavaScriptのダウンロードと実行が必要
   - Hydration完了まで操作不可

3. **SEO対策が必要**
   - 初期HTMLには内容が少ない
   - 動的コンテンツはクローラーに見えにくい

4. **セキュリティリスク**
   - APIキーなどの機密情報を含められない
   - すべてのコードがユーザーに見える

## 🛠️ ハンズオン

### 1. 基本的なフックの使用

`app/components/Counter.tsx`を作成：

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  const [isEven, setIsEven] = useState(true)

  useEffect(() => {
    setIsEven(count % 2 === 0)
    console.log('カウントが変更されました:', count)
  }, [count])

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">カウンター</h2>
      <div className="text-center">
        <p className="text-6xl font-bold mb-4">{count}</p>
        <p className="text-sm text-gray-600 mb-4">
          {isEven ? '偶数です' : '奇数です'}
        </p>
        <div className="space-x-2">
          <button
            onClick={() => setCount(count - 1)}
            className="bg-red-500 hover:bg-red-700 text-white font-bold py-2 px-4 rounded"
          >
            −1
          </button>
          <button
            onClick={() => setCount(0)}
            className="bg-gray-500 hover:bg-gray-700 text-white font-bold py-2 px-4 rounded"
          >
            リセット
          </button>
          <button
            onClick={() => setCount(count + 1)}
            className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
          >
            +1
          </button>
        </div>
      </div>

      <div className="mt-4 p-3 bg-blue-50 rounded text-sm">
        <p className="font-semibold">💡 使用している技術:</p>
        <ul className="list-disc list-inside mt-2 space-y-1">
          <li><code>useState</code>: count と isEven の状態管理</li>
          <li><code>useEffect</code>: count 変更時の副作用</li>
          <li><code>onClick</code>: ブラウザのイベントハンドラ</li>
        </ul>
      </div>
    </div>
  )
}
```

### 2. useRefでDOM要素を操作

`app/components/FocusInput.tsx`を作成：

```tsx
'use client'

import { useRef, useState } from 'react'

export default function FocusInput() {
  const inputRef = useRef<HTMLInputElement>(null)
  const [value, setValue] = useState('')

  const handleFocus = () => {
    inputRef.current?.focus()
  }

  const handleClear = () => {
    setValue('')
    inputRef.current?.focus()
  }

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">フォーカス制御</h2>

      <div className="space-y-4">
        <div>
          <input
            ref={inputRef}
            type="text"
            value={value}
            onChange={(e) => setValue(e.target.value)}
            placeholder="テキストを入力"
            className="w-full px-4 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div className="space-x-2">
          <button
            onClick={handleFocus}
            className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
          >
            フォーカスを当てる
          </button>
          <button
            onClick={handleClear}
            className="bg-gray-500 hover:bg-gray-700 text-white font-bold py-2 px-4 rounded"
          >
            クリア
          </button>
        </div>

        <div className="p-3 bg-green-50 rounded text-sm">
          <p className="font-semibold">💡 useRefの役割:</p>
          <ul className="list-disc list-inside mt-2 space-y-1">
            <li>DOM要素への直接アクセス</li>
            <li><code>inputRef.current</code>でinput要素を取得</li>
            <li><code>focus()</code>などのDOMメソッドを呼び出し</li>
            <li>値の変更では再レンダリングされない</li>
          </ul>
        </div>
      </div>
    </div>
  )
}
```

### 3. localStorageを使った永続化

`app/components/TodoList.tsx`を作成：

```tsx
'use client'

import { useState, useEffect } from 'react'

interface Todo {
  id: number
  text: string
  completed: boolean
}

export default function TodoList() {
  const [todos, setTodos] = useState<Todo[]>([])
  const [inputValue, setInputValue] = useState('')

  // localStorageから読み込み
  useEffect(() => {
    const saved = localStorage.getItem('todos')
    if (saved) {
      setTodos(JSON.parse(saved))
    }
  }, [])

  // todosが変更されたらlocalStorageに保存
  useEffect(() => {
    if (todos.length > 0) {
      localStorage.setItem('todos', JSON.stringify(todos))
    }
  }, [todos])

  const addTodo = () => {
    if (inputValue.trim()) {
      setTodos([
        ...todos,
        {
          id: Date.now(),
          text: inputValue,
          completed: false,
        },
      ])
      setInputValue('')
    }
  }

  const toggleTodo = (id: number) => {
    setTodos(
      todos.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    )
  }

  const deleteTodo = (id: number) => {
    setTodos(todos.filter((todo) => todo.id !== id))
  }

  return (
    <div className="p-6 bg-white rounded-lg shadow-md">
      <h2 className="text-2xl font-bold mb-4">TODOリスト</h2>

      <div className="flex mb-4">
        <input
          type="text"
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && addTodo()}
          placeholder="新しいタスクを入力"
          className="flex-1 px-4 py-2 border border-gray-300 rounded-l focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          onClick={addTodo}
          className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-6 rounded-r"
        >
          追加
        </button>
      </div>

      <ul className="space-y-2">
        {todos.map((todo) => (
          <li
            key={todo.id}
            className="flex items-center gap-2 p-3 bg-gray-50 rounded hover:bg-gray-100"
          >
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
              className="w-5 h-5"
            />
            <span
              className={`flex-1 ${
                todo.completed ? 'line-through text-gray-500' : ''
              }`}
            >
              {todo.text}
            </span>
            <button
              onClick={() => deleteTodo(todo.id)}
              className="text-red-500 hover:text-red-700 font-bold"
            >
              削除
            </button>
          </li>
        ))}
      </ul>

      {todos.length === 0 && (
        <p className="text-center text-gray-500 py-8">
          タスクがありません。新しいタスクを追加してください。
        </p>
      )}

      <div className="mt-4 p-3 bg-purple-50 rounded text-sm">
        <p className="font-semibold">💡 ブラウザAPIの使用:</p>
        <ul className="list-disc list-inside mt-2 space-y-1">
          <li><code>localStorage.getItem()</code>でデータ読み込み</li>
          <li><code>localStorage.setItem()</code>でデータ保存</li>
          <li>ページリロード後もデータが保持される</li>
          <li>すべての処理がブラウザ内で完結</li>
        </ul>
      </div>
    </div>
  )
}
```

### 4. デモページの作成

`app/demos/page.tsx`を作成：

```bash
mkdir -p app/demos
```

```tsx
'use client'

import Counter from '../components/Counter'
import FocusInput from '../components/FocusInput'
import TodoList from '../components/TodoList'

export default function DemosPage() {
  return (
    <main className="min-h-screen p-8 bg-gray-100">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-4xl font-bold mb-8 text-center">
          クライアントコンポーネントのデモ
        </h1>

        <div className="space-y-6">
          <Counter />
          <FocusInput />
          <TodoList />
        </div>

        <div className="mt-8 p-6 bg-yellow-50 rounded-lg">
          <h2 className="text-2xl font-semibold mb-4">🧪 動作確認</h2>
          <ol className="list-decimal list-inside space-y-2">
            <li>ブラウザのDevToolsを開く（F12）</li>
            <li>Consoleタブでログを確認</li>
            <li>Networkタブで通信を監視</li>
            <li>各コンポーネントを操作してみる</li>
            <li>ページをリロードしてTODOが保持されるか確認</li>
          </ol>
        </div>
      </div>
    </main>
  )
}
```

`http://localhost:3000/demos`でアクセスして動作を確認します。

## 🔍 重要な概念の整理

### クライアントコンポーネントの境界

```tsx
// ❌ サーバーコンポーネント内でフックは使えない
export default function ServerComponent() {
  const [count, setCount] = useState(0) // エラー！
  // ...
}

// ✅ 'use client'を付ければOK
'use client'
export default function ClientComponent() {
  const [count, setCount] = useState(0) // OK
  // ...
}
```

### 実行タイミング

```tsx
'use client'

import { useEffect } from 'react'

export default function Example() {
  console.log('A: レンダリング中') // ブラウザで実行

  useEffect(() => {
    console.log('B: マウント後') // レンダリング後に実行
  }, [])

  useEffect(() => {
    console.log('C: クリーンアップ')
    return () => {
      console.log('D: アンマウント時') // コンポーネント破棄時
    }
  }, [])

  return <div>Example</div>
}

// 実行順序:
// 1. A: レンダリング中
// 2. B: マウント後
// 3. C: クリーンアップ
// (コンポーネント破棄時)
// 4. D: アンマウント時
```

## 📝 振り返りクイズ

1. useEffectの第2引数（依存配列）が空配列`[]`の場合、いつ実行されますか？
2. useRefとuseStateの違いは何ですか？
3. localStorageはどこに保存されますか？サーバー側からアクセスできますか？
4. イベントハンドラ内で状態を更新すると、いつ再レンダリングされますか？

<details>
<summary>解答例を見る</summary>

1. コンポーネントのマウント時（初回レンダリング後）に1回だけ実行されます。アンマウント時にクリーンアップ関数があれば実行されます。

2. useStateは値が変更されると再レンダリングをトリガーしますが、useRefは値が変更されても再レンダリングされません。useRefは主にDOM要素への参照や、再レンダリングを引き起こしたくない値の保持に使います。

3. ブラウザのローカルストレージ（ディスク上）に保存されます。サーバー側からは直接アクセスできません。クライアント側（ブラウザ）専用のAPIです。

4. Reactは状態更新をバッチ処理します。イベントハンドラの実行が完了した後、まとめて再レンダリングされます（React 18以降はすべての更新が自動的にバッチされます）。

</details>

## 🎯 練習課題

以下の機能を持つコンポーネントを作成してみましょう：

1. **タイマー**
   - スタート/ストップボタン
   - リセットボタン
   - setIntervalとuseEffectを使用

2. **モーダルダイアログ**
   - 開く/閉じるボタン
   - 背景クリックで閉じる
   - ESCキーで閉じる（キーボードイベント）

3. **フォームバリデーション**
   - メールアドレスの形式チェック
   - リアルタイムエラー表示
   - 送信ボタンの有効/無効切り替え

## 🚀 次のステップ

このステップでは、クライアントコンポーネントで使えるReactフックとブラウザAPIについて学びました。

次の[Step 04: クライアントサイドデータフェッチング](step-04-client-data-fetching.md)では、APIからデータを取得する方法を学びます。

---

**ポイントのまとめ**
- ✅ `'use client'`でReactのすべてのフックが使える
- ✅ useStateは再レンダリングをトリガー、useRefはトリガーしない
- ✅ useEffectで副作用を管理、クリーンアップも忘れずに
- ✅ ブラウザAPI（localStorage等）は`'use client'`内でのみ使用可能
- ✅ すべての処理がブラウザ内で完結、サーバーへの通信なし
