# Plan: Twitter/X-like Social Media App

## Stack
- Language: Go (net/http, stdlib only)
- Database: PostgreSQL
- Auth: Session-based (cookie, sessions stored in DB)
- Timeline: Pull-based
- Scope: Core only — auth, posts, likes, follows
- Deployment: Docker + docker-compose

---

## Project Structure

```
social-media/
├── cmd/
│   └── server/
│       └── main.go              # Entry point
├── internal/
│   ├── auth/
│   │   ├── handler.go           # HTTP handlers: register, login, logout
│   │   ├── service.go           # Business logic
│   │   └── session.go           # Session create/validate/delete
│   ├── user/
│   │   ├── handler.go           # HTTP handlers: get, update, delete, follow
│   │   ├── service.go
│   │   └── repository.go        # DB queries
│   ├── post/
│   │   ├── handler.go           # HTTP handlers: create, get, update, delete, timeline
│   │   ├── service.go
│   │   └── repository.go
│   ├── like/
│   │   ├── handler.go           # HTTP handlers: like, unlike, count
│   │   ├── service.go
│   │   └── repository.go
│   ├── middleware/
│   │   ├── auth.go              # RequireAuth middleware
│   │   └── ratelimit.go         # Basic rate limiter
│   └── db/
│       ├── db.go                # *sql.DB init, connection pool
│       └── migrations/          # SQL migration files
│           ├── 001_users.sql
│           ├── 002_sessions.sql
│           ├── 003_posts.sql
│           ├── 004_follows.sql
│           └── 005_likes.sql
├── config/
│   └── config.go                # Env var loading (DB URL, session secret, port)
├── docker-compose.yml
├── Dockerfile
└── go.mod
```

---

## Database Schema

### users
- `id` UUID PK
- `username` VARCHAR(50) UNIQUE NOT NULL
- `email` VARCHAR(255) UNIQUE NOT NULL
- `password_hash` VARCHAR NOT NULL
- `display_name` VARCHAR(100)
- `bio` TEXT
- `avatar_url` TEXT
- `created_at` TIMESTAMP
- `deleted_at` TIMESTAMP (soft delete)

### sessions
- `id` UUID PK
- `user_id` UUID FK → users.id
- `created_at` TIMESTAMP
- `expires_at` TIMESTAMP

### posts
- `id` UUID PK
- `user_id` UUID FK → users.id
- `content` TEXT (max 280 chars enforced in service)
- `parent_id` UUID FK → posts.id (nullable, for replies)
- `created_at` TIMESTAMP
- `deleted_at` TIMESTAMP (soft delete)

### follows
- `follower_id` UUID FK → users.id
- `followee_id` UUID FK → users.id
- `created_at` TIMESTAMP
- PRIMARY KEY (follower_id, followee_id)

### likes
- `user_id` UUID FK → users.id
- `post_id` UUID FK → posts.id
- `created_at` TIMESTAMP
- PRIMARY KEY (user_id, post_id)

---

## API Routes

### Auth
| Method | Route | Auth Required |
|--------|-------|---------------|
| POST | `/auth/register` | — |
| POST | `/auth/login` | — |
| POST | `/auth/logout` | ✓ |

### Users
| Method | Route | Auth Required |
|--------|-------|---------------|
| GET | `/users/{id}` | — |
| GET | `/users/{id}/posts` | — |
| GET | `/users/{id}/followers` | — |
| GET | `/users/{id}/following` | — |
| PATCH | `/users/{id}` | ✓ self only |
| DELETE | `/users/{id}` | ✓ self only |
| POST | `/users/{id}/follow` | ✓ |
| DELETE | `/users/{id}/follow` | ✓ |

### Posts
| Method | Route | Auth Required |
|--------|-------|---------------|
| POST | `/posts` | ✓ |
| GET | `/posts/{id}` | — |
| PATCH | `/posts/{id}` | ✓ owner only |
| DELETE | `/posts/{id}` | ✓ owner only |
| POST | `/posts/{id}/replies` | ✓ |
| GET | `/posts/{id}/replies` | — |

### Likes
| Method | Route | Auth Required |
|--------|-------|---------------|
| POST | `/posts/{id}/like` | ✓ |
| DELETE | `/posts/{id}/like` | ✓ |
| GET | `/posts/{id}/likes` | — |

### Timeline
| Method | Route | Auth Required |
|--------|-------|---------------|
| GET | `/timeline/home` | ✓ |
| GET | `/timeline/public` | — |

---

## Implementation Phases

### Phase 1: Foundation
1. Initialize `go.mod`, directory structure
2. `config/config.go` — load env vars (DB URL, session secret, port)
3. `db/db.go` — connect to Postgres, expose `*sql.DB`
4. Write all SQL migration files (5 tables)
5. `docker-compose.yml` (app + postgres services)
6. `Dockerfile`

### Phase 2: Auth
7. Session repository — `CreateSession`, `GetSessionByID`, `DeleteSession`
8. `auth/service.go` — `RegisterUser`, `LoginUser`, `LogoutUser`
9. `auth/handler.go` — `POST /auth/register`, `/login`, `/logout`
10. `middleware/auth.go` — `RequireAuth` (reads session cookie, attaches `userID` to `context.Context`)

### Phase 3: Users *(depends on Phase 2)*
11. `user/repository.go` — `GetByID`, `GetByUsername`, `Update`, `SoftDelete`, `CreateFollow`, `DeleteFollow`, `GetFollowers`, `GetFollowing`
12. `user/service.go` — wraps repo with validation and ownership checks
13. `user/handler.go` — all `/users/*` routes

### Phase 4: Posts *(depends on Phase 2, 3)*
14. `post/repository.go` — `Create`, `GetByID`, `Update`, `SoftDelete`, `GetByUserID`, `GetHomeTimeline`, `GetPublicTimeline`, `GetReplies`
15. `post/service.go` — enforce 280-char limit, ownership guard
16. `post/handler.go` — all `/posts/*` + `/timeline/*` routes

### Phase 5: Likes *(depends on Phase 4)*
17. `like/repository.go` — `LikePost`, `UnlikePost`, `GetLikeCount`, `HasLiked`
18. `like/service.go`
19. `like/handler.go` — `/posts/{id}/like` routes

### Phase 6: Router + Wiring *(depends on all phases)*
20. `cmd/server/main.go` — wire all handlers into `net/http` `ServeMux`, apply middleware

### Phase 7: Verification
21. `docker-compose up` — confirm DB + app start cleanly
22. Run migrations — all 5 tables created without error
23. Manual curl/Postman smoke tests for each route group
24. Auth guard: verify unauthenticated request to `POST /posts` returns `401`
25. Ownership guard: verify `PATCH /posts/{id}` by a different user returns `403`
26. Timeline: follow a user, create a post as them, verify it appears in `GET /timeline/home`

---

## Key Patterns

- **Repository pattern**: each domain has a `repository.go` that only touches the DB
- **Service layer**: enforces business rules (ownership, content validation)
- **Handler layer**: HTTP concerns only (parse request, call service, write response)
- **Context-carried user**: `RequireAuth` middleware attaches `userID` to `context.Context` using a typed key; downstream handlers extract it without string keys
- **Soft deletes**: all queries filter `WHERE deleted_at IS NULL`
- **Cursor pagination**: timelines use `(created_at, id)` cursor — no `OFFSET`

---

## Decisions

- Session cookies set with `HttpOnly`, `Secure`, `SameSite=Strict`
- Pull timeline query: `SELECT posts WHERE user_id IN (SELECT followee_id FROM follows WHERE follower_id = $1) ORDER BY created_at DESC`
- Replies use flat `parent_id` — no nested threading
- Soft deletes on `users` and `posts` tables
- **Out of scope**: notifications, reposts, media uploads, user search
