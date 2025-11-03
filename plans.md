# 0. 準備（10〜20分）

- [ ] **GitHub**：空のプライベートリポを作成（例 `learn-spark`）。
- [ ] **Codespaces**：そのリポで「Create codespace on main」。
- [ ] **Vercel**：アカウント作成 → GitHub連携だけ済ませる。
- [ ] **Supabase**：新規プロジェクト作成（リージョンは東京近接を推奨）。
- [ ] **Stripe**：アカウント作成（テストモードON）。

---

# 1. リポ初期化（Codespaces 内で実行）

```bash
# Next.js + TS + ESLint + App Router
npx create-next-app@latest app --ts --eslint --use-npm
cd app

# PWA（最低限のワークボックス）
npm i next-pwa@^5 zod @vercel/analytics

# UI (shadcn)
npm i -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
npm i class-variance-authority clsx tailwind-merge lucide-react
# shadcn CLI
npx shadcn@latest init

# Supabase クライアント
npm i @supabase/supabase-js

# テスト
npm i -D vitest @vitest/ui @testing-library/react @testing-library/jest-dom playwright

# Sentry/Plausibleは後で（任意）
```

- [ ] `tailwind.config.js` の `content` を `./app/**/*.{ts,tsx}` などへ設定。
- [ ] `app/layout.tsx` に Tailwind を読み込み、ベースの `<main className="min-h-dvh ...">` を用意。

---

# 2. Supabase セットアップ（DB/認証/RLS）

- [ ] Supabase の **Project settings → API** から `NEXT_PUBLIC_SUPABASE_URL` と `NEXT_PUBLIC_SUPABASE_ANON_KEY` を控える（Vercel に入れる）。
- [ ] **SQL エディタ**で以下を実行（RLS 含む基本スキーマ）。

```sql
-- profiles
create table if not exists profiles (
  user_id uuid primary key references auth.users(id) on delete cascade,
  plan text not null default 'free',
  created_at timestamptz default now()
);
alter table profiles enable row level security;
create policy "profiles owner" on profiles
for all using (auth.uid() = user_id) with check (auth.uid() = user_id);

-- notes
create table if not exists notes (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references profiles(user_id) on delete cascade,
  source_type text not null,
  source_url text,
  raw_text text,
  lang text default 'ja',
  summary_short text,
  summary_long text,
  next_actions text[],
  keywords text[],
  public boolean default false,
  public_slug text unique,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
alter table notes enable row level security;
create policy "read own or public" on notes
for select using (auth.uid() = user_id or public = true);
create policy "modify own" on notes
for all using (auth.uid() = user_id) with check (auth.uid() = user_id);

-- tags
create table if not exists tags (
  id serial primary key,
  user_id uuid not null references profiles(user_id) on delete cascade,
  name text not null,
  unique(user_id, name)
);
alter table tags enable row level security;
create policy "tags owner" on tags
for all using (auth.uid() = user_id) with check (auth.uid() = user_id);

-- note_tags
create table if not exists note_tags (
  note_id uuid references notes(id) on delete cascade,
  tag_id int references tags(id) on delete cascade,
  primary key(note_id, tag_id)
);
alter table note_tags enable row level security;
create policy "note_tags owner" on note_tags
for all using (
  auth.uid() = (select user_id from notes where id = note_id)
) with check (
  auth.uid() = (select user_id from notes where id = note_id)
);

-- reviews
create table if not exists reviews (
  id uuid primary key default gen_random_uuid(),
  note_id uuid not null references notes(id) on delete cascade,
  user_id uuid not null references profiles(user_id) on delete cascade,
  due_date date not null,
  status text default 'pending'
);
alter table reviews enable row level security;
create policy "reviews owner" on reviews
for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

- [ ] **Auth > Policies** でメールログインを有効化（Magic Link 推奨）。
- [ ] **Edge Functions** は Stripe Webhook で利用予定。

---

# 3. 環境変数（ローカル / Vercel）

- [ ] `app/.env.local` を作成し、以下を設定。

```
NEXT_PUBLIC_SUPABASE_URL=xxxx
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxxx
# 後で設定
STRIPE_PRICE_PRO_MONTHLY=
STRIPE_WEBHOOK_SECRET=
APP_BASE_URL=http://localhost:3000
```

- [ ] Vercel の **Project → Settings → Environment Variables** に同名で追加。

---

# 4. 認証＆初回プロフィール作成（コード）

- [ ] `lib/supabase.ts` を作成してクライアントを初期化。

```ts
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
  { auth: { persistSession: true, autoRefreshToken: true } }
)
```

- [ ] `app/(marketing)/page.tsx` と `app/(app)/dashboard/page.tsx` にサインイン UI を実装。
- [ ] サインイン成功時に `profiles` へ `upsert` する Server Action を用意。

---

# 5. PWA 有効化（最低限）

- [ ] `next.config.mjs` に `next-pwa` を設定。

```js
import withPWA from 'next-pwa'

const isProd = process.env.NODE_ENV === 'production'

export default withPWA({
  dest: 'public',
  disable: !isProd,
})({
  experimental: { serverActions: { allowedOrigins: ['*'] } },
})
```

- [ ] `public/manifest.json` と `public/icons/*` を配置。
- [ ] `app/layout.tsx` に `<link rel="manifest" href="/manifest.json" />` を追加。

---

# 6. 取り込み API と サマリ生成（ひな形）

- [ ] `app/api/ingest/route.ts`：URL or テキスト受け取り → 本文抽出 → 生成ジョブ発火。
- [ ] `app/api/summarize/route.ts`：LLM 呼び出し（出力は Zod で検証）。
- [ ] LLM プロンプト（JSON 厳格）を準備。

```
あなたは学習要約アシスタント。入力テキストから
1) 要点3行, 2) 詳細要約(400-600字), 3) 次アクション3件, 4) 関連キーワード(<=8)
を日本語JSONで出力。フィールド名は summary_short / summary_long / next_actions / keywords。
```

- [ ] モデル接続はモックで開始し、後で本番 API に差し替え。

---

# 7. UI（MVP 到達まで）

- [ ] `/app/(app)/dashboard/page.tsx`：入力フォーム、要約ボタン、進捗スケルトン、一覧（検索/タグ/無限スクロール）。
- [ ] `/app/(app)/note/[id]/page.tsx`：要点・詳細・次アクション表示、タグ編集、公開切替。
- [ ] `/app/p/[slug]/page.tsx`：公開ページと OGP 自動生成（Image Response）。
- [ ] `/app/(app)/reviews/page.tsx`：今日 due のノート処理と次回日付自動設定（+1,+3,+7,+30）。

---

# 8. Stripe（価格と Webhook）

- [ ] Stripe で Product（例：Pro Monthly）を作成し、価格 ID を `STRIPE_PRICE_PRO_MONTHLY` に設定。
- [ ] `/app/api/stripe/checkout/route.ts` を実装し Checkout セッションを作成。
- [ ] Billing Portal を有効化（顧客自身で解約/更新可能）。
- [ ] `/app/api/stripe/webhook/route.ts` を実装し、`checkout.session.completed` / `customer.subscription.updated` で `profiles.plan` を更新。
- [ ] Stripe の Webhook 設定でデプロイ URL を登録し `STRIPE_WEBHOOK_SECRET` を反映。

---

# 9. デプロイ（本番プレビューまで）

- [ ] GitHub に push。
- [ ] Vercel でプロジェクトを追加し、環境変数を投入してデプロイ。
- [ ] Supabase の `NEXT_PUBLIC_SUPABASE_URL/KEY` を確認。
- [ ] 無料プランで動作確認し、Stripe は後から有効化。

---

# 10. 最低限の QA（今日〜明日）

- [ ] サインアップ→プロフィール作成→ダッシュボード表示
- [ ] URL/テキスト取り込み→一覧反映→詳細で編集
- [ ] 公開 ON → `/p/[slug]` 表示 OK（匿名で閲覧可能）
- [ ] 復習：今日分生成→done で次回日付へ
- [ ] モバイル：PWA インストール→オフラインで直近ノート閲覧
- [ ] Lighthouse 90+（Performance/Best Practices）
- [ ] E2E（Playwright）：取り込み→表示→公開 の一連を 1 本

---

# 11. トラッキング & エラー監視（明日）

- [ ] **Plausible**：`<Script defer data-domain="..." src="...">` を `layout.tsx` に追加。
- [ ] **Sentry**：DSN 設定と `instrumentation.ts` での初期化。

---

# 12. 料金・制限ロジック（明日）

- [ ] `profiles.plan` を参照し、Free（月 30 件）/Pro（上限なし）の制限を実装。
- [ ] 当月の `notes` 件数で Free の上限判定。
- [ ] ユーザー/日単位の 429 レート制御を導入。

---

# 13. ローンチ準備（明後日）

- [ ] `/pricing` を含む LP に価値訴求（「3分要約」「次アクション」「公開で学びが残る」）。
- [ ] 利用規約 / プライバシーポリシーを整備（テンプレ流用を製品名に合わせて調整）。
- [ ] β 招待（友人 5–10 名）とフィードバックフォーム（例：Tally）を用意。

---

# 14. Definition of Done（MVP）

- [ ] サインアップ〜要約〜公開〜復習の主要導線が 1 分以内で完走。
- [ ] PWA インストール可能で直近 20 件をキャッシュ閲覧可能。
- [ ] Stripe 購読変更で Free/Pro の制限が正しく反映。
- [ ] OGP が正しく表示（X/はてブで展開テスト）。

---

# 15. もし詰まったら（即時回避策）

- **LLM 接続で詰まる**：まずはモック応答で UI 完成 → 後で実 API に切替。
- **Stripe Webhook 403**：エンドポイント URL/Signing secret を再発行し再デプロイ。
- **RLS で読めない**：`select` ポリシー確認（`auth.uid()` が null の匿名アクセスと混同注意）。
- **PWA キャッシュ反映されない**：ビルド番号付き `cacheId`、`next-pwa` の `disable` 条件確認。

---

# 今日（11/03, JST）の “やること”（スマホで OK）

- [ ] GitHub リポ作成 → Codespaces 起動
- [ ] 手順 #1〜#3 を完了（Next.js 初期化、環境変数準備）
- [ ] Supabase で SQL を適用（#2）
- [ ] サインイン→プロフィール upsert の最小導線を作る（#4）
- [ ] ダッシュボードに「URL/テキスト要約ボタン＆リスト」を配置（#7 の一部）
- [ ] Vercel へ初回デプロイ（#9）
