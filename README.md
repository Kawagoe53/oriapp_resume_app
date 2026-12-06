# rireki.

**オーストラリアで仕事を探すワーホリ・留学生向けの英文履歴書作成サービスです。**

![rireki.のトップ画面。左にサービス紹介と体験ボタン、右に英文履歴書の完成見本が表示されている](docs/images/rireki-home.png)

## サービスURL

[サービスを開く](https://rireki-maker.vercel.app/) · [英文Resumeの完成見本を見る](https://rireki-maker.vercel.app/#sample)

## サービス概要

![オーストラリアで仕事を探す。まず、Resumeから。AIの質問に答えながら、自分の経験を英文履歴書にまとめるサービスです。](docs/images/service-overview.png)

## 開発の背景

私自身、ワーキングホリデーでオーストラリアに滞在していたとき、仕事探しに使う英文履歴書を作るのに苦労しました。現地で出会った日本人のことも思い浮かべながら、留学やワーキングホリデーでオーストラリアに来た人の力になりたいと考えました。

自分の経験を英文履歴書にまとめ、仕事に応募する一歩を踏み出せるように。そんな思いから、rireki.を開発しました。

## 使い方

トップページの「登録せずに体験する」から、登録前にサンプルで作成の流れを試せます。自分のResumeを作るには、メールアドレスまたはGoogleアカウントで登録・ログインします。

| 手順 | できること |
| --- | --- |
| 1. 職種を選ぶ | カフェ・飲食、農業、ホテルから、応募先に近い職種を選びます。 |
| 2. チャットで質問に答える | これまでの仕事や得意なことを伝え、AIで英文Resumeを作成します。 |
| 3. 編集して確認する | 自己PR・職歴・学歴・スキルなどを修正し、プレビューで確認します。 |
| 4. PDFで保存する | プレビューから印刷画面を開き、ブラウザーの「PDFに保存」を選びます。 |

作成したResumeは一覧から開き直して編集できます。AI作成の月間上限はアプリ内で確認できます。

## 機能一覧

| ログイン画面 | 履歴書一覧画面 |
| --- | --- |
| ![メールアドレスとパスワードの入力欄、Googleでの登録ボタンがあるログイン画面](docs/images/login.png) | ![作成途中と完成済みの履歴書がカードで並ぶ一覧画面](docs/images/resume-list.png) |
| メールアドレスとパスワード、またはGoogleアカウントでログインできます。 | 作成途中の履歴書を再開したり、完成した履歴書のプレビューを開いたりできます。 |

| 業種選択画面 | チャット画面 |
| --- | --- |
| ![カフェ・飲食、農業、ホテルの選択肢と任意のタイトル欄](docs/images/job-selection.png) | ![氏名を尋ねる最初の質問とメッセージ入力欄](docs/images/resume-chat.png) |
| 応募したい業種を選び、必要に応じて管理用のタイトルを付けて作成を始めます。 | 日本語の質問に一つずつ答え、英文履歴書にまとめる情報を入力します。 |

| AI使用回数画面 | お問い合わせ画面 |
| --- | --- |
| ![今月のAI生成回数と作成日を確認できるカレンダー](docs/images/ai-usage.png) | ![問い合わせの種類・名前・メールアドレス・題名・内容を入力するフォーム](docs/images/contact.png) |
| 今月の残り回数とリセット日を確認できます。カレンダーで日付を選ぶと、その日に作成した履歴書を確認できます。 | 使い方の質問、不具合報告、機能の要望をログインせずに送信できます。 |

## 使用技術

| 領域 | 技術 |
| --- | --- |
| フロントエンド | ![Next.js 16 (App Router)](https://img.shields.io/badge/Next.js%2016%20%28App%20Router%29-25282d?style=flat) ![React 19](https://img.shields.io/badge/React%2019-18566b?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-245d99?style=flat) ![Tailwind CSS 4](https://img.shields.io/badge/Tailwind%20CSS%204-12657a?style=flat) ![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-343943?style=flat) |
| API | ![Next.js Route Handlers](https://img.shields.io/badge/Next.js%20Route%20Handlers-25282d?style=flat) ![Zod](https://img.shields.io/badge/Zod-29497d?style=flat) |
| 認証 | ![Supabase Auth](https://img.shields.io/badge/Supabase%20Auth-226244?style=flat) ![Google OAuth](https://img.shields.io/badge/Google%20OAuth-30598a?style=flat) ![メール／パスワード](https://img.shields.io/badge/%E3%83%A1%E3%83%BC%E3%83%AB%EF%BC%8F%E3%83%91%E3%82%B9%E3%83%AF%E3%83%BC%E3%83%89-39414a?style=flat) |
| データベース | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat) ![Prisma 7](https://img.shields.io/badge/Prisma%207-2d3748?style=flat) |
| 英文生成 | ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-39414a?style=flat) |
| 問い合わせ通知 | ![Resend](https://img.shields.io/badge/Resend-25282d?style=flat) |
| ホスティング | ![Vercel](https://img.shields.io/badge/Vercel-25282d?style=flat) |

## ER図

`User.supabaseId` がSupabase AuthのユーザーIDに対応します。各Resumeには職歴と作成時のチャット履歴が紐づきます。問い合わせは未ログインでも送信できるため、発信元ユーザーとの関連は任意です。フィールドの詳細は[Prismaスキーマ](prisma/schema.prisma)を参照してください。

```mermaid
erDiagram
    USER ||--o{ RESUME : "作成する"
    RESUME ||--o{ JOB_EXPERIENCE : "職歴"
    RESUME ||--o{ CHAT_MESSAGE : "チャット履歴"
    USER ||--o{ AI_USAGE : "AI利用履歴"
    USER o|--o{ CONTACT : "問い合わせ"
```

## インフラ構成図

ブラウザーから履歴書APIにアクセスすると、サーバーがSupabaseの認証情報を検証し、Prisma経由でPostgreSQLに読み書きします。英文生成と問い合わせ通知は、それぞれサーバーから外部サービスを呼び出します。

```mermaid
flowchart LR
    Browser["ブラウザー"] --> UI
    subgraph Vercel["Vercel"]
        UI["Next.js の画面"]
        API["Next.js の API"]
    end
    UI --> Auth["Supabase Auth"]
    UI --> API
    API -->|認証情報を検証| Auth
    API -->|Prisma| DB["PostgreSQL"]
    API -->|英文生成| AI["OpenAI API"]
    API -->|問い合わせ通知| Mail["Resend"]
```

## 今後の展望

- **履歴書テンプレート** — 応募先や好みに合わせて、英文履歴書のレイアウトを選べるようにします。
- **顔写真の追加** — 必要に応じて、履歴書に顔写真を載せられるようにします。
- **オーストラリアでの仕事探しのTips** — 求人の探し方や応募メッセージの書き方など、履歴書を作った後に役立つ情報をまとめます。
- **応募履歴の管理** — 応募先、応募日、提出した履歴書、返信状況を記録し、一覧で確認できるようにします。

## ローカル開発

Node.js 24、npm、開発用のSupabaseプロジェクトとPostgreSQLデータベースを用意します。

### 1. 依存パッケージをインストールする

```bash
git clone https://github.com/Kawagoe53/oriapp_resume_app.git
cd oriapp_resume_app
npm ci
```

### 2. 環境変数を設定する

リポジトリのルートに `.env` を作成します。Next.jsとPrisma CLIの両方がこのファイルを読み込みます。

| 環境変数 | 設定する値 |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | SupabaseプロジェクトのURL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabaseの公開用anonキー |
| `NEXT_PUBLIC_APP_BASE_URL` | ローカルでは `http://localhost:3000` |
| `DATABASE_URL` | アプリが実行時に使うPostgreSQL接続URL |
| `DIRECT_URL` | Prisma CLIがマイグレーションに使う接続URL。直接接続またはセッションプーラーを使用 |
| `OPENAI_API_KEY` | 英文生成に使うOpenAI APIキー |
| `AI_USAGE_MONTHLY_LIMIT` | 任意。ユーザーごとの月間AI作成上限。既定値は `5` |
| `RESEND_API_KEY` | 問い合わせ通知を使う場合のResend APIキー |
| `CONTACT_EMAIL` | 問い合わせ通知の宛先 |
| `CONTACT_FROM_EMAIL` | 問い合わせ通知の送信元。省略時は `onboarding@resend.dev` |

### 3. 認証のリダイレクト先を登録する

Supabase AuthのSite URLを `http://localhost:3000` に設定し、Redirect URLsに以下を追加します。Googleログインを使う場合は、Supabase AuthのGoogleプロバイダーも有効にします。

- `http://localhost:3000/login` — メール登録の確認後
- `http://localhost:3000/resumes` — Googleログイン後
- `http://localhost:3000/reset-password` — パスワード再設定

メール送信と再設定の詳しい設定は[パスワード再設定の運用設定](docs/password-reset.md)を参照してください。

### 4. DBを準備して起動する

```bash
npx prisma migrate deploy
npx prisma generate
npm run dev
```

ブラウザーで [http://localhost:3000](http://localhost:3000) を開きます。

### 開発コマンド

| コマンド | 用途 |
| --- | --- |
| `npm run lint` | ESLintでコードを検査する |
| `node --test tests/*.test.mjs` | パスワード再設定の既存テストを実行する |
| `npm run build` | 本番用にビルドする |
