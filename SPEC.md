# レシート仕訳 — SaaS MVP 仕様書

> このファイルは仕様受け取り中です。4回に分けて追記されます。

## スタック

| レイヤー | 技術 |
|---|---|
| フロントエンド | Next.js 15 (App Router / TypeScript) |
| スタイル | Tailwind CSS |
| 認証・DB・ストレージ | Supabase |
| 決済 | Stripe |
| AI | Anthropic API (Claude) |
| デプロイ | Vercel |
| PWA | Web App Manifest + Service Worker |

---

<!-- 仕様 Part 1 -->

## プロダクト

日本のフリーランス・個人事業主向け。  
レシート撮影 → AI が日付 / 取引先 / 金額 / 勘定科目 / 摘要を自動抽出 → freee / MF 互換 CSV で出力。

---

## 料金

| プラン | 内容 |
|---|---|
| 無料 | 月 5 枚まで |
| 有料 | 月額 ¥1,480（税抜）、無制限 |

- Stripe サブスクリプション管理

---

## デザイン

- メインカラー: 紺 `#1E3A8A` ＋ アクセント: オレンジ `#F97316`
- フォント: Noto Sans JP
- モバイルファースト、1画面完結
- 全 UI 日本語

---

## DB（Supabase）

### `receipts`

| カラム | 型 | 備考 |
|---|---|---|
| `id` | uuid | PK |
| `user_id` | uuid | `auth.users` 参照 |
| `date` | date | レシート日付 |
| `vendor` | text | 取引先 |
| `amount` | int | 金額（税込、円） |
| `category` | text | 勘定科目 |
| `description` | text | 摘要 |
| `image_path` | text | Supabase Storage パス |
| `created_at` | timestamptz | デフォルト `now()` |

### `subscriptions`

| カラム | 型 | 備考 |
|---|---|---|
| `user_id` | uuid | PK、`auth.users` 参照 |
| `stripe_customer_id` | text | |
| `stripe_subscription_id` | text | |
| `status` | text | `active` / `canceled` / `trialing` 等 |
| `current_period_end` | timestamptz | |
| `updated_at` | timestamptz | |

### RLS

- 両テーブルとも **自分の行のみ読み書き可**（`user_id = auth.uid()` ポリシー）

---

<!-- 仕様 Part 2 -->

<!-- 仕様 Part 3 -->

<!-- 仕様 Part 4 -->
