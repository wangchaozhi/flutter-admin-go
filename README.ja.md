<div align="center">

<img src="front/mobile/macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-admin-go Logo" />

# flutter-admin-go

**Go バックエンド・React 19 管理画面・Flutter モバイルで構成されたフルスタックマッチングアプリ。RBAC 権限・写真審査・WebSocket リアルタイムチャットに対応。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-admin-go?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-admin-go/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-admin-go?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-admin-go/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/flutter-admin-go/releases/latest)

</div>

---

Go バックエンド、React 運営管理画面、Flutter モバイルアプリで構成されたフルスタックのマッチングアプリデモです。

## 技術スタック

| レイヤー | 技術 |
|----------|------|
| バックエンド | Go 1.26 · GORM · gorilla/websocket · go-redis · minio-go |
| データベース | PostgreSQL 16 · Redis 7.4 |
| オブジェクトストレージ | MinIO |
| 管理画面 | React 19 · TypeScript 6 · Vite 8 · lucide-react |
| モバイルアプリ | Flutter 3.10 · forui · web_socket_channel · http |
| インフラ | Docker Compose |

## プロジェクト構成

```text
.
├── docker-compose.yml          # PostgreSQL + MinIO + Redis ローカル開発環境
├── backend/                    # Go バックエンドモジュール
│   ├── cmd/server/main.go      # サーバーエントリポイント
│   └── internal/
│       ├── auth/               # ログイン認証（管理画面 + モバイル）
│       ├── admin/              # 管理画面 API（ユーザー/ロール/メニュー/運営）
│       ├── mobile/             # モバイル API（プロフィール/おすすめ/いいね/マッチ/チャット）
│       ├── server/             # ルーティング登録と CORS 設定
│       ├── store/              # GORM 接続、Redis、MinIO、SQL マイグレーション
│       └── common/             # 統一レスポンス形式
├── front/admin/                # React 管理画面
│   └── src/
│       ├── features/           # ユーザー / ロール / メニュー / マッチング運営モジュール
│       └── components/         # 共通コンポーネント
└── front/mobile/               # Flutter モバイルアプリ（心遇）
    └── lib/
        ├── core/               # API クライアント
        └── features/           # ログイン / ホーム（おすすめ・チャット・マイページ）
```

## 機能概要

### 管理画面
- ログイン認証およびロールベースのボタン単位権限管理（RBAC）
- ユーザー・ロール・メニューの CRUD 管理
- マッチング運営：写真審査、マッチセッション確認、メッセージ閲覧、アプリ設定
- アバターアップロード（MinIO）、テーマ切替（`system` / `light` / `dark`）

### モバイルアプリ（心遇）
- ユーザー登録・ログイン
- プロフィール編集（都市・年齢・身長・学歴・職業・収入・交際意向）
- 審査フロー付きの写真アップロード
- おすすめカード（都市／スコア／認証フィルタ対応）、いいね / Pass 操作
- 未読件数付きマッチング一覧
- リアルタイムチャット（WebSocket + Redis Pub/Sub）

## 動作環境

- Docker / Docker Compose
- Go 1.26+
- Node.js 18+ および npm
- Flutter SDK 3.10+

## クイックスタート

### 1. 基盤サービスの起動

```bash
docker compose up -d postgres minio redis
```

デフォルト接続情報：

| サービス | アドレス | アカウント / パスワード |
|----------|----------|-------------------------|
| PostgreSQL | localhost:5432 · DB `flutter_admin_go` | `admin_go` / `admin_go_password` |
| MinIO API | localhost:9000 | `admin_go` / `admin_go_password` |
| MinIO Console | localhost:9001 | `admin_go` / `admin_go_password` |
| Redis | localhost:6379 | — |

### 2. バックエンドの起動

```bash
cd backend
go mod download
go run ./cmd/server
```

`http://localhost:8080` で起動し、初回起動時に `internal/store/migrations/` の SQL マイグレーションを自動実行します。

環境変数でデフォルト設定を上書きできます：

```bash
DATABASE_DSN="host=localhost port=5432 user=admin_go password=admin_go_password dbname=flutter_admin_go sslmode=disable TimeZone=Asia/Shanghai"
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=admin_go
MINIO_SECRET_KEY=admin_go_password
MINIO_USE_SSL=false
MINIO_AVATAR_BUCKET=admin-avatars
```

ヘルスチェック：`GET /api/health`

### 3. 管理画面の起動

```bash
cd front/admin
npm install
npm run dev
```

デフォルトアカウント：

| アカウント | パスワード | 説明 |
|------------|------------|------|
| `admin` | `admin` | すべてのメニュー・ボタン権限 |
| `operator` | `123456` | 制限付き権限 |

### 4. モバイルアプリの起動

```bash
cd front/mobile
flutter pub get
flutter run
```

デフォルトアカウント：

| アカウント | パスワード |
|------------|------------|
| `13800000000` | `123456` |

> Android エミュレータからバックエンドへ接続する場合、ホストは自動的に `10.0.2.2` に置換されます。

## バックエンド API

### 認証

```text
POST /api/admin/login        管理画面ログイン
POST /api/mobile/login       モバイルログイン
POST /api/mobile/register    モバイル新規登録
```

### 管理画面（Authorization トークン必須）

```text
GET  /api/admin/profile                     現在のユーザー情報と権限を取得
PUT  /api/admin/profile/theme               テーマ変更（system/light/dark）
POST /api/admin/profile/avatar              アバターアップロード
GET  /api/admin/profile/assets/avatar       オリジナルアバター取得
GET  /api/admin/profile/assets/thumbnail    サムネイル取得

GET    /api/admin/users          ユーザー一覧
POST   /api/admin/users          ユーザー作成（user:create 必須）
PUT    /api/admin/users/{id}     ユーザー編集（user:edit 必須）
DELETE /api/admin/users/{id}     ユーザー削除（user:delete 必須）

GET    /api/admin/roles          ロール一覧
POST   /api/admin/roles          ロール作成（role:create 必須）
PUT    /api/admin/roles/{id}     ロール編集（role:edit 必須）
DELETE /api/admin/roles/{id}     ロール削除（role:delete 必須）

GET    /api/admin/menus          メニュー一覧
POST   /api/admin/menus          メニュー作成（menu:create 必須）
PUT    /api/admin/menus/{id}     メニュー編集（menu:edit 必須）
DELETE /api/admin/menus/{id}     メニュー削除（menu:delete 必須）

GET /api/admin/dating/users          マッチングユーザー一覧
GET /api/admin/dating/photos         審査待ち写真一覧
PUT /api/admin/dating/photos/{id}    写真審査（approved/rejected、dating:review 必須）
GET /api/admin/dating/matches        マッチセッション一覧
GET /api/admin/dating/messages       メッセージ一覧
GET /api/admin/dating/settings       アプリ設定
```

### モバイル（Authorization トークン必須）

```text
GET  /api/mobile/profile              プロフィールと写真を取得
PUT  /api/mobile/profile              プロフィール更新
POST /api/mobile/photos               写真アップロード

GET  /api/mobile/recommendations      おすすめユーザー（city/minScore/verifiedOnly フィルタ対応）
GET  /api/mobile/likes                いいねしたユーザー
POST /api/mobile/likes                いいね送信
GET  /api/mobile/passes               Pass したユーザー
POST /api/mobile/passes               Pass 送信

GET  /api/mobile/matches              マッチ一覧（未読件数付き）
GET  /api/mobile/chats/{matchId}      チャット履歴
POST /api/mobile/chats/{matchId}      メッセージ送信
WS   /api/mobile/ws/chats/{matchId}   WebSocket リアルタイムチャット
```

統一レスポンス形式：

```json
{ "code": 0, "msg": "ok", "data": {} }
```

## データベースマイグレーション

マイグレーションファイルは `backend/internal/store/migrations/` に配置され、起動時に順次自動実行されます（適用履歴は `schema_migrations` に記録）。

| ファイル | 内容 |
|----------|------|
| `001_schema.sql` | 管理画面テーブル（`admin_users`/`roles`/`menus`）とモバイル基本テーブル |
| `002_seed.sql` | デフォルトユーザー・ロール・メニュー・権限データ |
| `003_admin_user_profile.sql` | `admin_users` 拡張カラム（`theme`/`avatar_key`/`thumbnail_key`） |
| `004_dating.sql` | マッチング関連テーブル（`profiles`/`photos`/`likes`/`matches`/`messages`）とテストデータ |
| `005_fix_role_menu_ids.sql` | `role` `menu_ids` データ形式の修正 |
| `006_mobile_passes.sql` | `mobile_passes` テーブル（Pass 履歴） |
| `007_mobile_default_account.sql` | モバイル初期アカウントおよびプロフィール／写真データ |
| `008_dating_reads_and_settings.sql` | メッセージ既読管理およびアプリ設定テーブル |

## よく使うコマンド

```bash
# 基盤サービス
docker compose up -d postgres minio redis
docker compose logs -f postgres
docker compose logs -f redis

# バックエンド
cd backend
go run ./cmd/server
go test ./...

# 管理画面
cd front/admin
npm run dev
npm run build

# モバイルアプリ
cd front/mobile
flutter run
flutter build apk
```

## コラボレーション

本プロジェクトは `wangchaozhi` がメンテナンスしており、Codex が AI プログラミング協働者として実装・ドキュメント整備・トラブルシューティングに参加しています。
