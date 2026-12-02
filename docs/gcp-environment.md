# GCP 環境構成

## プロジェクト情報

| 項目 | 値 |
|------|-----|
| プロジェクトID | `argon-depth-446413-t0` |
| アカウント | `sharebook.amazon@gmail.com` |
| リージョン | `asia-northeast1` (東京) |

> **gcloud の構成 (configurations) に頼らない。** 以前は構成名 `jlpt` をこのプロジェクト用としていたが、
> 2026-12-02 時点で `jlpt` という構成は別のアカウント・別のプロジェクトを指している。
> 構成を切り替えるとデプロイ先を取り違えるので、`--project` と `--account` を各コマンドに明示する
> （各 `deploy.sh` は `JLPT_GCLOUD_ACCOUNT` を必須とし、構成は切り替えない）。

## インフラ構成

```
[Cloudflare]  DNS/CDN
     │
     └── jlpt.howlrs.net ──→ [Cloud Run] frontend
                              Next.js 16 (App Router)
                              asia-northeast1
                                    │
                                    │ Next.js rewrites (/api/* → backend)
                                    ▼
                              [Cloud Run] backend
                              Rust Axum API
                              asia-northeast1
                                    │
                                    └──→ [Firestore] (default)
                                          FIRESTORE_NATIVE / asia-northeast1

[Cloud Scheduler] monitor-quality-weekly (毎週月曜 3:00)
     └──→ backend /api/admin/monitor-quality?execute=true
```

**API通信方式:** フロントエンドのNext.js rewritesにより `/api/*` リクエストをバックエンドにプロキシ。ブラウザから見ると全て `jlpt.howlrs.net` への同一オリジンリクエストとなり、Cookieがファーストパーティとして正常に動作する。

## サービス詳細

### Cloud Run - backend

| 項目 | 値 |
|------|-----|
| サービス名 | `backend` |
| リージョン | `asia-northeast1` |
| URL | `https://backend-652691189545.asia-northeast1.run.app` |
| CPU | 1000m (1 vCPU) |
| メモリ | 256Mi |
| 同時実行数 (concurrency) | 1 |
| 最大インスタンス | 2 |
| タイムアウト | 60秒 |
| スタートアップCPUブースト | 有効 |
| イメージ | `asia-northeast1-docker.pkg.dev/argon-depth-446413-t0/cloud-run-source-deploy/backend` |

**環境変数:**

| 変数 | 値 |
|------|-----|
| `FRONTEND_URL` | `https://jlpt.howlrs.net` |
| `RUST_LOG` | `error` |
| `PROJECT_ID` | `argon-depth-446413-t0` |
| `QUESTION_DATASET` | `new_level_20260529_balanced10x`（設定は残っているが、backend はもう参照しない。下記 2026-12-02 の節） |
| `JWT_SECRET` | (設定済み、Secret Manager `backend-jwt-secret`) |
| `SCHEDULER_SECRET` | (設定済み、Secret Manager `backend-scheduler-secret`) |
| `DISCORD_WEBHOOK_URL` | (設定済み、Secret Manager `backend-discord-webhook-url`) |
| `ADMIN_EMAILS` | (設定済み) |
| `STRIPE_API_KEY` | 未設定（広告非表示の購入用。Secret Manager に置く。下記「広告と広告非表示」） |
| `STRIPE_WEBHOOK_SECRET` | 未設定（同上） |
| `STRIPE_PRICE_ID` | 未設定（同上） |

### Cloud Run - frontend

| 項目 | 値 |
|------|-----|
| サービス名 | `frontend` |
| リージョン | `asia-northeast1` |
| 内容 | Next.js 16 (App Router) |
| メモリ | 512Mi |
| 同時実行数 (concurrency) | 80 |
| 最大インスタンス | 20 |
| ドメイン | `jlpt.howlrs.net` |
| API プロキシ | Next.js rewrites で `/api/*` → backend URL |

**環境変数:**

| 変数 | 値 |
|------|-----|
| `NEXT_PUBLIC_API_URL` | `https://backend-652691189545.asia-northeast1.run.app` |

### Firestore

| 項目 | 値 |
|------|-----|
| データベース | `(default)` |
| タイプ | FIRESTORE_NATIVE |
| ロケーション | `asia-northeast1` |

**コレクション:**
- `questions` - JLPT問題データ
  - ドキュメントID: UUID v4
  - フィールド: id, level_id, level_name, category_id, category_name, sentence, prerequisites, sub_questions[], generated_by
  - 複合インデックス: `level_id` (ASC) + `category_id` (ASC)
- `levels` - レベルマスタ（N1〜N5の5件）
  - ドキュメントID: level_id (1-5)
  - フィールド: id, name
- `categories` - カテゴリマスタ（reten=子問題数付き）
  - ドキュメントID: UUID
  - フィールド: level_id, id, name, reten
- `users` - ユーザーデータ
  - ドキュメントID: email
  - フィールド: id, user_id, email, password(hashed), ip, language, country, created_at
- `user_answers` - 不正解回答履歴
  - ドキュメントID: `{user_id}_{question_id}_{sub_question_id}`（決定的ID、重複防止）
  - フィールド: id, user_id, question_id, sub_question_id, level_id, category_name, selected_answer, correct_answer, is_correct, answered_at
  - 複合インデックス: `user_id` (ASC) + `answered_at` (DESC)
- `user_stats` - ユーザー別統計（レベル・カテゴリ別正答率）
  - ドキュメントID: user_id
- `votes` - 問題評価データ
  - フィールド: id, vote, where_to, parent_id, child_id, created_at
- `entitlements` - 購入した権利（広告非表示の買い切り）
  - ドキュメントID: user_id
  - フィールド: user_id, ad_free, source, checkout_session_id, payment_intent_id, amount_total, currency, granted_at
  - 返金などで取り消すときは `ad_free` を false にする

### Cloud Scheduler

| ジョブ | スケジュール | 呼び出し先 |
|-------|-------------|-----------|
| `monitor-quality-weekly` | 毎週月曜 3:00 (`0 3 * * 1`) | backend `/api/admin/monitor-quality?execute=true` |

### Artifact Registry

| リポジトリ | 形式 | サイズ | 削除ルール |
|-----------|------|-------|-----------|
| `cloud-run-source-deploy` | Docker | 約15GB (2026-12-02) | **なし**（デプロイのたびにイメージが残り続ける） |

## セキュリティ構成

### 認証・認可

| 項目 | 内容 |
|------|------|
| 認証方式 | httpOnly Cookie (JWT) |
| Cookie属性 | `HttpOnly; Secure; SameSite=Lax; Path=/api; Max-Age=86400` |
| JWT有効期限 | 24時間 |
| パスワードハッシュ | Argon2id |
| 管理者判定 | `ADMIN_EMAILS` 環境変数（カンマ区切り） |

**認証エンドポイント:**
- `POST /api/signin` — ログイン + Cookie設定
- `GET /api/auth/me` — 認証状態確認
- `POST /api/auth/logout` — Cookie クリア

**認証フロー:**
1. ブラウザ → `jlpt.howlrs.net/api/signin` (同一オリジン)
2. Next.js rewrites → backend (Set-Cookie レスポンス)
3. ブラウザがCookieを `jlpt.howlrs.net` ドメインに保存（ファーストパーティ）
4. 以降のAPIリクエストで自動送信

### セキュリティ対策

| 対策 | 内容 |
|------|------|
| レート制限 | tower_governor + SmartIpKeyExtractor（signin/signup: 5バースト, evaluate: 10バースト） |
| セキュリティヘッダー | X-Frame-Options: DENY, X-Content-Type-Options: nosniff, HSTS |
| 入力バリデーション | メール形式、パスワード8〜128文字、vote enum型安全化 |
| ユーザー列挙防止 | 統一エラーメッセージ + ダミーArgon2比較によるタイミング均一化 |
| CORS | 単一オリジン + allow_credentials(true) |
| monitor.rs | JWT_SECRET を claim.rs の定数から参照（空シークレット脆弱性修正済み） |

## パフォーマンス

> 下の表は 2026-03 時点の計測。その後 `/api/meta` は起動のたびに `questions` 全件を読むようになり、
> 2026-12-02 の変更前の計測では読み取りが1日あたり約87万回、応答の p95 が8秒台だった。
> 同日の変更（下記 2026-12-02 の節）以降、問題取得系はデータベースを読まない。

| エンドポイント | 応答時間 | 備考 |
|---------------|---------|------|
| `/api/public/health` | ~0.31s | ネットワーク往復のみ |
| `/api/meta` | ~0.44s | Firestore 2コレクション読み取り |
| `/api/level/*/categories/*/questions` | ~0.45-0.60s | Firestore複合インデックス使用 |
| 管理API群 | ~0.30s | ネットワーク往復のみ |

問題取得は複合インデックス（`level_id` + `category_id`）を活用し、レベル全問題取得からカテゴリ直接フィルタに最適化済み。

## 有効化済みAPI

| API | 用途 |
|-----|------|
| `run.googleapis.com` | Cloud Run |
| `firestore.googleapis.com` | Firestore |
| `storage.googleapis.com` | Cloud Storage |
| `cloudbuild.googleapis.com` | Cloud Build (Cloud Runデプロイ時) |
| `artifactregistry.googleapis.com` | Artifact Registry (Dockerイメージ) |

## デプロイ手順

各 `deploy.sh` にはプリデプロイチェック（ビルド検証・疎通確認）とポストデプロイヘルスチェックが組み込まれている。

### バックエンド (Cloud Run)

```bash
cd jlpt-app-backend
JLPT_GCLOUD_ACCOUNT=<アカウント> ./deploy.sh  # デプロイ先確認 → cargo test → デプロイ → /api/meta の問題数確認
```

### フロントエンド (Cloud Run)

```bash
cd jlpt-app-frontend
JLPT_GCLOUD_ACCOUNT=<アカウント> ./deploy.sh  # デプロイ先確認 → .env.local確認 → npm run build → バックエンド疎通 → デプロイ → ヘルスチェック
```

出題内容を変えるときは、先に `jlpt-app-scripts/tools/publish_snapshot.sh` で
`jlpt-app-backend/data/questions.json.gz` を更新してから backend をデプロイする。

frontend は `./deploy.sh --preview` で、本番の配信先を変えずに preview タグの URL
（`https://preview---<frontend のホスト名>`）にだけ出せる。本番へ切り替えるのは
`gcloud run services update-traffic frontend --region=asia-northeast1 --project=<プロジェクトID> --to-latest`。

## 2026-04-19: 既存データ重複対策

本番 Firestore `questions` コレクションの重複を以下の手順で掃除:

1. **バックアップ** — `gs://argon-depth-446413-t0-firestore-backup/backup-20260419-043000` (questions + votes + user_answers、14,905 docs)
2. **level_name 大文字統一** (`99_normalize_levels`) — 4,992件 ("n1"〜"n5" → "N1"〜"N5")
3. **dedup レポート生成** (`99_report_duplicates`) — 選択肢セット+正解値+level_id キーで 237 重複グループ・342 sub_questions を削除候補として特定
4. **dedup 適用** (`99_apply_dedup --execute`) — 162 parents update + 163 parents delete、342 sub_questions 削除。errors=0
5. **パイプライン再発防止** — `bin/2_duplicate.rs` の dedup_key を選択肢セット込みに改修、`bin/dedup_common.rs` を共通ヘルパーとして抽出

**最終状態**: total_parents 14,857 → 14,694 (-163)、total_sub_questions 21,809 → 21,467 (-342)、removable 0

詳細:
- 設計: `docs/superpowers/specs/2026-04-19-duplicate-cleanup-design.md`
- 実装計画: `docs/superpowers/plans/2026-04-19-duplicate-cleanup.md`
- ブランチ: `feature/dedup-cleanup` (jlpt-app-scripts)

### 残課題 (別Issue化推奨)

推奨優先順位:
1. **N5 生成プロンプト改善** — 削除候補の46%が N5 (ROI最大)
2. **category=9 並び替え問題の key==value バグ調査** — 21件
3. **category=7 に紛れた不正フォーマット** — qid=b1f3dcbe の5件
4. **管理画面UI (重複監視)** — 継続監視用

> **注意:** フロントエンドは `.env.local` に `NEXT_PUBLIC_API_URL` が必要。未設定の場合 `deploy.sh` がエラーで停止する。

## 2026-12-02: 出題のスナップショット化と問題の絞り込み

> **状態: 2026-12-02 に本番へ反映済み。** backend は `backend-00068-x6n`、frontend は `frontend-00049-zuz`
> （画面デザインの刷新を含む。preview タグの URL で確認してから本番に切り替えた）。
> 切り戻し先: 刷新前の画面は `frontend-00048-d4v`、一連の変更の前は `backend-00067-5wh` と `frontend-00047-77r`。

### 背景

- 読み取り: 直近14日で約1,220万回（1日あたり約87万回）。backend へのリクエストは同期間に約4,400件。
  原因は `/api/meta` がインスタンス起動のたびに `questions` 全件（旧データ含め約2.3万件）を読むことと、
  問題取得がリクエストのたびに該当レベル・カテゴリの全件を読むこと。
- 出題データ: 配信中の8,600問のうち、後から追加した7,740問（`gemini-2.5-flash-lite` 生成）に
  形式の崩れ・重複・誤答が集中していた。詳細は `jlpt-app-scripts/docs/quality-contracts.md` の
  "2026-12-02 Review"。
- カテゴリ一覧の重複: backend のテスト `test_renew_categories` が、実行のたびに本番の `categories`
  コレクションへ全カテゴリを追記していた（`cargo test` を回した回数だけ行が増えた）。このテストは削除した。

### 変更

- **backend**: 配信する問題を `data/questions.json.gz` としてバイナリに組み込み、メモリから返す。
  `/api/meta` のカテゴリ一覧と問題数もそこから組み立てる。`levels` / `categories` コレクションと
  環境変数 `QUESTION_DATASET` は参照しなくなる。Firestore を読むのは、ユーザー・解答履歴・評価・報告と、
  スナップショットにない問題IDを個別に引く場合（解答履歴からの再表示）だけ。
- **出題データ**: スナップショットは2,472問（2,499設問）。内訳は、信頼できる生成元（`gemini-3.5-flash`）の
  860問を全問レビューして30問を修正・38問を除外した822問、追加分（7,740問）のうち2つの採点モデルが
  どちらも合格とした857問、新しく作成して同じ二重採点を通した793問。レベル別は N1 579／N2 605／
  N3 442／N4 375／N5 471。選択肢の並びは配信データ作成時に入れ替え、正解の位置の偏りをなくした。
- **backend（出題の選び方）**: レベル横断クイズは、カテゴリをランダムな順に1問ずつ巡回して選ぶ
  （問題数の多いカテゴリに偏らない）。
- **frontend**: 未ログイン時は解答履歴を送らない（`/api/answers` の401が続いていた）。問題数の表記を
  API から取得。問題文の改行と下線を表示。メタ情報の再取得間隔を60秒から1時間に。
- **frontend（画面デザイン）**: 「勉強に見えない、ポップで軽い」方向に刷新。トップから1タップで10問、
  カテゴリは試験の区分ごとのチップ、クイズは進み具合の表示・その場の正誤表示・画面下固定の「つぎへ」。
  配色と部品は `src/app/globals.css` のトークンに集約。英数字だけ自前配信のフォント（約30KB）を使う。
- **デプロイスクリプト**: プロジェクトとアカウントを明示し、gcloud の構成を切り替えない。

### 切り戻し

Cloud Run のリビジョンを前のものに戻す（backend は `backend-00067-5wh`、frontend は `frontend-00047-77r`。
画面デザインだけ戻すなら frontend を `frontend-00048-d4v` に）。
Firestore のデータはこの変更で書き換えていないので、前のリビジョンは以前と同じ8,600問を配信する。

### 残っていること

- Firestore の `categories` コレクションに重複行が残っている（新しい backend は読まない）。
- 追加分の行に `quality_status = quarantine` を付けるなら `apply_new_level_curation`（dry-run 既定）。
  付けない場合、管理画面の統計と週次の monitor-quality は従来どおり全行を対象にする。
- Artifact Registry の削除ルール、backend の同時実行数 1 は未変更。
- 追加で作成した行（`gemini-4-neon` 生成の807行）は手元の `output/new_level/questions`（git 管理外）と
  スナップショットにしかない。Firestore には未投入で、管理画面の統計には出ない。
- 採点待ちの行・未作成のカテゴリは `jlpt-app-scripts/docs/quality-contracts.md` の "2026-12-02 Review"。
- 週次の `monitor-quality-weekly` は `execute=true` で動いており、Firestore の `questions` から
  重複・形式不正と判定した行を**削除**する。スナップショット配信の版では配信内容に影響しないが、
  Firestore 上の行は今後も毎週減りうる。止めるか dry-run にするかは未決。

## 広告と広告非表示（買い切り）

> **状態: 実装済み・未デプロイ**（backend `feat/ad-free-purchase`、frontend `feat/ads-and-ad-free`）。
> 環境変数がそろうまで何も表示されない（広告・`/ads.txt`・特商法ページ・購入ボタンなし、購入APIは受付停止）ので、
> 設定より先にデプロイしても利用者から見える変化はない。
> 特定商取引法に基づく表記・有料サービス利用規約は、全サービス共通のものをポートフォリオに置いてリンクする
> （`https://product.howlrs.net/tokushoho`、`/terms`、`/policy`。howlrs/portal で管理）。

### 仕組み

- 広告: Google AdSense のレスポンシブ広告1種類。トップ・レベルページ・クイズの結果画面の、内容の下だけ。回答中の画面には出さない。
- 購入: ログインした利用者が `/ad-free` から Stripe Checkout（買い切り）で購入 → Webhook と購入直後の確認 API が
  `entitlements/{user_id}` に記録 → JWT の `ad_free` が true になり広告が消える。購入はアカウントにひもづくので、
  同じアカウントでログインすれば別の端末でも消える。端末側にも記録し、24時間のログインが切れても広告は戻らない。
- 詳細: backend `docs/api-spec.md`（購入API）、frontend `docs/README.md`（広告と広告非表示）。

### 公開までの手順

1. **AdSense**（2026-12-03 開設。howlrs.net の Google Workspace アカウント、サイト運営者ID `pub-6264621065760278`）:
   サイトは `howlrs.net` で登録済み（審査待ち）。AdSense はサブドメインを別サイトとして扱わないので、承認されれば
   `jlpt.howlrs.net` にも広告が出る。
   - `ads.txt` は親ドメインで読まれる。`howlrs.net/ads.txt` は `product.howlrs.net/ads.txt` に転送されるので、
     portal がそこで `google.com, pub-6264621065760278, DIRECT, f08c47fec0942fa0` を返す。JLPT 側の `/ads.txt` は不要
     （同じサイト運営者IDなら、親ドメインの ads.txt でサブドメインも対象になる）。
   - 審査用の `google-adsense-account` メタタグも portal（審査対象のサイト）に入れる。
   - AdSense の画面で、支払い用のプロファイル作成（未完了）と、レスポンシブのディスプレイ広告ユニットの作成を行う。
   - EEA・英国・スイスの利用者がいるので、「プライバシーとメッセージ」で同意メッセージ（Google 認定 CMP）を有効にする。
2. **Stripe**（まずサンドボックスで）: 商品「広告非表示」と買い切り（one_time・JPY）の Price を作る。
   制限付きキー（`rk_`、Checkout Sessions: 書き込み、Prices: 読み取り）を作る。
   Webhook エンドポイント `https://backend-652691189545.asia-northeast1.run.app/api/billing/webhook` を
   API バージョン `2026-11-18.endive`、イベント `checkout.session.completed` と `checkout.session.async_payment_succeeded` で作り、
   署名シークレット（`whsec_`）を控える。
3. **backend の設定**: キーと署名シークレットを Secret Manager（例: `backend-stripe-api-key`、`backend-stripe-webhook-secret`）に入れ、
   `gcloud run services update backend --region=asia-northeast1 --project=argon-depth-446413-t0 --account=<アカウント>
   --update-secrets=STRIPE_API_KEY=backend-stripe-api-key:latest,STRIPE_WEBHOOK_SECRET=backend-stripe-webhook-secret:latest
   --update-env-vars=STRIPE_PRICE_ID=<price_...>`。実行サービスアカウントにシークレットの読み取り権限が要る。
4. **frontend の `.env.local`**: `NEXT_PUBLIC_ADSENSE_CLIENT=ca-pub-6264621065760278` と `NEXT_PUBLIC_ADSENSE_SLOT`（1 で作る広告ユニットのID）。ビルド時に埋め込まれる。
   販売者と連絡先（`support@howlrs.net`）はポートフォリオの特商法ページにあり、このアプリには設定しない。
5. **手元での通し確認（サンドボックス）**: `stripe login` のうえ、backend を `FIRESTORE_EMULATOR_HOST` を付けて
   Firestore エミュレータにつないで起動し（本番の `entitlements` に書かない）、`stripe listen --forward-to localhost:<port>/api/billing/webhook`
   の `whsec_` を `STRIPE_WEBHOOK_SECRET` にする。テストカードで購入 → `/ad-free/success` → confirm → Webhook が同じ記録になること、
   返金扱い（`ad_free=false`）にした購入が confirm で戻らないことを確かめる。
   レート制限（tower_governor）は利用者の IP を `X-Forwarded-For` から取る。本番では Google のフロントエンドが付けるが、
   手元にはないので、frontend の前に `X-Forwarded-For` を付ける小さなプロキシを置く（curl なら `-H 'X-Forwarded-For: 127.0.0.1'`）。
   付けないと signup・signin・購入APIが 500（Unable To Extract Key!）になる。エミュレータには Java 21 以上が要る。
   2026-12-03 に Stripe のサンドボックスでこの確認をすべて通した。
6. **デプロイ**: backend → frontend を `./deploy.sh --preview` で preview に出し、サンドボックスのキーで購入〜広告が消えるまでを
   確認する（テスト購入の記録は本番 Firestore の `entitlements` に残るので、確認後に消す）。問題なければ backend の
   Stripe 設定を本番のキー・Price・Webhook に差し替え、frontend の配信を切り替える。
7. 利用規約・プライバシーポリシーの広告・購入に関する条項と最終更新日（2026年12月2日）は、`NEXT_PUBLIC_ADSENSE_*` を入れた
   ビルドでだけ表示される（入れていないビルドは以前の文面のまま）。公開日に合わせて日付を直す。

### 切り戻し

- 広告だけ止める: frontend の `.env.local` から `NEXT_PUBLIC_ADSENSE_*` を外して再デプロイ（購入ボタンも消える）。
- 購入だけ止める: backend の `STRIPE_*` のどれかを外す（`/api/billing/*` が受付停止になる。購入済みの人の広告非表示は続く）。

