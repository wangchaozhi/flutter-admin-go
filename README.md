<div align="center">

<img src="front/mobile/macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-admin-go Logo" />

# flutter-admin-go

**A full-stack matchmaking & dating app demo built with Go, React 19, and Flutter — featuring RBAC operations, photo moderation, and real-time WebSocket chat.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-admin-go?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-admin-go/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-admin-go?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-admin-go/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/flutter-admin-go/releases/latest)

</div>

---

A full-stack matchmaking and dating application demo consisting of a Go backend, a React operations admin console, and a Flutter mobile app.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Go 1.26 · GORM · gorilla/websocket · go-redis · minio-go |
| Database | PostgreSQL 16 · Redis 7.4 |
| Object Storage | MinIO |
| Admin Console | React 19 · TypeScript 6 · Vite 8 · lucide-react |
| Mobile App | Flutter 3.10 · forui · web_socket_channel · http |
| Infrastructure | Docker Compose |

## Project Structure

```text
.
├── docker-compose.yml          # PostgreSQL + MinIO + Redis local dev environment
├── backend/                    # Go backend module
│   ├── cmd/server/main.go      # Server entry point
│   └── internal/
│       ├── auth/               # Authentication (admin + mobile)
│       ├── admin/              # Admin APIs (users / roles / menus / dating ops)
│       ├── mobile/             # Mobile APIs (profile / recommendations / likes / matches / chat)
│       ├── server/             # Route registration and CORS config
│       ├── store/              # GORM connection, Redis, MinIO, SQL migrations
│       └── common/             # Unified response format
├── front/admin/                # React admin console
│   └── src/
│       ├── features/           # Users / Roles / Menus / Dating operations modules
│       └── components/         # Shared components
└── front/mobile/               # Flutter mobile app (Xinyu Matchmaking)
    └── lib/
        ├── core/               # API client
        └── features/           # Login / Home (Discover · Chat · Profile)
```

## Features

### Admin Console
- Login authentication with role-based button-level access control (RBAC)
- Full CRUD management for users, roles, and menus
- Matchmaking operations: photo moderation, match session inspection, message browsing, and app settings
- Avatar upload (MinIO) and theme switching (`system` / `light` / `dark`)

### Mobile App (Xinyu Matchmaking)
- User registration and login
- Profile editing (city, age, height, education, occupation, income, relationship intent)
- Photo upload with moderation workflow
- Recommendation cards (filterable by city, score, and verification) with Like / Pass actions
- Match list with unread message counts
- Real-time chat powered by WebSocket + Redis Pub/Sub

## Prerequisites

- Docker / Docker Compose
- Go 1.26+
- Node.js 18+ and npm
- Flutter SDK 3.10+

## Quick Start

### 1. Start Infrastructure Services

```bash
docker compose up -d postgres minio redis
```

Default connection details:

| Service | Address | Credentials |
|---------|---------|-------------|
| PostgreSQL | localhost:5432 · DB `flutter_admin_go` | `admin_go` / `admin_go_password` |
| MinIO API | localhost:9000 | `admin_go` / `admin_go_password` |
| MinIO Console | localhost:9001 | `admin_go` / `admin_go_password` |
| Redis | localhost:6379 | — |

### 2. Start the Backend

```bash
cd backend
go mod download
go run ./cmd/server
```

The service runs on `http://localhost:8080` and automatically applies SQL migrations in `internal/store/migrations/` on first startup.

Override defaults via environment variables:

```bash
DATABASE_DSN="host=localhost port=5432 user=admin_go password=admin_go_password dbname=flutter_admin_go sslmode=disable TimeZone=Asia/Shanghai"
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=admin_go
MINIO_SECRET_KEY=admin_go_password
MINIO_USE_SSL=false
MINIO_AVATAR_BUCKET=admin-avatars
```

Health check: `GET /api/health`

### 3. Start the Admin Console

```bash
cd front/admin
npm install
npm run dev
```

Default accounts:

| Username | Password | Role / Scope |
|----------|----------|--------------|
| `admin` | `admin` | All menu and button permissions |
| `operator` | `123456` | Restricted permissions |

### 4. Start the Mobile App

```bash
cd front/mobile
flutter pub get
flutter run
```

Default account:

| Phone / Username | Password |
|------------------|----------|
| `13800000000` | `123456` |

> On Android emulators, the backend host is automatically mapped to `10.0.2.2`.

## Backend APIs

### Authentication

```text
POST /api/admin/login        Admin login
POST /api/mobile/login       Mobile login
POST /api/mobile/register    Mobile registration
```

### Admin (requires Authorization token)

```text
GET  /api/admin/profile                     Get current user profile & permissions
PUT  /api/admin/profile/theme               Update theme (system/light/dark)
POST /api/admin/profile/avatar              Upload avatar
GET  /api/admin/profile/assets/avatar       Get original avatar
GET  /api/admin/profile/assets/thumbnail    Get avatar thumbnail

GET    /api/admin/users          List users
POST   /api/admin/users          Create user (requires user:create)
PUT    /api/admin/users/{id}     Update user (requires user:edit)
DELETE /api/admin/users/{id}     Delete user (requires user:delete)

GET    /api/admin/roles          List roles
POST   /api/admin/roles          Create role (requires role:create)
PUT    /api/admin/roles/{id}     Update role (requires role:edit)
DELETE /api/admin/roles/{id}     Delete role (requires role:delete)

GET    /api/admin/menus          List menus
POST   /api/admin/menus          Create menu (requires menu:create)
PUT    /api/admin/menus/{id}     Update menu (requires menu:edit)
DELETE /api/admin/menus/{id}     Delete menu (requires menu:delete)

GET /api/admin/dating/users          List dating users
GET /api/admin/dating/photos         List pending photos
PUT /api/admin/dating/photos/{id}    Moderate photo (approved/rejected, requires dating:review)
GET /api/admin/dating/matches        List match sessions
GET /api/admin/dating/messages       List messages
GET /api/admin/dating/settings       App settings
```

### Mobile (requires Authorization token)

```text
GET  /api/mobile/profile              Get profile & photos
PUT  /api/mobile/profile              Update profile
POST /api/mobile/photos               Upload photo

GET  /api/mobile/recommendations      Recommended users (filters: city/minScore/verifiedOnly)
GET  /api/mobile/likes                Liked users
POST /api/mobile/likes                Like user
GET  /api/mobile/passes               Passed users
POST /api/mobile/passes               Pass user

GET  /api/mobile/matches              Match list (with unread counts)
GET  /api/mobile/chats/{matchId}      Chat history
POST /api/mobile/chats/{matchId}      Send message
WS   /api/mobile/ws/chats/{matchId}   Real-time WebSocket chat
```

Unified response format:

```json
{ "code": 0, "msg": "ok", "data": {} }
```

## Database Migrations

Migration files live in `backend/internal/store/migrations/` and run automatically in order on startup, tracked in `schema_migrations`.

| File | Description |
|------|-------------|
| `001_schema.sql` | Admin tables (`admin_users`/`roles`/`menus`) and base mobile tables |
| `002_seed.sql` | Default users, roles, menus, and permissions |
| `003_admin_user_profile.sql` | Extended `admin_users` columns (`theme`/`avatar_key`/`thumbnail_key`) |
| `004_dating.sql` | Dating module tables (`profiles`/`photos`/`likes`/`matches`/`messages`) and seed data |
| `005_fix_role_menu_ids.sql` | Fix `role` `menu_ids` data format |
| `006_mobile_passes.sql` | `mobile_passes` table (Pass records) |
| `007_mobile_default_account.sql` | Default mobile account with profile & photos |
| `008_dating_reads_and_settings.sql` | Message read receipts and app settings tables |

## Common Commands

```bash
# Infrastructure
docker compose up -d postgres minio redis
docker compose logs -f postgres
docker compose logs -f redis

# Backend
cd backend
go run ./cmd/server
go test ./...

# Admin console
cd front/admin
npm run dev
npm run build

# Mobile app
cd front/mobile
flutter run
flutter build apk
```

## Collaboration

Maintained by `wangchaozhi`, with Codex assisting as an AI programming collaborator on implementation, documentation, and troubleshooting.
