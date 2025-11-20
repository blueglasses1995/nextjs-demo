# Step 01: Next.jsプロジェクトセットアップとクライアントサイドレンダリング基礎

## 📋 このステップで学ぶこと

- Next.js 15プロジェクトの作成方法
- クライアントサイドレンダリング（CSR）の仕組み
- `'use client'`ディレクティブの役割と使い方
- React 18のハイドレーションの仕組み

## 🎯 目的とユースケース

### 目的
- Next.jsの開発環境を構築する
- Reactの経験を活かして、まずはクライアントサイドレンダリングから理解を深める
- Next.jsが「デフォルトではサーバーコンポーネント」という特性を理解した上で、意図的にCSRを選択できるようになる

### ユースケース
クライアントサイドレンダリングが適している場面：

1. **インタラクティブなUI要素**
   - ボタンクリック、フォーム入力などのイベントハンドラが必要
   - useState、useEffectなどのReactフックを使用

2. **ブラウザAPIが必要な処理**
   - localStorage、sessionStorage
   - window、document、navigator
   - WebSocket、リアルタイム通信

3. **個人化されたコンテンツ**
   - ユーザーごとに異なる表示（ログイン状態など）
   - クライアント側でのみ取得できる情報

## 🏗️ 技術的原理：CSRの仕組み

### 処理フローの全体像

```
【初回リクエスト】
┌──────────────────────────────────────────────────────┐
│ 1️⃣ ユーザーがブラウザでURLにアクセス                     │
│    👤 User → 🌐 Browser                              │
│    https://example.com/                              │
└──────────────────────────────────────────────────────┘
                        ⬇️
              HTTP GET リクエスト
              (ネットワーク層: TCP/IP)
                        ⬇️
┌──────────────────────────────────────────────────────┐
│ 2️⃣ Next.jsサーバーが最小限のHTMLを生成                   │
│ ☁️  Next.js Server (Node.js環境 - Vercel等)          │
│                                                      │
│ ┌────────────────────────────────────┐              │
│ │ Next.js Routing (App Router)      │              │
│ │ ファイルシステムベースのルーティング   │              │
│ └────────────────────────────────────┘              │
│                   ⬇️                                 │
│ ┌────────────────────────────────────┐              │
│ │ HTML生成                            │              │
│ │ - 基本的なHTML構造                   │              │
│ │ - JavaScriptバンドルへの参照         │              │
│ │ - CSSへの参照                       │              │
│ └────────────────────────────────────┘              │
│                                                      │
│ 生成されるHTML例:                                     │
│ <html>                                              │
│   <head>                                            │
│     <script src="/_next/static/chunks/main.js">    │
│   </head>                                           │
│   <body>                                            │
│     <div id="__next"></div>                        │
│   </body>                                           │
│ </html>                                             │
└──────────────────────────────────────────────────────┘
                        ⬇️
              HTTP レスポンス
              (HTML + メタデータ)
                        ⬇️
┌──────────────────────────────────────────────────────┐
│ 3️⃣ ブラウザがHTMLを受信・解析                            │
│ 🌐 Browser Environment                              │
│                                                      │
│ ┌────────────────────────────────────┐              │
│ │ Browser Rendering Engine           │              │
│ │ (Chromium/WebKit/Gecko)           │              │
│ │ - HTMLパース                        │              │
│ │ - DOMツリー構築                     │              │
│ │ - CSSパースとスタイル計算            │              │
│ └────────────────────────────────────┘              │
│                   ⬇️                                 │
│ ┌────────────────────────────────────┐              │
│ │ JavaScript Engine (V8 etc.)       │              │
│ │ - main.jsダウンロード開始           │              │
│ │ - Reactバンドルのロード             │              │
│ └────────────────────────────────────┘              │
└──────────────────────────────────────────────────────┘
                        ⬇️
              追加のHTTP GETリクエスト
              (JavaScriptファイル取得)
                        ⬇️
┌──────────────────────────────────────────────────────┐
│ 4️⃣ JavaScriptバンドルのダウンロードと実行                 │
│ 🌐 Browser - JavaScript Engine                      │
│                                                      │
│ ┌────────────────────────────────────┐              │
│ │ React 18 - Client Side            │              │
│ │                                   │              │
│ │ ┌──────────────────────────────┐  │              │
│ │ │ 'use client' コンポーネント   │  │              │
│ │ │ - useState                   │  │              │
│ │ │ - useEffect                  │  │              │
│ │ │ - イベントハンドラ            │  │              │
│ │ │ - ブラウザAPI呼び出し         │  │              │
│ │ └──────────────────────────────┘  │              │
│ │                                   │              │
│ │ ⬇️ Hydration (水和処理)            │              │
│ │                                   │              │
│ │ 既存のDOMにReactの機能を付与        │              │
│ │ - イベントリスナーをアタッチ        │              │
│ │ - 状態管理の初期化                │              │
│ └────────────────────────────────────┘              │
│                   ⬇️                                 │
│ ┌────────────────────────────────────┐              │
│ │ DOM Manipulation                  │              │
│ │ (Browser DOM API)                 │              │
│ │ - document.getElementById()       │              │
│ │ - element.addEventListener()      │              │
│ └────────────────────────────────────┘              │
└──────────────────────────────────────────────────────┘
                        ⬇️
┌──────────────────────────────────────────────────────┐
│ 5️⃣ インタラクティブなUIの完成                            │
│ 👤 ユーザーはボタンクリックなどの操作が可能               │
│                                                      │
│ 以降のユーザー操作:                                   │
│ - イベント発火 → JavaScript実行                       │
│ - 状態更新 → Reactの仮想DOM更新                       │
│ - 仮想DOMの差分計算 → 実DOMへの反映                    │
│                                                      │
│ 💡すべてブラウザ内で完結（サーバーへの通信なし）         │
└──────────────────────────────────────────────────────┘
```

### 各層の役割の詳細

#### 🌐 ブラウザ側（クライアント）
- **JavaScript Engine (V8, JavaScriptCore等)**
  - Reactのコードを実行
  - 仮想DOMの計算
  - イベントハンドラの実行

- **DOM API (ブラウザ標準API)**
  - DOMの操作
  - イベントリスナーの管理
  - レンダリングツリーの更新

- **Rendering Engine (Blink, WebKit等)**
  - HTMLのパース
  - CSSの解析と適用
  - 画面への描画（Paint）

- **Network Stack (OS + ブラウザ)**
  - HTTP/HTTPSリクエスト
  - TLS/SSL暗号化
  - TCP/IP通信

#### ☁️ サーバー側（Next.js on Node.js）
- **Next.js Framework**
  - ルーティング管理
  - 初回HTMLの生成
  - 静的アセット（JS/CSS）の配信
  - ビルド時の最適化

- **Node.js Runtime**
  - HTTPサーバー機能
  - ファイルシステムアクセス
  - 環境変数の管理

#### 🔄 Hydration（水和処理）の詳細

Hydrationは、サーバーから送られた静的HTMLに、クライアント側でReactの機能を「注入」するプロセスです：

```
【Before Hydration】
<button id="btn">クリック</button>
├─ ただのHTML要素
└─ クリックしても何も起こらない

        ⬇️ React Hydration

【After Hydration】
<button id="btn" onClick={handleClick}>クリック</button>
├─ Reactコンポーネントとして管理
├─ イベントハンドラが有効
└─ 状態変更で再レンダリング可能
```

## ✅ メリット

1. **Reactの標準的な開発体験**
   - useStateやuseEffectなど、既存のReact知識がそのまま使える
   - イベントハンドラも従来通り

2. **ブラウザAPIへのフルアクセス**
   - localStorage、geolocation、WebRTCなど制限なし
   - window、documentオブジェクトを自由に使用

3. **リッチなインタラクション**
   - リアルタイムで動的なUIが作成可能
   - サーバーとの通信なしに高速な応答

4. **デバッグが容易**
   - ブラウザのDevToolsで直接デバッグ可能
   - React DevToolsで状態を確認

## ⚠️ デメリット

1. **初回表示が遅い**
   - JavaScriptのダウンロードと実行が完了するまでインタラクティブにならない
   - バンドルサイズが大きいとさらに遅延

2. **SEOに不利**
   - 初回HTMLにコンテンツが含まれない
   - 検索エンジンのクローラーがJavaScript実行を待たない場合がある

3. **JavaScript必須**
   - JavaScriptが無効だと何も表示されない
   - ネットワークが遅い環境でUXが悪化

4. **バンドルサイズの増加**
   - すべてのロジックがクライアントに送信される
   - データフェッチングのコードもバンドルに含まれる

## 🛠️ ハンズオン

### 1. Next.jsプロジェクトの作成

ターミナルで以下のコマンドを実行します：

```bash
# プロジェクトの作成
npx create-next-app@latest step-01-csr-demo

# 対話的な質問への回答例
✔ Would you like to use TypeScript? … Yes
✔ Would you like to use ESLint? … Yes
✔ Would you like to use Tailwind CSS? … Yes
✔ Would you like your code inside a `src/` directory? … No
✔ Would you like to use App Router? … Yes
✔ Would you like to use Turbopack for next dev? … Yes
✔ Would you like to customize the import alias (@/* by default)? … No

# プロジェクトディレクトリへ移動
cd step-01-csr-demo

# 開発サーバーの起動
npm run dev
```

ブラウザで `http://localhost:3000` を開いて、Next.jsのウェルカムページが表示されることを確認します。

### 2. プロジェクト構造の確認

作成されたファイルを確認します：

```
step-01-csr-demo/
├── app/                    # App Router（Next.js 13+）
│   ├── layout.tsx         # ルートレイアウト
│   ├── page.tsx           # トップページ
│   └── globals.css        # グローバルスタイル
├── public/                # 静的ファイル
├── next.config.ts         # Next.js設定
├── package.json           # 依存パッケージ
└── tsconfig.json          # TypeScript設定
```

### 3. 最初のクライアントコンポーネントを作成

`app/page.tsx`を以下のように書き換えます：

```tsx
'use client'  // ← このディレクティブがポイント！

import { useState } from 'react'

export default function Home() {
  const [count, setCount] = useState(0)

  const handleClick = () => {
    setCount(count + 1)
  }

  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <div className="text-center">
        <h1 className="text-4xl font-bold mb-8">
          クライアントサイドレンダリング デモ
        </h1>

        <div className="bg-gray-100 p-8 rounded-lg shadow-md">
          <p className="text-6xl font-bold mb-4">{count}</p>
          <button
            onClick={handleClick}
            className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
          >
            カウントアップ
          </button>
        </div>

        <div className="mt-8 text-left max-w-md">
          <h2 className="text-2xl font-semibold mb-4">💡 何が起こっている？</h2>
          <ul className="list-disc list-inside space-y-2 text-gray-700">
            <li>このコンポーネントは <code className="bg-gray-200 px-1">'use client'</code> を使用</li>
            <li><code className="bg-gray-200 px-1">useState</code> がブラウザで実行されている</li>
            <li>ボタンクリックはブラウザのイベントハンドラ</li>
            <li>カウントの更新はReactの仮想DOMで処理</li>
            <li>サーバーへの通信は発生しない</li>
          </ul>
        </div>
      </div>
    </main>
  )
}
```

### 4. 'use client'ディレクティブの実験

**実験1: 'use client'を削除してみる**

`'use client'`をコメントアウトまたは削除してください：

```tsx
// 'use client'  ← コメントアウト

import { useState } from 'react'
// ...
```

ブラウザをリロードすると、以下のようなエラーが表示されます：

```
Error: useState only works in Client Components. Add the "use client" directive at the top of the file to use it.
```

これは、Next.jsがデフォルトで**サーバーコンポーネント**として扱うためです。
サーバー側ではuseStateのようなクライアント専用フックは使えません。

**実験2: 'use client'を元に戻す**

再び`'use client'`を追加して、正常に動作することを確認します。

### 5. ブラウザDevToolsで確認

開発者ツールを開いて（F12キー）、以下を確認してみましょう：

**Networkタブ**
- 初回アクセス時にどのファイルがダウンロードされるか確認
- `_next/static/chunks/`配下のJavaScriptファイルを確認
- ボタンクリック時に新たなネットワークリクエストが**発生しない**ことを確認

**Elementsタブ**
- 初回HTMLの`<div id="__next">`を確認
- ボタンクリック時にDOMがどう変化するか観察

**Consoleタブ**
- 以下のコードを追加して、どこで実行されるか確認：

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function Home() {
  const [count, setCount] = useState(0)

  useEffect(() => {
    console.log('✅ このログはブラウザのコンソールに表示される')
    console.log('🌐 Window object:', typeof window !== 'undefined' ? 'Available' : 'Not available')
  }, [])

  // ... 以下同じ
}
```

### 6. ブラウザAPIの使用例

クライアントコンポーネントならブラウザAPIも使えます：

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function Home() {
  const [count, setCount] = useState(0)
  const [windowWidth, setWindowWidth] = useState(0)

  useEffect(() => {
    // 初回のwindow幅を取得
    setWindowWidth(window.innerWidth)

    // リサイズイベントのリスナー
    const handleResize = () => {
      setWindowWidth(window.innerWidth)
    }

    window.addEventListener('resize', handleResize)

    // クリーンアップ
    return () => {
      window.removeEventListener('resize', handleResize)
    }
  }, [])

  const handleClick = () => {
    setCount(count + 1)
  }

  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <div className="text-center">
        <h1 className="text-4xl font-bold mb-8">
          クライアントサイドレンダリング デモ
        </h1>

        <div className="bg-gray-100 p-8 rounded-lg shadow-md">
          <p className="text-6xl font-bold mb-4">{count}</p>
          <button
            onClick={handleClick}
            className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
          >
            カウントアップ
          </button>

          <div className="mt-6 p-4 bg-white rounded">
            <p className="text-sm text-gray-600">
              ウィンドウ幅: <span className="font-bold">{windowWidth}px</span>
            </p>
            <p className="text-xs text-gray-500 mt-2">
              ブラウザのwindowオブジェクトから取得
            </p>
          </div>
        </div>

        <div className="mt-8 text-left max-w-md">
          <h2 className="text-2xl font-semibold mb-4">💡 何が起こっている？</h2>
          <ul className="list-disc list-inside space-y-2 text-gray-700">
            <li><code className="bg-gray-200 px-1">window.innerWidth</code>でブラウザAPIを使用</li>
            <li><code className="bg-gray-200 px-1">addEventListener</code>でイベント監視</li>
            <li>ウィンドウリサイズで状態が更新される</li>
            <li>すべてブラウザ内で完結</li>
          </ul>
        </div>
      </div>
    </main>
  )
}
```

## 🔍 重要な概念の整理

### 'use client' vs サーバーコンポーネント

| 項目 | 'use client' | サーバーコンポーネント（デフォルト） |
|------|-------------|----------------------------|
| 実行場所 | ブラウザ（クライアント側） | サーバー（Node.js環境） |
| Reactフック | すべて使用可能 | 使用不可 |
| イベントハンドラ | 使用可能 | 使用不可 |
| ブラウザAPI | 使用可能 | 使用不可 |
| バンドルサイズ | JavaScriptバンドルに含まれる | バンドルに含まれない |
| 初回レンダリング | Hydration後に動作 | HTMLとして即座に表示 |

### Next.jsにおけるCSRの位置づけ

```
Next.jsのレンダリング戦略

┌──────────────────────────────────────────┐
│ App Router（Next.js 13+のデフォルト）      │
│                                          │
│ すべてのコンポーネントは                    │
│ 最初は「サーバーコンポーネント」             │
└──────────────────────────────────────────┘
                  │
                  ├─ 'use client'なし
                  │  → サーバーコンポーネント
                  │     (Step 08で学習)
                  │
                  └─ 'use client'あり
                     → クライアントコンポーネント
                        (このステップで学習中)
                        ┌─────────────────────┐
                        │ ・useState          │
                        │ ・useEffect         │
                        │ ・イベントハンドラ    │
                        │ ・ブラウザAPI        │
                        └─────────────────────┘
```

## 📝 振り返りクイズ

1. `'use client'`ディレクティブは何のために必要ですか？
2. Hydrationとは何ですか？いつ発生しますか？
3. クライアントサイドレンダリングの最大のデメリットは何ですか？
4. `window`オブジェクトにアクセスするには、どのディレクティブが必要ですか？

<details>
<summary>解答例を見る</summary>

1. Next.jsにそのコンポーネントをクライアント側で実行することを明示的に伝えるため。デフォルトではサーバーコンポーネントとして扱われるため、ReactフックやブラウザAPIを使う場合は必須。

2. サーバーから送られた静的HTMLに、クライアント側でReactの機能（イベントハンドラ、状態管理など）を付与するプロセス。初回ページロード時、JavaScriptバンドルのダウンロードと実行後に発生する。

3. 初回表示が遅いこと。JavaScriptのダウンロード、パース、実行が完了するまでインタラクティブにならない。バンドルサイズが大きいとさらに遅延する。

4. `'use client'`ディレクティブが必要。サーバーコンポーネントでは`window`は存在しない（Node.js環境にはwindowオブジェクトがない）。

</details>

## 🎯 練習課題

以下の機能を持つクライアントコンポーネントを作成してみましょう：

1. **localStorageを使ったカウンターの永続化**
   - カウント値をlocalStorageに保存
   - ページリロード後も値を保持

2. **現在時刻の表示**
   - `setInterval`を使って1秒ごとに更新
   - useEffectでクリーンアップ処理も実装

3. **ダークモードの切り替え**
   - ボタンで背景色を切り替え
   - 状態をlocalStorageに保存

<details>
<summary>ヒント</summary>

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function Practice() {
  const [count, setCount] = useState(0)

  // ヒント1: useEffectでlocalStorageから読み込み
  useEffect(() => {
    const saved = localStorage.getItem('count')
    if (saved) {
      setCount(parseInt(saved, 10))
    }
  }, [])

  // ヒント2: カウント変更時にlocalStorageに保存
  useEffect(() => {
    localStorage.setItem('count', count.toString())
  }, [count])

  // ... 残りの実装
}
```

</details>

## 🚀 次のステップ

このステップでは、Next.jsプロジェクトの作成とクライアントサイドレンダリングの基礎を学びました。

次の[Step 02: App Routerとファイルベースルーティング](step-02-app-router.md)では、Next.js特有のルーティングシステムについて学びます。

---

**ポイントのまとめ**
- ✅ Next.jsは**デフォルトでサーバーコンポーネント**
- ✅ `'use client'`でクライアントコンポーネントに切り替え
- ✅ Reactフック、イベントハンドラ、ブラウザAPIを使うには`'use client'`が必須
- ✅ Hydrationによって静的HTMLに機能が追加される
- ✅ CSRは初回表示が遅いがインタラクティブなUIに最適
