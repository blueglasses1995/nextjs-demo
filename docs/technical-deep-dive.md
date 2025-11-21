# Next.js SSR/SSG/ISR 技術的詳細解説

## 🎯 この資料について

Next.jsのレンダリング戦略（SSR、SSG、ISR）がどのような技術的原理で成り立っているかを、インフラ、HTTP仕様、ブラウザ仕様のレベルまで深掘りして解説します。

---

## 1. ホスティングインフラストラクチャの全体像

### Vercelにデプロイした場合の構成

```
【グローバルなインフラ構成】

👤 ユーザー（東京）
    ↓ HTTPS（TLS 1.3）
    ↓ TCP/IP
    ↓
┌─────────────────────────────────────────────────┐
│ 🌐 Vercel Edge Network（CDN）                  │
│ 世界中に配置されたエッジサーバー                  │
│                                                 │
│ 主要都市にPOP（Point of Presence）:             │
│ - 東京（Tokyo）                                 │
│ - シンガポール（Singapore）                      │
│ - サンフランシスコ（San Francisco）              │
│ - ニューヨーク（New York）                      │
│ - ロンドン（London）                            │
│ - フランクフルト（Frankfurt）                   │
│ etc... 100+ locations worldwide                │
│                                                 │
│ 役割:                                           │
│ ✅ 静的アセット（HTML, CSS, JS, 画像）のキャッシュ│
│ ✅ 地理的に最も近いサーバーから配信               │
│ ✅ DDoS保護                                     │
│ ✅ SSL/TLS終端                                  │
└─────────────────────────────────────────────────┘
    ↓ 動的コンテンツが必要な場合
    ↓
┌─────────────────────────────────────────────────┐
│ ☁️  Vercel Serverless Functions                │
│ (AWS Lambda + カスタム実装)                      │
│                                                 │
│ リージョン:                                      │
│ - us-east-1 (バージニア) - デフォルト            │
│ - or その他選択可能なリージョン                  │
│                                                 │
│ 仕様:                                           │
│ - Node.js 18.x / 20.x ランタイム                │
│ - 最大実行時間: 10秒（Hobby）/ 60秒（Pro）       │
│ - 最大メモリ: 1024MB（Hobby）/ 3008MB（Pro）    │
│ - コールドスタート: 〜500ms                      │
│ - ウォームスタート: 〜50ms                       │
│                                                 │
│ 実行内容:                                        │
│ ✅ Next.jsサーバーコンポーネントの実行            │
│ ✅ SSRのHTMLレンダリング                         │
│ ✅ APIルートの実行                               │
│ ✅ Server Actionsの実行                         │
└─────────────────────────────────────────────────┘
    ↓ データ取得が必要な場合
    ↓
┌─────────────────────────────────────────────────┐
│ 💾 データソース                                  │
│                                                 │
│ - データベース（PostgreSQL, MySQL, MongoDB）     │
│ - 外部API                                       │
│ - ファイルストレージ（S3等）                      │
└─────────────────────────────────────────────────┘
```

---

## 2. SSG（Static Site Generation）の技術的詳細

### 2.1 ビルド時の処理フロー

```
【ビルドプロセス】

開発者のローカル or CI/CD環境
    ↓
$ npm run build
    ↓
┌─────────────────────────────────────────────────┐
│ Next.js Build Process（Node.js環境）            │
│                                                 │
│ 1️⃣ ページの検出                                 │
│    app/                                         │
│    ├── page.tsx           → /                  │
│    ├── about/page.tsx     → /about             │
│    └── blog/[slug]/page.tsx → 動的ルート         │
│                                                 │
│ 2️⃣ generateStaticParams の実行                 │
│    export async function generateStaticParams() {│
│      const posts = await fetchPosts()          │
│      return posts.map(p => ({ slug: p.slug })) │
│    }                                            │
│    → [{ slug: 'post-1' }, { slug: 'post-2' }]  │
│                                                 │
│ 3️⃣ 各ページのレンダリング（並列実行）            │
│    ┌────────────┐  ┌────────────┐             │
│    │ /          │  │ /about     │             │
│    │ レンダリング│  │ レンダリング│             │
│    └────────────┘  └────────────┘             │
│    ┌────────────┐  ┌────────────┐             │
│    │/blog/post-1│  │/blog/post-2│             │
│    │ レンダリング│  │ レンダリング│             │
│    └────────────┘  └────────────┘             │
│                                                 │
│    各ページで:                                   │
│    - データフェッチ（fetch with cache: 'force-cache'）│
│    - React Server Componentsの実行              │
│    - HTMLの生成                                 │
│    - メタデータの生成                            │
└─────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────┐
│ 4️⃣ 出力ファイルの生成                            │
│                                                 │
│ .next/                                          │
│ ├── static/                                     │
│ │   ├── chunks/          # JavaScriptバンドル   │
│ │   │   ├── app-*.js                           │
│ │   │   ├── framework-*.js                     │
│ │   │   └── main-*.js                          │
│ │   └── css/             # CSSファイル          │
│ │       └── app-*.css                           │
│ ├── server/                                     │
│ │   ├── app/                                    │
│ │   │   ├── index.html          # /            │
│ │   │   ├── about.html           # /about      │
│ │   │   └── blog/                              │
│ │   │       ├── post-1.html      # /blog/post-1│
│ │   │       └── post-2.html      # /blog/post-2│
│ │   └── pages-manifest.json                     │
│ └── BUILD_ID                                    │
│                                                 │
│ ファイル形式:                                    │
│ - HTML: 完全にレンダリングされたHTML             │
│ - JS: Minify & Gzip圧縮済み                     │
│ - CSS: Minify & Autoprefixer適用済み            │
└─────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────┐
│ 5️⃣ Vercelへのデプロイ                           │
│                                                 │
│ すべてのファイルがCDNにアップロード:              │
│ - HTML → Edge Networkの各POPにレプリケート      │
│ - JS/CSS → 同様に配布                           │
│ - 画像 → 最適化されてCDNに配置                  │
└─────────────────────────────────────────────────┘
```

### 2.2 SSGのリクエスト処理（実行時）

```
【ユーザーが /blog/post-1 にアクセス】

┌─────────────────────────────────────────────────┐
│ 👤 ユーザーのブラウザ                            │
│                                                 │
│ 1️⃣ DNSルックアップ                              │
│    example.com → Vercelの anycast IP            │
│    (Geo-DNSで最寄りのPOPを返す)                  │
│                                                 │
│ 2️⃣ TCP接続確立                                  │
│    Three-way handshake                         │
│    SYN → SYN-ACK → ACK                         │
│                                                 │
│ 3️⃣ TLS/SSLハンドシェイク                        │
│    TLS 1.3使用:                                 │
│    - ClientHello                               │
│    - ServerHello + Certificate                 │
│    - Finished                                  │
│    所要時間: 〜1 RTT（1往復）                    │
│                                                 │
│ 4️⃣ HTTPリクエスト送信                           │
│    GET /blog/post-1 HTTP/2                     │
│    Host: example.com                           │
│    Accept: text/html                           │
│    Accept-Encoding: gzip, br                   │
│    User-Agent: Mozilla/5.0...                  │
│    Cache-Control: max-age=0                    │
└─────────────────────────────────────────────────┘
    ↓ インターネット経由（〜50-200ms）
    ↓
┌─────────────────────────────────────────────────┐
│ 🌐 Vercel Edge Network（最寄りのPOP: 東京）     │
│                                                 │
│ 1️⃣ リクエスト受信                               │
│                                                 │
│ 2️⃣ キャッシュルックアップ                        │
│    Cache Key:                                   │
│    - URL: /blog/post-1                         │
│    - Host: example.com                         │
│    - Vary headers考慮                           │
│                                                 │
│ 3️⃣ キャッシュヒット！                            │
│    .next/server/app/blog/post-1.html           │
│    ├─ HTML: 既にレンダリング済み                │
│    ├─ 作成日時: 2024-01-01 (ビルド時)          │
│    ├─ ETag: "abc123def456"                     │
│    └─ サイズ: 15KB → gzip圧縮後 4KB            │
│                                                 │
│ 4️⃣ レスポンス生成                               │
│    HTTP/2 200 OK                               │
│    Content-Type: text/html; charset=utf-8      │
│    Content-Encoding: gzip                      │
│    Content-Length: 4096                        │
│    Cache-Control: public, max-age=31536000, immutable│
│    ETag: "abc123def456"                        │
│    X-Vercel-Cache: HIT                         │
│    Age: 86400  # キャッシュの経過時間（秒）      │
│                                                 │
│    <html>                                      │
│      <head>...</head>                          │
│      <body>完全にレンダリングされたHTML</body>   │
│    </html>                                     │
└─────────────────────────────────────────────────┘
    ↓ 〜10-50ms（CDNから）
    ↓
┌─────────────────────────────────────────────────┐
│ 👤 ブラウザ                                      │
│                                                 │
│ 1️⃣ HTMLパース開始                               │
│    - DOM構築開始（Parsing）                     │
│    - <link rel="stylesheet"> を発見             │
│    - <script> タグを発見                        │
│                                                 │
│ 2️⃣ サブリソースのリクエスト（並列）              │
│    GET /_next/static/css/app.css               │
│    GET /_next/static/chunks/main.js            │
│    → これらもCDNキャッシュからHIT               │
│                                                 │
│ 3️⃣ レンダリング（Rendering Pipeline）           │
│    ┌──────────────────────────────────┐        │
│    │ HTML Parser                      │        │
│    │ ↓                                │        │
│    │ DOM Tree 構築                    │        │
│    └──────────────────────────────────┘        │
│    ┌──────────────────────────────────┐        │
│    │ CSS Parser                       │        │
│    │ ↓                                │        │
│    │ CSSOM Tree 構築                  │        │
│    └──────────────────────────────────┘        │
│    ┌──────────────────────────────────┐        │
│    │ Render Tree 生成                 │        │
│    │ (DOM + CSSOM)                    │        │
│    └──────────────────────────────────┘        │
│    ┌──────────────────────────────────┐        │
│    │ Layout 計算                      │        │
│    │ (各要素の位置・サイズ)            │        │
│    └──────────────────────────────────┘        │
│    ┌──────────────────────────────────┐        │
│    │ Paint                            │        │
│    │ (ピクセルに描画)                  │        │
│    └──────────────────────────────────┘        │
│                                                 │
│ 4️⃣ First Contentful Paint (FCP)                │
│    所要時間: 〜200-500ms                        │
│                                                 │
│ 5️⃣ JavaScriptの実行                            │
│    - Reactバンドルのロード                      │
│    - Hydration（必要な場合）                    │
│                                                 │
│ 6️⃣ Time to Interactive (TTI)                   │
│    所要時間: 〜1-2s                             │
└─────────────────────────────────────────────────┘
```

### 2.3 HTTPヘッダーの詳細

```
SSGのレスポンスヘッダー:

HTTP/2 200 OK
date: Mon, 20 Nov 2024 10:00:00 GMT
content-type: text/html; charset=utf-8
content-length: 4096
content-encoding: gzip
cache-control: public, max-age=31536000, immutable
  ↑ public: CDNでキャッシュ可能
  ↑ max-age=31536000: 1年間キャッシュ有効
  ↑ immutable: 再検証不要（絶対に変わらない）

etag: "W/\"abc123def456\""
  ↑ エンティティタグ（ファイルの一意識別子）
  ↑ ビルドID + ファイルハッシュから生成

x-vercel-cache: HIT
  ↑ Vercel固有ヘッダー
  ↑ HIT: CDNキャッシュから配信
  ↑ MISS: オリジンから取得
  ↑ STALE: 古いキャッシュを返しつつ再検証中

age: 86400
  ↑ キャッシュされてからの経過時間（秒）
  ↑ 86400秒 = 24時間

x-nextjs-page: /blog/[slug]
  ↑ Next.jsのルートパターン

vary: Accept-Encoding
  ↑ この値が異なる場合、別のキャッシュエントリ
  ↑ gzip/brotliで別々にキャッシュ
```

---

## 3. SSR（Server-Side Rendering）の技術的詳細

### 3.1 SSRのリクエスト処理フロー

```
【ユーザーが /dashboard にアクセス（SSR）】

┌─────────────────────────────────────────────────┐
│ 👤 ブラウザ                                      │
│                                                 │
│ GET /dashboard HTTP/2                          │
│ Cookie: session=xyz123abc456                   │
└─────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────┐
│ 🌐 Vercel Edge Network（CDN）                  │
│                                                 │
│ 1️⃣ キャッシュルックアップ                        │
│    Cache-Control: no-store が設定されている     │
│    → キャッシュしない                           │
│                                                 │
│ 2️⃣ Serverless Functionへルーティング            │
│    リージョン: us-east-1へ転送                  │
└─────────────────────────────────────────────────┘
    ↓ 〜100-200ms（CDN → Serverless Function）
    ↓
┌─────────────────────────────────────────────────┐
│ ☁️  Vercel Serverless Function                 │
│ (AWS Lambda ベース)                             │
│                                                 │
│ 実行環境:                                        │
│ - Node.js 20.x                                 │
│ - メモリ: 1024MB                                │
│ - /tmp ストレージ: 512MB                        │
│                                                 │
│ 1️⃣ コールドスタート or ウォームスタート           │
│                                                 │
│    【コールドスタート】（初回 or アイドル後）      │
│    ┌──────────────────────────────┐            │
│    │ Lambda環境の初期化            │            │
│    │ - コンテナの起動              │            │
│    │ - Node.jsランタイムの起動      │            │
│    │ - Next.jsコードのロード       │            │
│    │ 所要時間: 500-1000ms          │            │
│    └──────────────────────────────┘            │
│                                                 │
│    【ウォームスタート】（既存コンテナ再利用）      │
│    ┌──────────────────────────────┐            │
│    │ 既存のLambdaインスタンス再利用 │            │
│    │ 所要時間: 10-50ms             │            │
│    └──────────────────────────────┘            │
│                                                 │
│ 2️⃣ Next.jsサーバーの実行                        │
│    ┌──────────────────────────────┐            │
│    │ Request Handler              │            │
│    │ ↓                            │            │
│    │ Routing (/dashboard)         │            │
│    │ ↓                            │            │
│    │ Middleware実行（もしあれば）   │            │
│    │ ↓                            │            │
│    │ Page Componentの実行          │            │
│    └──────────────────────────────┘            │
│                                                 │
│ 3️⃣ サーバーコンポーネントの実行                  │
│    ```typescript                                │
│    // app/dashboard/page.tsx                   │
│    export default async function Dashboard() { │
│      const session = await getSession()        │
│      const data = await fetch(API_URL, {       │
│        cache: 'no-store'                       │
│      })                                        │
│      return <div>{data}</div>                  │
│    }                                           │
│    ```                                         │
│                                                 │
│ 4️⃣ データフェッチング                            │
│    ┌──────────────────────────────┐            │
│    │ Cookieからセッション取得      │            │
│    │ ↓                            │            │
│    │ データベースクエリ            │            │
│    │ (PostgreSQL, etc.)          │            │
│    │ ↓                            │            │
│    │ 外部API呼び出し               │            │
│    │ (fetch)                     │            │
│    │                              │            │
│    │ 所要時間: 100-500ms          │            │
│    └──────────────────────────────┘            │
│                                                 │
│ 5️⃣ React Server Componentsでレンダリング        │
│    ┌──────────────────────────────┐            │
│    │ renderToHTML()               │            │
│    │                              │            │
│    │ - JSXをHTMLに変換             │            │
│    │ - データを埋め込み            │            │
│    │ - メタデータ生成              │            │
│    │                              │            │
│    │ 所要時間: 50-200ms           │            │
│    └──────────────────────────────┘            │
│                                                 │
│ 6️⃣ HTMLレスポンスの生成                         │
│    HTML文字列:                                  │
│    <!DOCTYPE html>                             │
│    <html>                                      │
│      <head>                                    │
│        <title>Dashboard</title>                │
│        <link rel="stylesheet" href="...">      │
│      </head>                                   │
│      <body>                                    │
│        <div id="__next">                       │
│          <!-- 完全にレンダリングされたHTML -->   │
│          <h1>Welcome, User123</h1>             │
│          <div>Balance: $1,234.56</div>         │
│        </div>                                  │
│        <script src="..."></script>             │
│      </body>                                   │
│    </html>                                     │
│                                                 │
│ 総実行時間: 200-800ms（コールドスタート時）       │
│            50-300ms（ウォームスタート時）        │
└─────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────┐
│ HTTPレスポンス                                   │
│                                                 │
│ HTTP/2 200 OK                                  │
│ content-type: text/html; charset=utf-8         │
│ cache-control: private, no-cache, no-store, must-revalidate│
│   ↑ private: CDNでキャッシュ不可                │
│   ↑ no-store: ブラウザもキャッシュ不可           │
│                                                 │
│ set-cookie: session=xyz123abc456; HttpOnly; Secure; SameSite=Strict│
│   ↑ HttpOnly: JavaScriptからアクセス不可        │
│   ↑ Secure: HTTPS必須                          │
│   ↑ SameSite: CSRF対策                         │
│                                                 │
│ x-vercel-cache: BYPASS                         │
│   ↑ キャッシュをバイパス                        │
│                                                 │
│ server-timing: edge;dur=5, origin;dur=250      │
│   ↑ パフォーマンス計測用                        │
│   ↑ edge: CDNでの処理時間 5ms                  │
│   ↑ origin: サーバーレス関数での処理時間 250ms  │
│                                                 │
│ <html>...</html>                               │
└─────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────┐
│ 👤 ブラウザ                                      │
│                                                 │
│ - HTMLを即座にパース・レンダリング                │
│ - First Contentful Paint: 〜300-600ms          │
│ - JavaScriptロード & Hydration                 │
│ - Time to Interactive: 〜1-2s                  │
└─────────────────────────────────────────────────┘
```

### 3.2 SSRのパフォーマンス特性

```
【レスポンス時間の内訳】

合計: 300-1200ms（通常）

1. ネットワーク遅延（ユーザー → CDN）
   - DNS: 10-50ms
   - TCP接続: 20-100ms（1 RTT）
   - TLS: 20-100ms（1 RTT）
   - HTTPリクエスト送信: 10-50ms

2. CDN処理
   - ルーティング判定: 1-5ms
   - Serverless Functionへの転送: 50-150ms

3. Serverless Function
   - コールドスタート: 0-1000ms（初回のみ）
   - データフェッチ: 50-500ms
   - レンダリング: 50-200ms
   - レスポンス生成: 10-50ms

4. レスポンス転送（CDN → ユーザー）
   - 10-100ms

最適化の余地:
✅ Edge Functionsを使う（Next.js Middleware）
   → CDNで実行、遅延を1/10に削減
✅ データベースを同リージョンに配置
✅ ウォームアップ（定期的なping）
✅ ストリーミングSSRを活用
```

---

## 4. ISR（Incremental Static Regeneration）の技術的詳細

### 4.1 ISRのキャッシュ戦略

```
【ISRの動作原理】

コード:
```typescript
export const revalidate = 60 // 60秒

export default async function Page() {
  const data = await fetch(API_URL, {
    next: { revalidate: 60 }
  })
  return <div>{data}</div>
}
```

ビルド時:
┌─────────────────────────────────────────────────┐
│ 1️⃣ 初回HTML生成                                 │
│    - SSGと同様にHTMLを生成                       │
│    - .next/server/app/page.html                │
│    - データも含めて完全にレンダリング            │
└─────────────────────────────────────────────────┘

実行時のキャッシュ管理:
┌─────────────────────────────────────────────────┐
│ Vercel Edge Network（CDN）                     │
│                                                 │
│ Cache Entry:                                    │
│ {                                               │
│   key: "/news/article-1",                      │
│   html: "<html>...</html>",                    │
│   createdAt: "2024-11-20T10:00:00Z",           │
│   expiresAt: "2024-11-20T10:01:00Z", // +60秒  │
│   stale: false                                 │
│ }                                               │
└─────────────────────────────────────────────────┘
```

### 4.2 ISRのリクエスト処理（詳細）

```
【シナリオ1: revalidate期間内（Fresh）】

時刻: 10:00:30（ビルドから30秒後）

👤 ユーザーA → GET /news/article-1
    ↓
🌐 CDN
    ├─ キャッシュチェック
    ├─ createdAt: 10:00:00
    ├─ expiresAt: 10:01:00
    ├─ 現在時刻: 10:00:30
    └─ ✅ Fresh!（まだ有効）
    ↓
HTTP/2 200 OK
Cache-Control: public, max-age=60, s-maxage=60
Age: 30  # キャッシュ経過時間
X-Vercel-Cache: HIT

<html>キャッシュされたHTML</html>

レイテンシ: 10-50ms（CDNから直接）


【シナリオ2: revalidate期間経過直後（Stale）】

時刻: 10:01:05（ビルドから65秒後）

👤 ユーザーB → GET /news/article-1
    ↓
🌐 CDN
    ├─ キャッシュチェック
    ├─ expiresAt: 10:01:00
    ├─ 現在時刻: 10:01:05
    └─ ⚠️  Stale!（期限切れ）
    ↓
    ┌─ 2つの処理を並列実行 ─┐
    │                        │
    │ A) 即座にレスポンス     │  B) バックグラウンドで再生成
    │                        │
    │ HTTP/2 200 OK          │  ☁️  Serverless Function起動
    │ X-Vercel-Cache: STALE  │      ↓
    │ Age: 65                │  新しいHTMLを生成
    │                        │      ↓
    │ <html>                 │  CDNキャッシュを更新
    │   古いHTML             │      ↓
    │ </html>                │  完了（ユーザーBには送らない）
    │                        │
    │ ↓                      │
    │ ユーザーBは古いHTMLを見る│
    └────────────────────────┘

レイテンシ:
- ユーザーB: 10-50ms（古いキャッシュ）
- 再生成: 200-800ms（バックグラウンド）


【シナリオ3: 再生成完了後】

時刻: 10:01:10（再生成完了）

👤 ユーザーC → GET /news/article-1
    ↓
🌐 CDN
    ├─ キャッシュチェック
    ├─ 新しいキャッシュが利用可能
    ├─ createdAt: 10:01:06（再生成時刻）
    ├─ expiresAt: 10:02:06（+60秒）
    └─ ✅ Fresh!
    ↓
HTTP/2 200 OK
X-Vercel-Cache: HIT
Age: 4

<html>新しいHTML</html>

レイテンシ: 10-50ms
```

### 4.3 ISRの内部実装

```
【Vercel CDN（Cloudflare Workers ベース）】

Edge Workerで実行されるロジック:

addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request))
})

async function handleRequest(request) {
  const cache = caches.default
  const cacheKey = new Request(request.url)

  // 1. キャッシュから取得
  let response = await cache.match(cacheKey)

  if (response) {
    const age = Date.now() - response.headers.get('X-Cache-Time')
    const maxAge = 60000 // 60秒（ミリ秒）

    if (age < maxAge) {
      // Fresh: そのまま返す
      return response
    } else {
      // Stale: 古いレスポンスを返しつつ再生成
      event.waitUntil(revalidate(request))
      return response
    }
  }

  // 2. キャッシュミス: オリジンから取得
  response = await fetch(request)
  event.waitUntil(cache.put(cacheKey, response.clone()))
  return response
}

async function revalidate(request) {
  // Serverless Functionを呼び出して新しいHTMLを生成
  const response = await fetch(request, {
    headers: { 'X-Revalidate': 'true' }
  })

  // 新しいレスポンスをキャッシュに保存
  await caches.default.put(
    new Request(request.url),
    response
  )
}
```

---

## 5. ブラウザキャッシュとの連携

### 5.1 HTTPキャッシュの階層

```
【キャッシュの階層構造】

👤 ユーザーがページにアクセス
    ↓
┌─────────────────────────────────────────────────┐
│ 1️⃣ ブラウザメモリキャッシュ（Memory Cache）      │
│                                                 │
│ 場所: RAMメモリ                                  │
│ 期間: タブを閉じるまで                           │
│ 対象: 同一ページ内のリソース                     │
│                                                 │
│ 200 OK (from memory cache)                     │
│ レイテンシ: 0-5ms                               │
└─────────────────────────────────────────────────┘
    ↓ キャッシュミス
┌─────────────────────────────────────────────────┐
│ 2️⃣ ブラウザディスクキャッシュ（Disk Cache）      │
│                                                 │
│ 場所: ディスク（SSD/HDD）                        │
│ 期間: Cache-Controlで指定された期間              │
│ 対象: すべてのリソース                           │
│                                                 │
│ キャッシュの検証:                                │
│ - Expirationモデル（有効期限）                   │
│   max-age=3600 → 1時間有効                     │
│                                                 │
│ - Validationモデル（条件付きリクエスト）         │
│   If-None-Match: "etag123"                     │
│   → 304 Not Modified                           │
│                                                 │
│ 200 OK (from disk cache)                       │
│ レイテンシ: 5-50ms                              │
└─────────────────────────────────────────────────┘
    ↓ キャッシュミス or 検証必要
┌─────────────────────────────────────────────────┐
│ 3️⃣ CDNキャッシュ（Vercel Edge Network）        │
│                                                 │
│ 場所: 世界中のエッジサーバー                     │
│ 期間: s-maxageまたはmax-age                     │
│                                                 │
│ SSG: max-age=31536000（1年）                   │
│ ISR: s-maxage=60（60秒）                       │
│ SSR: no-store（キャッシュしない）                │
│                                                 │
│ レイテンシ: 10-100ms                            │
└─────────────────────────────────────────────────┘
    ↓ キャッシュミス
┌─────────────────────────────────────────────────┐
│ 4️⃣ オリジンサーバー                             │
│    (Vercel Serverless Function)                │
│                                                 │
│ HTMLを生成してレスポンス                         │
│                                                 │
│ レイテンシ: 200-1000ms                          │
└─────────────────────────────────────────────────┘
```

### 5.2 条件付きリクエストの詳細

```
【ETagによる検証】

初回リクエスト:
→ GET /page.html
← 200 OK
   ETag: "abc123"
   Cache-Control: max-age=0, must-revalidate
   <html>コンテンツ</html>

2回目のリクエスト（キャッシュ期限切れ）:
→ GET /page.html
   If-None-Match: "abc123"

コンテンツ変更なしの場合:
← 304 Not Modified
   ETag: "abc123"
   （ボディなし、ヘッダーのみ）

   ブラウザは既存のキャッシュを使用
   データ転送量: 数百バイト（ヘッダーのみ）

コンテンツ変更ありの場合:
← 200 OK
   ETag: "def456"
   <html>新しいコンテンツ</html>

   ブラウザは新しいコンテンツで更新
```

---

## 6. ストリーミングSSRの技術的詳細

```
【従来のSSR vs ストリーミングSSR】

従来のSSR:
┌──────────────────────────────────────┐
│ サーバー                              │
│ ┌──────────────────────────────┐    │
│ │ 全コンポーネントのレンダリング  │    │
│ │ ↓                            │    │
│ │ すべてのデータ取得完了を待つ    │    │
│ │ ↓                            │    │
│ │ 完全なHTMLを生成              │    │
│ │ ↓                            │    │
│ │ 一度にすべて送信              │    │
│ └──────────────────────────────┘    │
└──────────────────────────────────────┘
    ↓ 5秒後（すべて完了してから）
┌──────────────────────────────────────┐
│ ブラウザ                              │
│ 完全なHTMLを一度に受信                 │
└──────────────────────────────────────┘


ストリーミングSSR (HTTP/2 + React Suspense):
┌──────────────────────────────────────┐
│ サーバー                              │
│ ┌──────────────────────────────┐    │
│ │ ヘッダー部分を即座に送信      │ →  │ 100ms
│ └──────────────────────────────┘    │
│ ┌──────────────────────────────┐    │
│ │ 高速なコンポーネント           │ →  │ 500ms
│ └──────────────────────────────┘    │
│ ┌──────────────────────────────┐    │
│ │ Suspenseフォールバック        │ →  │ 600ms
│ │ <Suspense fallback={...}>    │    │
│ └──────────────────────────────┘    │
│ ┌──────────────────────────────┐    │
│ │ データ取得完了後              │ →  │ 3000ms
│ │ 実際のコンテンツ              │    │
│ └──────────────────────────────┘    │
└──────────────────────────────────────┘
    ↓ 段階的に受信
┌──────────────────────────────────────┐
│ ブラウザ                              │
│                                       │
│ 100ms:  ヘッダー表示                  │
│ 500ms:  一部コンテンツ表示             │
│ 600ms:  ローディング表示               │
│ 3000ms: 完全なコンテンツ表示           │
│                                       │
│ First Contentful Paint: 500ms        │
│ （従来: 5000ms）                      │
└──────────────────────────────────────┘
```

### HTTP/2の技術的特性

```
HTTP/2によるストリーミング:

従来のHTTP/1.1:
- テキストプロトコル
- 順序制御なし
- チャンクエンコーディングで分割送信可能
  Transfer-Encoding: chunked

HTTP/2:
- バイナリプロトコル
- フレームベース
- ストリームの多重化

データフレームの構造:
┌─────────────────────────────────────┐
│ Frame Header (9 bytes)              │
├─────────────────────────────────────┤
│ Length: 24 bits  (フレームサイズ)    │
│ Type: 8 bits     (0x0 = DATA)      │
│ Flags: 8 bits    (END_STREAM等)    │
│ Stream ID: 31 bits                  │
├─────────────────────────────────────┤
│ Frame Payload                       │
│ (実際のHTMLデータ)                   │
└─────────────────────────────────────┘

送信例:
Frame 1: <html><head>...
Frame 2: <body><header>...
Frame 3: <main><div>...
Frame 4: <Suspense boundary>...
Frame 5: (データ取得中...)
Frame 6: 実際のコンテンツ...
Frame 7: </body></html>
```

---

## 7. まとめ：技術スタック全体像

```
【Next.jsアプリケーションの技術スタック】

アプリケーション層:
┌─────────────────────────────────────────┐
│ Next.js 15 (React Server Components)   │
│ - SSG / SSR / ISR / クライアント         │
└─────────────────────────────────────────┘

ランタイム層:
┌─────────────────────────────────────────┐
│ Node.js 20.x (V8 JavaScript Engine)    │
│ - イベントループ                         │
│ - 非同期I/O                             │
└─────────────────────────────────────────┘

サーバーレス実行環境:
┌─────────────────────────────────────────┐
│ Vercel Serverless Functions             │
│ (AWS Lambda互換)                         │
│ - コンテナベース                         │
│ - オートスケーリング                     │
└─────────────────────────────────────────┘

CDN / エッジネットワーク:
┌─────────────────────────────────────────┐
│ Vercel Edge Network                     │
│ (Cloudflare Workers ベース)             │
│ - 100+ POPs worldwide                   │
│ - スマートキャッシング                   │
└─────────────────────────────────────────┘

ネットワーク層:
┌─────────────────────────────────────────┐
│ HTTP/2, TLS 1.3, TCP/IP                │
│ - 多重化                                │
│ - 暗号化                                │
│ - 高速ハンドシェイク                     │
└─────────────────────────────────────────┘

ブラウザ:
┌─────────────────────────────────────────┐
│ Chrome / Firefox / Safari               │
│ - V8 / SpiderMonkey / JavaScriptCore   │
│ - Blink / Gecko / WebKit                │
│ - HTTP Cache API                        │
└─────────────────────────────────────────┘
```

この技術的詳細により、Next.jsのレンダリング戦略がインフラレベルでどのように機能しているかが理解できるはずです！
