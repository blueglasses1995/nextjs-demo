# Step 11-20: 高度な機能（詳細版）

ここではStep 11から20までの高度な機能をまとめて説明します。各機能の詳細な実装例とベストプラクティスを学びましょう。

---

## Step 11: Server Actions - フォーム処理

### 📋 概要
- `'use server'`ディレクティブの使用
- フォームの送信とサーバー側処理
- プログレッシブエンハンスメント（JavaScriptなしでも動作）

### 🏗️ 技術的原理

```
【Server Actionsの動作】

フォーム送信
    ↓
┌────────────────────────────────────┐
│ 🌐 Browser                        │
│                                    │
│ <form action={serverAction}>      │
│   <input name="email" />          │
│   <button>送信</button>            │
│ </form>                           │
└────────────────────────────────────┘
    ↓ POST リクエスト
┌────────────────────────────────────┐
│ ☁️  Next.js Server                │
│                                    │
│ 'use server'                       │
│ async function serverAction(       │
│   formData: FormData              │
│ ) {                               │
│   const email = formData.get('email')│
│   // DB保存、メール送信など         │
│   revalidatePath('/')             │
│ }                                 │
└────────────────────────────────────┘

💡 JavaScriptなしでも動作
💡 型安全なサーバー処理
```

### 🛠️ 実装例

```tsx
// app/actions.ts
'use server'

import { revalidatePath } from 'next/cache'

export async function submitForm(formData: FormData) {
  const name = formData.get('name') as string
  const email = formData.get('email') as string

  // サーバー側での処理
  console.log('受信データ:', { name, email })

  // データベース保存（例）
  // await db.users.create({ name, email })

  // 特定のパスを再検証
  revalidatePath('/thank-you')

  return { success: true, message: '送信完了！' }
}
```

```tsx
// app/contact/page.tsx
import { submitForm } from '../actions'

export default function ContactPage() {
  return (
    <main className="max-w-2xl mx-auto p-8">
      <h1 className="text-3xl font-bold mb-6">お問い合わせ</h1>

      <form action={submitForm} className="space-y-4">
        <div>
          <label className="block mb-2">お名前</label>
          <input
            name="name"
            required
            className="w-full px-4 py-2 border rounded"
          />
        </div>

        <div>
          <label className="block mb-2">メールアドレス</label>
          <input
            name="email"
            type="email"
            required
            className="w-full px-4 py-2 border rounded"
          />
        </div>

        <button
          type="submit"
          className="bg-blue-500 text-white px-6 py-2 rounded"
        >
          送信
        </button>
      </form>
    </main>
  )
}
```

### ✅ メリット
- JavaScriptなしでも動作（プログレッシブエンハンスメント）
- 型安全なサーバー処理
- CSRF保護が自動的に適用

### ⚠️ デメリット
- Next.js専用の機能
- デバッグが難しい場合がある

---

## Step 12: Server Actions - データ更新と再検証

### 📋 概要
- `revalidatePath`によるパスの再検証
- `revalidateTag`によるタグベースの再検証
- 楽観的更新（Optimistic Updates）

### 🛠️ 実装例

```tsx
// app/actions.ts
'use server'

import { revalidatePath, revalidateTag } from 'next/cache'

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string
  const body = formData.get('body') as string

  // データベースに保存
  // await db.posts.create({ title, body })

  // 投稿一覧ページを再検証
  revalidatePath('/posts')

  // 'posts'タグの付いたすべてのキャッシュを無効化
  revalidateTag('posts')

  return { success: true }
}

export async function deletePost(id: string) {
  // await db.posts.delete(id)
  revalidatePath('/posts')
  revalidateTag('posts')
}
```

### Tag-based Revalidation

```tsx
// データ取得時にタグを付ける
async function getPosts() {
  const res = await fetch('https://api.example.com/posts', {
    next: {
      tags: ['posts'], // このタグを付ける
      revalidate: 3600
    }
  })
  return res.json()
}

// Server Actionでタグを無効化
'use server'
export async function updatePost() {
  // 更新処理...
  revalidateTag('posts') // 'posts'タグのキャッシュをすべて無効化
}
```

---

## Step 13: Route Handlers（APIルート）

### 📋 概要
- REST APIエンドポイントの作成
- GET、POST、PUT、DELETE、PATCHメソッド
- リクエスト/レスポンスの処理

### 🛠️ 実装例

```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server'

// GET /api/users
export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams
  const query = searchParams.get('q')

  // データベースから取得
  // const users = await db.users.findMany({ where: { name: query } })

  const users = [
    { id: 1, name: 'Alice', email: 'alice@example.com' },
    { id: 2, name: 'Bob', email: 'bob@example.com' },
  ]

  return NextResponse.json({ users })
}

// POST /api/users
export async function POST(request: NextRequest) {
  const body = await request.json()

  // バリデーション
  if (!body.name || !body.email) {
    return NextResponse.json(
      { error: 'Name and email are required' },
      { status: 400 }
    )
  }

  // データベースに保存
  // const user = await db.users.create(body)

  return NextResponse.json(
    { message: 'User created', user: body },
    { status: 201 }
  )
}
```

```typescript
// app/api/users/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server'

// GET /api/users/:id
export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const id = params.id
  // const user = await db.users.findUnique({ where: { id } })

  return NextResponse.json({ id, name: 'User ' + id })
}

// DELETE /api/users/:id
export async function DELETE(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  // await db.users.delete({ where: { id: params.id } })

  return NextResponse.json({ message: 'User deleted' })
}
```

### CORS設定

```typescript
// app/api/public/route.ts
export async function GET(request: NextRequest) {
  const response = NextResponse.json({ data: 'public data' })

  // CORSヘッダーを設定
  response.headers.set('Access-Control-Allow-Origin', '*')
  response.headers.set('Access-Control-Allow-Methods', 'GET, POST, OPTIONS')

  return response
}
```

---

## Step 14: ミドルウェア

### 📋 概要
- リクエストをインターセプト
- 認証チェック、リダイレクト
- ヘッダーの追加・変更

### 🛠️ 実装例

```typescript
// middleware.ts（プロジェクトルート）
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl

  // 認証チェック
  if (pathname.startsWith('/dashboard')) {
    const token = request.cookies.get('session')?.value

    if (!token) {
      // ログインページにリダイレクト
      return NextResponse.redirect(new URL('/login', request.url))
    }
  }

  // A/Bテスト
  if (pathname === '/') {
    const bucket = Math.random() < 0.5 ? 'a' : 'b'
    const response = NextResponse.next()
    response.cookies.set('bucket', bucket)
    return response
  }

  // カスタムヘッダー追加
  const response = NextResponse.next()
  response.headers.set('x-custom-header', 'my-value')

  return response
}

// ミドルウェアを適用するパス
export const config = {
  matcher: [
    '/dashboard/:path*',
    '/',
    '/api/:path*',
  ],
}
```

### 認証チェックの例

```typescript
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

const protectedPaths = ['/dashboard', '/profile', '/settings']

export function middleware(request: NextRequest) {
  const isProtected = protectedPaths.some(path =>
    request.nextUrl.pathname.startsWith(path)
  )

  if (isProtected) {
    const session = request.cookies.get('session')

    if (!session) {
      const loginUrl = new URL('/login', request.url)
      loginUrl.searchParams.set('from', request.nextUrl.pathname)
      return NextResponse.redirect(loginUrl)
    }
  }

  return NextResponse.next()
}
```

---

## Step 15: ストリーミングとSuspense

### 📋 概要
- React Suspenseによる段階的表示
- `loading.tsx`による自動ローディングUI
- ストリーミングSSR

### 🛠️ 実装例

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return (
    <div className="animate-pulse space-y-4">
      <div className="h-8 bg-gray-200 rounded w-1/4"></div>
      <div className="h-64 bg-gray-200 rounded"></div>
    </div>
  )
}
```

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'

async function SlowComponent() {
  await new Promise(resolve => setTimeout(resolve, 3000))
  return <div className="bg-green-50 p-4">ゆっくり読み込まれるコンテンツ</div>
}

async function FastComponent() {
  return <div className="bg-blue-50 p-4">すぐ表示されるコンテンツ</div>
}

export default function DashboardPage() {
  return (
    <main className="p-8">
      <h1 className="text-3xl font-bold mb-6">ダッシュボード</h1>

      {/* すぐ表示 */}
      <FastComponent />

      {/* Suspenseで囲む */}
      <Suspense fallback={<div>読み込み中...</div>}>
        <SlowComponent />
      </Suspense>
    </main>
  )
}
```

---

## Step 16: 並列ルートとインターセプトルート

### 📋 概要
- `@folder`による並列ルート
- `(.)`によるインターセプトルート
- モーダルの実装

### 🛠️ ディレクトリ構造

```
app/
├── @modal/          # 並列ルート（モーダル用）
│   └── (.)photo/
│       └── [id]/
│           └── page.tsx
├── photo/
│   └── [id]/
│       └── page.tsx
└── layout.tsx
```

```tsx
// app/layout.tsx
export default function Layout({
  children,
  modal,
}: {
  children: React.ReactNode
  modal: React.ReactNode
}) {
  return (
    <html>
      <body>
        {children}
        {modal} {/* モーダルスロット */}
      </body>
    </html>
  )
}
```

```tsx
// app/@modal/(.)photo/[id]/page.tsx
export default function PhotoModal({
  params,
}: {
  params: { id: string }
}) {
  return (
    <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center">
      <div className="bg-white p-8 rounded-lg">
        <h2>Photo {params.id} (モーダル)</h2>
        <button onClick={() => window.history.back()}>閉じる</button>
      </div>
    </div>
  )
}
```

---

## Step 17: 画像最適化とメタデータ

### 📋 概要
- `next/image`による自動最適化
- `next/font`によるフォント最適化
- `metadata` APIによるSEO対策

### 🛠️ 実装例

```tsx
// app/page.tsx
import Image from 'next/image'
import { Metadata } from 'next'

// メタデータの設定
export const metadata: Metadata = {
  title: 'ホームページ | My App',
  description: 'Next.jsを使った最新のWebアプリケーション',
  openGraph: {
    title: 'ホームページ',
    description: '素晴らしいアプリです',
    images: ['/og-image.jpg'],
  },
  twitter: {
    card: 'summary_large_image',
  },
}

export default function HomePage() {
  return (
    <main>
      <h1>ホームページ</h1>

      {/* 画像の最適化 */}
      <Image
        src="/hero.jpg"
        alt="Hero image"
        width={1200}
        height={600}
        priority // LCP最適化
        placeholder="blur" // ぼかしプレースホルダー
      />

      {/* 外部画像 */}
      <Image
        src="https://example.com/image.jpg"
        alt="External image"
        width={800}
        height={400}
        unoptimized={false} // 最適化を有効化
      />
    </main>
  )
}
```

### フォント最適化

```tsx
// app/layout.tsx
import { Inter, Noto_Sans_JP } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
})

const notoSansJP = Noto_Sans_JP({
  subsets: ['latin'],
  weight: ['400', '700'],
})

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ja" className={notoSansJP.className}>
      <body>{children}</body>
    </html>
  )
}
```

---

## Step 18: 認証とセキュリティ

### 📋 概要
- NextAuth.jsの統合
- セッション管理
- 保護されたルート

### 🛠️ セットアップ

```bash
npm install next-auth@beta
```

```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth'
import GitHub from 'next-auth/providers/github'

const handler = NextAuth({
  providers: [
    GitHub({
      clientId: process.env.GITHUB_ID!,
      clientSecret: process.env.GITHUB_SECRET!,
    }),
  ],
  callbacks: {
    async session({ session, token }) {
      session.user.id = token.sub!
      return session
    },
  },
})

export { handler as GET, handler as POST }
```

```tsx
// app/providers.tsx
'use client'

import { SessionProvider } from 'next-auth/react'

export default function Providers({ children }: { children: React.ReactNode }) {
  return <SessionProvider>{children}</SessionProvider>
}
```

```tsx
// app/dashboard/page.tsx
import { getServerSession } from 'next-auth'
import { redirect } from 'next/navigation'

export default async function DashboardPage() {
  const session = await getServerSession()

  if (!session) {
    redirect('/login')
  }

  return (
    <main>
      <h1>ダッシュボード</h1>
      <p>ようこそ、{session.user?.name}さん</p>
    </main>
  )
}
```

---

## Step 19: パフォーマンス最適化

### 📋 主要な最適化手法

1. **バンドル分析**
```bash
npm install @next/bundle-analyzer
```

```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})

module.exports = withBundleAnalyzer({
  // Next.js設定
})
```

2. **Dynamic Import**
```tsx
import dynamic from 'next/dynamic'

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <p>読み込み中...</p>,
  ssr: false, // クライアントのみ
})
```

3. **キャッシュ戦略**
- SSG: 変更されないページ
- ISR: 定期的に更新されるページ
- SSR: リアルタイムデータ

---

## Step 20: Vercelデプロイ

### 📋 デプロイ手順

1. **Vercelアカウント作成**
   - https://vercel.com でサインアップ

2. **GitHubリポジトリ連携**
```bash
git push origin main
```

3. **Vercel CLIでデプロイ**
```bash
npm install -g vercel
vercel login
vercel
```

4. **環境変数の設定**
   - Vercelダッシュボードで設定
   - `.env.local`の内容を登録

5. **プレビューデプロイ**
   - プルリクエストごとに自動デプロイ
   - URLで確認可能

### 本番環境設定

```javascript
// next.config.js
module.exports = {
  images: {
    domains: ['example.com'], // 外部画像ドメイン
  },
  env: {
    CUSTOM_KEY: process.env.CUSTOM_KEY,
  },
  headers: async () => {
    return [
      {
        source: '/api/:path*',
        headers: [
          { key: 'Access-Control-Allow-Origin', value: '*' },
        ],
      },
    ]
  },
}
```

---

## 🎯 全ステップ完了後の学習

これですべての20ステップが完了です！以下を試してみましょう：

1. **実際のプロジェクトを作成**
   - ブログ、ECサイト、ダッシュボードなど
   - 学んだ技術をすべて活用

2. **Next.js公式ドキュメントを読む**
   - https://nextjs.org/docs

3. **コミュニティに参加**
   - GitHub Discussions
   - Discord

4. **継続的な学習**
   - 新機能のキャッチアップ
   - ベストプラクティスの更新

おめでとうございます！ 🎉

---

**Next.jsマスターへの道のりを歩んでいます！**
