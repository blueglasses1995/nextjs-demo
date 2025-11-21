# Step 10: 静的サイト生成（SSG）とISR

## 📋 このステップで学ぶこと

- 静的サイト生成（SSG）の仕組み
- `generateStaticParams`による事前生成
- Incremental Static Regeneration（ISR）
- `revalidate`による段階的再生成

## 🎯 目的とユースケース

### 目的
- ビルド時にHTMLを生成して高速配信
- CDNキャッシュを活用してコスト削減
- 定期的な更新が必要なコンテンツをISRで対応

### ユースケース

1. **ブログ・ドキュメント**
   - 記事ページ
   - 更新頻度が低いコンテンツ

2. **商品カタログ**
   - 商品詳細ページ
   - 在庫以外は変わらない情報

3. **ニュースサイト**
   - 記事一覧・詳細
   - 定期的に新しい記事が追加される

4. **ランディングページ**
   - マーケティングページ
   - ほとんど変更されない

## 🏗️ 技術的原理：SSGとISRの仕組み

### SSG（Static Site Generation）

```
【ビルド時の処理】

開発者がビルド実行
    ↓
┌──────────────────────────────────────────┐
│ $ npm run build                          │
└──────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────────────┐
│ ☁️  ビルド環境（CI/CD）                        │
│                                                │
│ ┌────────────────────────────────────────┐    │
│ │ 1️⃣ generateStaticParams実行            │    │
│ │                                        │    │
│ │ export async function                  │    │
│ │ generateStaticParams() {               │    │
│ │   return [                             │    │
│ │     { id: '1' },                       │    │
│ │     { id: '2' },                       │    │
│ │     { id: '3' }                        │    │
│ │   ]                                    │    │
│ │ }                                      │    │
│ │                                        │    │
│ │ → 3ページ分のパラメータを生成            │    │
│ └────────────────────────────────────────┘    │
│         ↓                                      │
│ ┌────────────────────────────────────────┐    │
│ │ 2️⃣ 各ページのHTMLを生成                 │    │
│ │                                        │    │
│ │ /blog/1 → HTML生成                     │    │
│ │ /blog/2 → HTML生成                     │    │
│ │ /blog/3 → HTML生成                     │    │
│ │                                        │    │
│ │ データフェッチ・レンダリング            │    │
│ └────────────────────────────────────────┘    │
│         ↓                                      │
│ ┌────────────────────────────────────────┐    │
│ │ 3️⃣ .next/内に静的ファイル生成          │    │
│ │                                        │    │
│ │ .next/server/pages/                    │    │
│ │   ├─ blog/1.html                       │    │
│ │   ├─ blog/2.html                       │    │
│ │   └─ blog/3.html                       │    │
│ └────────────────────────────────────────┘    │
└────────────────────────────────────────────────┘
    ↓ デプロイ
┌────────────────────────────────────────────────┐
│ 🌐 CDN（Vercel Edge Network）                 │
│                                                │
│ すべてのHTMLファイルがキャッシュされる          │
│                                                │
│ ユーザーリクエスト → 即座にHTMLを返す           │
│ （サーバー処理なし）                            │
└────────────────────────────────────────────────┘

💡 ビルド時に1回だけ生成
💡 すべてのユーザーに同じHTMLを配信
💡 超高速・低コスト
```

### ISR（Incremental Static Regeneration）

```
【ISRの動作フロー】

ビルド時: 初回HTMLを生成
    ↓
┌────────────────────────────────────────────────┐
│ ユーザーAがアクセス（ビルド後すぐ）              │
└────────────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────────────┐
│ 🌐 CDN                                        │
│                                                │
│ キャッシュされたHTML（新鮮）を返す              │
│ revalidate時間のカウント開始                   │
└────────────────────────────────────────────────┘
    ↓ 60秒経過（revalidate: 60の場合）
┌────────────────────────────────────────────────┐
│ ユーザーBがアクセス（60秒後）                   │
└────────────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────────────┐
│ 🌐 CDN                                        │
│                                                │
│ 1️⃣ 古いキャッシュを返す（Stale）               │
│    ユーザーBは古いコンテンツを見る              │
│                                                │
│ 2️⃣ 同時にバックグラウンドで再生成をトリガー     │
└────────────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────────────┐
│ ☁️  Next.js Server                            │
│                                                │
│ バックグラウンドで:                             │
│ - 最新データを取得                              │
│ - 新しいHTMLを生成                             │
│ - CDNキャッシュを更新                          │
└────────────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────────────┐
│ ユーザーCがアクセス（再生成完了後）              │
└────────────────────────────────────────────────┘
    ↓
┌────────────────────────────────────────────────┐
│ 🌐 CDN                                        │
│                                                │
│ 新しいキャッシュを返す（Fresh）                 │
│ ユーザーCは最新コンテンツを見る                 │
└────────────────────────────────────────────────┘

💡 Stale-While-Revalidate戦略
💡 ユーザーは常に高速レスポンスを得る
💡 コンテンツは定期的に更新される
```

## ✅ メリット

### SSG
1. **最高速のレスポンス**
   - CDNから直接配信
   - サーバー処理ゼロ

2. **低コスト**
   - サーバーレス関数の実行なし
   - 帯域幅のみの課金

3. **高可用性**
   - CDNで世界中に配信
   - サーバーダウンの影響なし

### ISR
1. **SSGの速度 + 定期更新**
   - 高速レスポンス維持
   - 自動的なコンテンツ更新

2. **ビルド時間の短縮**
   - 全ページを事前生成不要
   - 人気ページのみ事前生成

3. **スケーラビリティ**
   - 無限のページ数に対応
   - オンデマンド生成

## ⚠️ デメリット

### SSG
1. **データの鮮度**
   - ビルド時の情報のまま
   - リアルタイム更新不可

2. **ビルド時間**
   - ページ数が多いと長時間
   - 全ページ再生成が必要

### ISR
1. **最初のユーザーは古いデータ**
   - revalidate後の最初のユーザー
   - Staleなコンテンツを見る

2. **複雑性の増加**
   - キャッシュ管理が必要
   - デバッグが難しい場合も

## 🛠️ ハンズオン

### 1. 基本的なSSG

`app/blog/[slug]/page.tsx`を作成：

```bash
mkdir -p app/blog/[slug]
```

```tsx
interface Post {
  id: number
  title: string
  body: string
}

// ビルド時に生成するページのパラメータリストを返す
export async function generateStaticParams() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts')
  const posts: Post[] = await res.json()

  // 最初の10件だけ事前生成
  return posts.slice(0, 10).map((post) => ({
    slug: post.id.toString(),
  }))
}

// 個別ページのデータ取得
async function getPost(slug: string) {
  const res = await fetch(
    `https://jsonplaceholder.typicode.com/posts/${slug}`,
    {
      cache: 'force-cache' // SSG: 永続キャッシュ
    }
  )

  if (!res.ok) {
    throw new Error('Failed to fetch post')
  }

  return res.json()
}

export default async function BlogPostPage({
  params,
}: {
  params: { slug: string }
}) {
  const post = await getPost(params.slug)
  const buildTime = new Date().toISOString()

  return (
    <main className="max-w-4xl mx-auto p-8">
      <article className="bg-white rounded-lg shadow-md p-8 mb-6">
        <h1 className="text-4xl font-bold mb-4">{post.title}</h1>
        <div className="prose max-w-none">
          <p className="text-gray-700 leading-relaxed">{post.body}</p>
        </div>
      </article>

      <div className="bg-green-50 border-l-4 border-green-500 p-6">
        <h3 className="font-bold text-lg mb-3">📄 SSG（静的生成）:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ ビルド時にHTMLを生成: {new Date(buildTime).toLocaleString('ja-JP')}</li>
          <li>✅ <code className="bg-white px-2">generateStaticParams</code>で事前生成</li>
          <li>✅ リロードしても時刻は変わらない（静的HTML）</li>
          <li>✅ CDNから超高速配信</li>
        </ul>
      </div>
    </main>
  )
}

// メタデータも生成
export async function generateMetadata({
  params,
}: {
  params: { slug: string }
}) {
  const post = await getPost(params.slug)

  return {
    title: post.title,
    description: post.body.substring(0, 100),
  }
}
```

### 2. ISRの実装

`app/news/[id]/page.tsx`を作成：

```bash
mkdir -p app/news/[id]
```

```tsx
interface NewsItem {
  id: number
  title: string
  body: string
  userId: number
}

// 事前生成するページ（人気記事など）
export async function generateStaticParams() {
  // 最初の5件だけ事前生成
  return [
    { id: '1' },
    { id: '2' },
    { id: '3' },
    { id: '4' },
    { id: '5' },
  ]
}

async function getNews(id: string) {
  const res = await fetch(
    `https://jsonplaceholder.typicode.com/posts/${id}`,
    {
      next: { revalidate: 60 } // ISR: 60秒ごとに再検証
    }
  )

  if (!res.ok) {
    throw new Error('Failed to fetch news')
  }

  return res.json()
}

export default async function NewsPage({
  params,
}: {
  params: { id: string }
}) {
  const news = await getNews(params.id)
  const renderTime = new Date().toISOString()

  return (
    <main className="max-w-4xl mx-auto p-8">
      <article className="bg-white rounded-lg shadow-md p-8 mb-6">
        <div className="mb-4 text-sm text-gray-500">
          記事ID: {news.id} | 著者ID: {news.userId}
        </div>
        <h1 className="text-4xl font-bold mb-6">{news.title}</h1>
        <div className="prose max-w-none">
          <p className="text-gray-700 text-lg leading-relaxed">{news.body}</p>
        </div>
      </article>

      <div className="bg-purple-50 border-l-4 border-purple-500 p-6">
        <h3 className="font-bold text-lg mb-3">🔄 ISR（段階的再生成）:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ <code className="bg-white px-2">revalidate: 60</code> - 60秒ごとに再検証</li>
          <li>✅ 最後の生成時刻: {new Date(renderTime).toLocaleString('ja-JP')}</li>
          <li>✅ 60秒以内は同じHTML（キャッシュ）</li>
          <li>✅ 60秒後の最初のアクセスで再生成トリガー</li>
          <li>✅ 再生成中も古いHTMLを返す（Stale-While-Revalidate）</li>
        </ul>

        <div className="mt-4 p-3 bg-white rounded">
          <p className="text-xs font-semibold mb-2">💡 動作確認方法:</p>
          <ol className="text-xs space-y-1 list-decimal list-inside">
            <li>このページを開く</li>
            <li>60秒待つ</li>
            <li>リロードする（古いキャッシュが返される）</li>
            <li>数秒待ってからもう一度リロード（新しいHTMLが返される）</li>
          </ol>
        </div>
      </div>
    </main>
  )
}
```

### 3. On-Demand Revalidation

`app/api/revalidate/route.ts`を作成：

```bash
mkdir -p app/api/revalidate
```

```typescript
import { revalidatePath, revalidateTag } from 'next/cache'
import { NextRequest, NextResponse } from 'next/server'

export async function POST(request: NextRequest) {
  const secret = request.nextUrl.searchParams.get('secret')

  // シークレットキーで保護
  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ message: 'Invalid secret' }, { status: 401 })
  }

  const path = request.nextUrl.searchParams.get('path')

  if (path) {
    // 特定のパスを再検証
    revalidatePath(path)
    return NextResponse.json({ revalidated: true, path })
  }

  return NextResponse.json({
    message: 'Missing path parameter'
  }, { status: 400 })
}
```

### 4. SSG一覧ページ

`app/blog/page.tsx`を作成：

```tsx
interface Post {
  id: number
  title: string
  body: string
}

async function getPosts() {
  const res = await fetch(
    'https://jsonplaceholder.typicode.com/posts?_limit=10',
    {
      cache: 'force-cache' // SSG
    }
  )

  return res.json()
}

export default async function BlogPage() {
  const posts: Post[] = await getPosts()

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8">ブログ記事一覧（SSG）</h1>

      <div className="space-y-4 mb-6">
        {posts.map((post) => (
          <a
            key={post.id}
            href={`/blog/${post.id}`}
            className="block p-6 bg-white rounded-lg shadow hover:shadow-md transition"
          >
            <h2 className="text-2xl font-semibold mb-2">{post.title}</h2>
            <p className="text-gray-600 line-clamp-2">{post.body}</p>
          </a>
        ))}
      </div>

      <div className="bg-blue-50 border-l-4 border-blue-500 p-6">
        <h3 className="font-bold text-lg mb-3">📄 このページもSSG:</h3>
        <ul className="space-y-2 text-sm">
          <li>✅ ビルド時に記事一覧を生成</li>
          <li>✅ すべてのユーザーに同じHTMLを配信</li>
          <li>✅ CDNキャッシュで超高速</li>
          <li>✅ 記事クリックで詳細ページへ（これもSSG）</li>
        </ul>
      </div>
    </main>
  )
}
```

## 🔍 重要な概念の整理

### generateStaticParams の役割

```typescript
// ビルド時に呼ばれる特別な関数
export async function generateStaticParams() {
  // 生成したいページのパラメータリストを返す
  return [
    { slug: 'post-1' },
    { slug: 'post-2' },
    { slug: 'post-3' },
  ]
}

// これにより以下のページが生成される:
// - /blog/post-1
// - /blog/post-2
// - /blog/post-3
```

### Revalidation戦略の比較

| 方法 | タイミング | ユースケース |
|------|----------|-------------|
| `cache: 'force-cache'` | ビルド時のみ | 変更されないコンテンツ |
| `revalidate: 60` | 60秒ごと | 定期的に更新されるコンテンツ |
| `revalidatePath()` | API呼び出し時 | 手動で更新をトリガー |
| `revalidateTag()` | API呼び出し時 | タグ付きデータの更新 |

## 📝 振り返りクイズ

1. `generateStaticParams`はいつ実行されますか？
2. ISRの「Stale-While-Revalidate」とはどういう意味ですか？
3. `revalidate: 60`と設定した場合、60秒後にアクセスしたユーザーは何を見ますか？
4. SSGとISRの最大の違いは何ですか？

<details>
<summary>解答例を見る</summary>

1. ビルド時（`npm run build`実行時）に1回だけ実行されます。返されたパラメータの数だけページが事前生成されます。

2. 古い（Stale）データをまず返し、同時にバックグラウンドで再検証（Revalidate）する戦略です。ユーザーは常に高速レスポンスを得られます。

3. 古いキャッシュ（Staleなコンテンツ）を見ます。ただしそのアクセスがバックグラウンドで再生成をトリガーし、次のユーザーは新しいコンテンツを見られます。

4. SSGはビルド時に1回だけ生成し、その後更新されません。ISRは定期的（revalidate秒数ごと）に自動で再生成され、新しいコンテンツを反映します。

</details>

## 🎯 練習課題

以下を実装してみましょう：

1. **商品カタログ**
   - generateStaticParamsで商品一覧を生成
   - ISRで1時間ごとに価格情報を更新
   - 商品詳細ページを実装

2. **ドキュメントサイト**
   - Markdownファイルから静的ページ生成
   - 目次の自動生成
   - パンくずリストの実装

3. **On-Demand Revalidation**
   - CMSからWebhookを受け取る
   - 特定のページを手動で再生成
   - 成功/失敗のレスポンスを返す

## 🚀 次のステップ

このステップでは、SSGとISRによる効率的な静的生成を学びました。

次の[Step 11: Server Actions - フォーム処理](step-11-server-actions-forms.md)では、サーバー側でのフォーム処理について学びます。

---

**ポイントのまとめ**
- ✅ `generateStaticParams`でビルド時にページを事前生成
- ✅ `cache: 'force-cache'`でSSG、`revalidate`でISR
- ✅ ISRはSSGの速度と定期更新を両立
- ✅ On-Demand RevalidationでCMSと連携
- ✅ 適切なキャッシュ戦略でパフォーマンスとコストを最適化
