# Step 09: サーバーサイドレンダリング（SSR）の詳細

## 📋 このステップで学ぶこと

- 動的なサーバーサイドレンダリング（SSR）の仕組み
- fetchのキャッシュ制御オプション
- `revalidate`による再検証
- ダイナミックレンダリングとスタティックレンダリングの違い

## 🎯 目的とユースケース

### 目的
- リクエストごとに最新データを取得して表示する
- ユーザーごとに異なるコンテンツを生成する
- 初回表示時から完全なHTMLを提供してSEO対策

### ユースケース

1. **個人化されたダッシュボード**
   - ログインユーザーごとの情報
   - リアルタイムなデータ表示

2. **最新ニュース・株価**
   - 常に最新の情報が必要
   - キャッシュなしまたは短時間のキャッシュ

3. **検索結果ページ**
   - クエリパラメータに応じた結果
   - リクエストごとに異なる内容

4. **ECサイトの在庫情報**
   - リアルタイムな在庫状況
   - カート情報の表示

## 🏗️ 技術的原理：SSRの完全な仕組み

### リクエストからレスポンスまで

```
【ユーザーがページにアクセス】

1️⃣ ブラウザからのリクエスト
┌──────────────────────────────────────┐
│ 🌐 Browser                          │
│                                      │
│ GET /dashboard                      │
│ Cookie: session=xyz123              │
└──────────────────────────────────────┘
         ⬇️ HTTP Request
    ネットワーク（TCP/IP）
         ⬇️
┌──────────────────────────────────────┐
│ ☁️  Vercel Edge Network             │
│ (CDN / Edge Functions)              │
│                                      │
│ - リクエストを受信                   │
│ - 地理的に最も近いサーバーへルーティング│
└──────────────────────────────────────┘
         ⬇️
┌──────────────────────────────────────────────┐
│ ☁️  Next.js Server (Node.js Runtime)        │
│                                              │
│ ┌──────────────────────────────────────┐    │
│ │ 2️⃣ ルーティング                       │    │
│ │ (Next.js App Router)                 │    │
│ │                                      │    │
│ │ /dashboard → app/dashboard/page.tsx  │    │
│ └──────────────────────────────────────┘    │
│         ⬇️                                   │
│ ┌──────────────────────────────────────┐    │
│ │ 3️⃣ サーバーコンポーネント実行         │    │
│ │ (React Server Components)            │    │
│ │                                      │    │
│ │ async function Page() {              │    │
│ │   const data = await fetch(...)      │    │
│ │   return <div>{data}</div>           │    │
│ │ }                                    │    │
│ └──────────────────────────────────────┘    │
│         ⬇️                                   │
│ ┌──────────────────────────────────────┐    │
│ │ 4️⃣ データフェッチング                 │    │
│ │                                      │    │
│ │ fetch('https://api.example.com', {   │    │
│ │   cache: 'no-store'  // SSR         │    │
│ │ })                                   │    │
│ └──────────────────────────────────────┘    │
│         ⬇️                                   │
┌──────────────────────────────────────────────┐
│ 🌍 外部API / データベース                    │
│                                              │
│ - ユーザー情報の取得                         │
│ - 最新データの取得                           │
│ - 集計処理など                               │
└──────────────────────────────────────────────┘
         ⬇️ データ返却
┌──────────────────────────────────────────────┐
│ ☁️  Next.js Server                          │
│                                              │
│ ┌──────────────────────────────────────┐    │
│ │ 5️⃣ HTMLレンダリング                   │    │
│ │ (React renderToHTML)                 │    │
│ │                                      │    │
│ │ <html>                               │    │
│ │   <body>                             │    │
│ │     <h1>ユーザー名</h1>               │    │
│ │     <div>最新データ</div>             │    │
│ │   </body>                            │    │
│ │ </html>                              │    │
│ └──────────────────────────────────────┘    │
│         ⬇️                                   │
│ ┌──────────────────────────────────────┐    │
│ │ 6️⃣ レスポンス生成                     │    │
│ │                                      │    │
│ │ - HTMLを生成                         │    │
│ │ - ヘッダー設定                        │    │
│ │ - Cache-Control: no-store           │    │
│ │   (キャッシュしない)                  │    │
│ └──────────────────────────────────────┘    │
└──────────────────────────────────────────────┘
         ⬇️ HTTP Response
┌──────────────────────────────────────┐
│ 🌐 Browser                          │
│                                      │
│ - 完全なHTMLを受信                    │
│ - 即座に表示（First Contentful Paint）│
│ - JavaScriptをダウンロード            │
│ - Hydration実行                      │
│ - インタラクティブに                  │
└──────────────────────────────────────┘

💡 毎回サーバーで処理されるため、
   常に最新データが表示される
```

### fetchのキャッシュオプション

```
Next.js 15のfetchは拡張されています:

┌─────────────────────────────────────────┐
│ cache: 'force-cache' (デフォルト)        │
├─────────────────────────────────────────┤
│ - 一度取得したら永続的にキャッシュ       │
│ - 静的生成（SSG）に近い動作             │
│ - ビルド時に取得したデータを使用         │
│                                         │
│ fetch('/api', { cache: 'force-cache' }) │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ cache: 'no-store' (SSR)                │
├─────────────────────────────────────────┤
│ - キャッシュしない                       │
│ - リクエストごとに毎回フェッチ           │
│ - 常に最新データ                        │
│                                         │
│ fetch('/api', { cache: 'no-store' })   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ next: { revalidate: 秒数 } (ISR)       │
├─────────────────────────────────────────┤
│ - 指定秒数後に再検証                    │
│ - 古いデータを返しつつ                   │
│   バックグラウンドで更新                 │
│                                         │
│ fetch('/api', {                         │
│   next: { revalidate: 60 } // 60秒      │
│ })                                      │
└─────────────────────────────────────────┘

実行場所: すべて ☁️  サーバー側
キャッシュ場所: Next.jsのData Cache（サーバー）
```

### Dynamic vs Static Rendering

```
Next.jsがレンダリング方式を決定:

┌────────────────────────────────────────┐
│ Static Rendering（静的）                │
├────────────────────────────────────────┤
│ - ビルド時に生成                        │
│ - CDNにキャッシュされる                 │
│ - すべてのユーザーに同じHTML             │
│                                        │
│ 条件:                                   │
│ ✅ Dynamic Functions未使用              │
│ ✅ cache: 'force-cache'                │
│ ✅ パラメータが固定                     │
└────────────────────────────────────────┘
         OR
┌────────────────────────────────────────┐
│ Dynamic Rendering（動的 = SSR）         │
├────────────────────────────────────────┤
│ - リクエストごとに生成                  │
│ - ユーザーごとに異なるHTML               │
│ - 最新データを取得                      │
│                                        │
│ 条件（以下のいずれか）:                  │
│ ✅ cache: 'no-store' 使用               │
│ ✅ cookies()やheaders()使用             │
│ ✅ searchParams使用                    │
│ ✅ 動的パラメータ                       │
└────────────────────────────────────────┘

Dynamic Functionsとは:
- cookies()      - Cookie読み取り
- headers()      - HTTPヘッダー読み取り
- searchParams   - クエリパラメータ
- fetch({ cache: 'no-store' })
```

## ✅ メリット

1. **常に最新のデータ**
   - リクエストごとにデータ取得
   - リアルタイム性が必要な場面に最適

2. **SEO対応**
   - 初回から完全なHTML
   - クローラーがコンテンツを認識

3. **個人化されたコンテンツ**
   - ユーザーごとに異なる表示
   - セッション情報を活用

4. **セキュリティ**
   - サーバー側で認証チェック
   - 機密データを安全に扱える

## ⚠️ デメリット

1. **サーバー負荷**
   - リクエストごとに処理が必要
   - スケーリングが重要

2. **レスポンス時間**
   - データ取得を待つ必要がある
   - ネットワーク遅延の影響

3. **コスト**
   - サーバーレス関数の実行回数が増加
   - Vercelの使用量に影響

4. **キャッシュの恩恵なし**
   - CDNキャッシュされない
   - 毎回計算が必要

## 🛠️ ハンズオン

### 1. 基本的なSSRページ

`app/ssr-demo/page.tsx`を作成：

```bash
mkdir -p app/ssr-demo
```

```tsx
// SSR: cache: 'no-store' を使用
async function getCurrentTime() {
  const res = await fetch('http://worldtimeapi.org/api/timezone/Asia/Tokyo', {
    cache: 'no-store' // SSR: 毎回取得
  })

  if (!res.ok) {
    return { datetime: new Date().toISOString() }
  }

  return res.json()
}

export default async function SSRPage() {
  const timeData = await getCurrentTime()
  const renderTime = new Date().toISOString()

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">SSR デモ</h1>

      <div className="bg-white rounded-lg shadow-md p-6 mb-6">
        <h2 className="text-2xl font-semibold mb-4">現在時刻（SSR）</h2>

        <div className="space-y-4">
          <div className="p-4 bg-blue-50 rounded">
            <p className="text-sm text-gray-600">API取得時刻:</p>
            <p className="text-2xl font-mono font-bold">
              {new Date(timeData.datetime).toLocaleString('ja-JP')}
            </p>
          </div>

          <div className="p-4 bg-green-50 rounded">
            <p className="text-sm text-gray-600">サーバーレンダリング時刻:</p>
            <p className="text-2xl font-mono font-bold">
              {new Date(renderTime).toLocaleString('ja-JP')}
            </p>
          </div>
        </div>

        <button
          onClick={() => window.location.reload()}
          className="mt-4 w-full bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded"
        >
          ページをリロード（時刻が更新されます）
        </button>
      </div>

      <div className="bg-blue-50 border-l-4 border-blue-500 p-6">
        <h3 className="font-bold text-lg mb-3">⚙️ SSRの特徴:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ <code className="bg-white px-2">cache: 'no-store'</code> でSSRを強制</li>
          <li>✅ リクエストごとに最新データを取得</li>
          <li>✅ リロードするたびに時刻が更新される</li>
          <li>✅ サーバー側で毎回処理される</li>
        </ul>
      </div>

      <div className="mt-6 bg-yellow-50 border-l-4 border-yellow-500 p-6">
        <h3 className="font-bold text-lg mb-3">🔍 確認方法:</h3>
        <ol className="list-decimal list-inside space-y-2 text-sm">
          <li>ページをリロード（F5）してみる</li>
          <li>時刻が毎回更新されることを確認</li>
          <li>DevToolsのNetworkタブで毎回サーバーリクエストを確認</li>
          <li>Response Headersに<code className="bg-white px-2">Cache-Control: no-store</code>があることを確認</li>
        </ol>
      </div>
    </main>
  )
}

// この設定でページ全体を動的にする
export const dynamic = 'force-dynamic'
```

### 2. Dynamic Functionsの使用

`app/ssr-demo/user/page.tsx`を作成：

```bash
mkdir -p app/ssr-demo/user
```

```tsx
import { cookies, headers } from 'next/headers'

export default async function UserPage() {
  // Dynamic Functions を使用するとSSRになる
  const cookieStore = cookies()
  const headersList = headers()

  const userAgent = headersList.get('user-agent') || 'Unknown'
  const sessionCookie = cookieStore.get('session')?.value || 'なし'

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">Dynamic Functions デモ</h1>

      <div className="bg-white rounded-lg shadow-md p-6 mb-6">
        <h2 className="text-2xl font-semibold mb-4">リクエスト情報</h2>

        <dl className="space-y-4">
          <div className="border-b pb-3">
            <dt className="text-sm font-semibold text-gray-600">User-Agent:</dt>
            <dd className="mt-1 text-sm font-mono break-all">{userAgent}</dd>
          </div>

          <div className="border-b pb-3">
            <dt className="text-sm font-semibold text-gray-600">Session Cookie:</dt>
            <dd className="mt-1 text-sm font-mono">{sessionCookie}</dd>
          </div>

          <div>
            <dt className="text-sm font-semibold text-gray-600">レンダリング時刻:</dt>
            <dd className="mt-1 text-sm font-mono">
              {new Date().toLocaleString('ja-JP')}
            </dd>
          </div>
        </dl>
      </div>

      <div className="bg-purple-50 border-l-4 border-purple-500 p-6">
        <h3 className="font-bold text-lg mb-3">🎯 Dynamic Functions:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ <code className="bg-white px-2">cookies()</code> - Cookie読み取り</li>
          <li>✅ <code className="bg-white px-2">headers()</code> - HTTPヘッダー読み取り</li>
          <li>✅ これらを使うと自動的にDynamic Rendering（SSR）になる</li>
          <li>✅ ユーザーごとに異なる情報を表示できる</li>
        </ul>
      </div>
    </main>
  )
}
```

### 3. searchParamsによるSSR

`app/ssr-demo/search/page.tsx`を作成：

```bash
mkdir -p app/ssr-demo/search
```

```tsx
interface SearchPageProps {
  searchParams: { [key: string]: string | string[] | undefined }
}

async function searchPosts(query: string) {
  if (!query) return []

  const res = await fetch(
    `https://jsonplaceholder.typicode.com/posts?q=${encodeURIComponent(query)}`,
    { cache: 'no-store' }
  )

  const posts = await res.json()

  // 簡易的な検索フィルタリング
  return posts.filter((post: any) =>
    post.title.toLowerCase().includes(query.toLowerCase()) ||
    post.body.toLowerCase().includes(query.toLowerCase())
  ).slice(0, 5)
}

export default async function SearchPage({ searchParams }: SearchPageProps) {
  const query = typeof searchParams.q === 'string' ? searchParams.q : ''
  const results = query ? await searchPosts(query) : []

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">検索ページ（SSR）</h1>

      <form method="GET" className="mb-6">
        <div className="flex gap-2">
          <input
            type="text"
            name="q"
            defaultValue={query}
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

      {query && (
        <div className="bg-white rounded-lg shadow-md p-6 mb-6">
          <h2 className="text-2xl font-semibold mb-4">
            「{query}」の検索結果: {results.length}件
          </h2>

          {results.length > 0 ? (
            <div className="space-y-4">
              {results.map((post: any) => (
                <article key={post.id} className="p-4 bg-gray-50 rounded">
                  <h3 className="font-semibold text-lg mb-2">{post.title}</h3>
                  <p className="text-gray-700 text-sm">{post.body}</p>
                </article>
              ))}
            </div>
          ) : (
            <p className="text-gray-500">結果が見つかりませんでした。</p>
          )}
        </div>
      )}

      <div className="bg-green-50 border-l-4 border-green-500 p-6">
        <h3 className="font-bold text-lg mb-3">🔍 searchParams:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ URLのクエリパラメータ（?q=...）を使用</li>
          <li>✅ searchParamsを使うと自動的にSSRになる</li>
          <li>✅ クエリごとに異なる結果をサーバー側で生成</li>
          <li>✅ SEO対策：検索結果もHTMLに含まれる</li>
        </ul>
      </div>
    </main>
  )
}
```

### 4. SSR vs SSG 比較ページ

`app/ssr-demo/comparison/page.tsx`を作成：

```bash
mkdir -p app/ssr-demo/comparison
```

```tsx
// SSRバージョン
async function getSSRData() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts/1', {
    cache: 'no-store' // SSR
  })
  return res.json()
}

// SSGバージョン（比較用）
async function getSSGData() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts/2', {
    cache: 'force-cache' // SSG
  })
  return res.json()
}

export default async function ComparisonPage() {
  const ssrData = await getSSRData()
  const ssgData = await getSSGData()
  const currentTime = new Date().toISOString()

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">SSR vs SSG 比較</h1>

      <div className="grid md:grid-cols-2 gap-6 mb-6">
        {/* SSR */}
        <div className="bg-blue-50 border-2 border-blue-500 rounded-lg p-6">
          <h2 className="text-xl font-bold mb-2 text-blue-700">
            SSR（Server-Side Rendering）
          </h2>
          <p className="text-sm mb-4 text-gray-600">cache: 'no-store'</p>

          <div className="bg-white rounded p-4 mb-4">
            <h3 className="font-semibold mb-2">{ssrData.title}</h3>
            <p className="text-sm text-gray-700">{ssrData.body}</p>
          </div>

          <div className="text-xs space-y-1">
            <p>✅ リクエストごとに生成</p>
            <p>✅ 常に最新データ</p>
            <p>⚠️ サーバー負荷あり</p>
            <p>⚠️ レスポンス時間長い</p>
          </div>
        </div>

        {/* SSG */}
        <div className="bg-green-50 border-2 border-green-500 rounded-lg p-6">
          <h2 className="text-xl font-bold mb-2 text-green-700">
            SSG（Static Site Generation）
          </h2>
          <p className="text-sm mb-4 text-gray-600">cache: 'force-cache'</p>

          <div className="bg-white rounded p-4 mb-4">
            <h3 className="font-semibold mb-2">{ssgData.title}</h3>
            <p className="text-sm text-gray-700">{ssgData.body}</p>
          </div>

          <div className="text-xs space-y-1">
            <p>✅ ビルド時に生成</p>
            <p>✅ CDNキャッシュ可能</p>
            <p>✅ 高速レスポンス</p>
            <p>⚠️ データは古い可能性</p>
          </div>
        </div>
      </div>

      <div className="bg-white rounded-lg shadow-md p-6 mb-6">
        <h3 className="font-semibold mb-3">現在のレンダリング時刻:</h3>
        <p className="text-2xl font-mono">{new Date(currentTime).toLocaleString('ja-JP')}</p>
        <p className="text-sm text-gray-600 mt-2">
          ページをリロードして時刻が更新されることを確認してください
        </p>
      </div>

      <div className="bg-gray-50 border-l-4 border-gray-500 p-6">
        <h3 className="font-bold text-lg mb-3">📊 使い分けの目安:</h3>
        <table className="w-full text-sm">
          <thead>
            <tr className="border-b">
              <th className="text-left py-2">条件</th>
              <th className="text-left py-2">推奨</th>
            </tr>
          </thead>
          <tbody>
            <tr className="border-b">
              <td className="py-2">常に最新データが必要</td>
              <td className="py-2 font-semibold text-blue-600">SSR</td>
            </tr>
            <tr className="border-b">
              <td className="py-2">ユーザーごとに異なる</td>
              <td className="py-2 font-semibold text-blue-600">SSR</td>
            </tr>
            <tr className="border-b">
              <td className="py-2">頻繁に更新されない</td>
              <td className="py-2 font-semibold text-green-600">SSG</td>
            </tr>
            <tr className="border-b">
              <td className="py-2">高速レスポンス重視</td>
              <td className="py-2 font-semibold text-green-600">SSG</td>
            </tr>
            <tr>
              <td className="py-2">定期的な更新が必要</td>
              <td className="py-2 font-semibold text-purple-600">ISR（次ステップ）</td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>
  )
}

// このページをSSRにする
export const dynamic = 'force-dynamic'
```

## 🔍 重要な概念の整理

### レンダリング方式の決定フロー

```
Next.jsがどのレンダリング方式を選ぶか:

ページをビルド/リクエスト
    ↓
Dynamic Functions使用？
(cookies, headers, searchParams)
    ├─ YES → Dynamic Rendering (SSR)
    └─ NO ↓
cache: 'no-store' 使用？
    ├─ YES → Dynamic Rendering (SSR)
    └─ NO ↓
revalidate設定あり？
    ├─ YES → ISR (Step 10で学習)
    └─ NO ↓
Static Rendering (SSG)
```

### キャッシュ戦略の比較

| オプション | レンダリング | キャッシュ | 更新タイミング |
|-----------|------------|----------|--------------|
| `cache: 'no-store'` | SSR | なし | 毎リクエスト |
| `cache: 'force-cache'` | SSG | 永続 | ビルド時のみ |
| `revalidate: 60` | ISR | 60秒 | 60秒後 |

## 📝 振り返りクイズ

1. `cache: 'no-store'`と`cache: 'force-cache'`の違いは何ですか？
2. Dynamic Functionsとは具体的に何ですか？3つ挙げてください
3. SSRのメリットとデメリットを1つずつ挙げてください
4. searchParamsを使うとなぜSSRになるのですか？

<details>
<summary>解答例を見る</summary>

1. `no-store`はリクエストごとに毎回データを取得（SSR）、`force-cache`は一度取得したデータを永続的にキャッシュ（SSG）します。

2. `cookies()` - Cookie読み取り、`headers()` - HTTPヘッダー読み取り、`searchParams` - URLクエリパラメータ。これらを使うと自動的にDynamic Renderingになります。

3. メリット: 常に最新のデータを表示できる。デメリット: リクエストごとにサーバー処理が必要でレスポンスが遅くなる可能性がある。

4. searchParamsはリクエストごとに異なる値を持つため、各リクエストに応じて動的にコンテンツを生成する必要があるからです。

</details>

## 🎯 練習課題

以下を実装してみましょう：

1. **ユーザーダッシュボード**
   - cookies()でセッション情報を取得
   - ユーザー名を表示
   - ログイン状態によって表示を変更

2. **リアルタイム天気情報**
   - 外部天気APIから最新データ取得
   - SSRで常に最新情報を表示
   - リロードで更新を確認

3. **パフォーマンス比較**
   - SSRとSSGの両方で同じページを作成
   - DevToolsでレスポンス時間を計測
   - 結果を比較表示

## 🚀 次のステップ

このステップでは、SSRの詳細とキャッシュ制御を学びました。

次の[Step 10: 静的サイト生成（SSG）とISR](step-10-ssg-isr.md)では、ビルド時の静的生成と段階的再生成について学びます。

---

**ポイントのまとめ**
- ✅ `cache: 'no-store'`でSSRを実現
- ✅ Dynamic Functionsを使うと自動的にSSR
- ✅ リクエストごとに最新データを取得
- ✅ SEO対応と個人化の両立が可能
- ✅ サーバー負荷とレスポンス時間のトレードオフに注意
