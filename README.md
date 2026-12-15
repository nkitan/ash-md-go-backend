# Go Backend for the Ash-MD Blog

A Go (Gin) backend for the Ash-MD blog: user auth (password + Google),
blog creation/search/feed endpoints, and S3-backed storage upload URLs,
persisting to PostgreSQL via GORM and using Firebase Auth for Google
sign-in verification.

## Features

- Auth: `POST /signup`, `POST /signin`, `POST /google-auth` (JWT access
  tokens signed with `ACCESS_TOKEN_SECRET`)
- Blogs: `POST /create-blog` (authenticated), `POST /latest-blogs`,
  `POST /latest-blogs-count`, `POST /search-blogs`,
  `POST /search-blogs-count`, `GET /trending-blogs`
- Storage: `GET /get-upload-url` (authenticated) returns a presigned AWS
  S3 upload URL
- PostgreSQL via GORM (`Users`/`Blogs`/`Comments` auto-migration on start)
- Firebase Admin (Google token verification) and AWS SDK v2 (S3)

## Prerequisites

- Go ≥ 1.19 (per `go.mod`)
- PostgreSQL
- A Firebase service-account key (for Google auth)
- An AWS S3 bucket + credentials (for storage endpoints)

## Quick start

```sh
git clone https://github.com/nkitan/ash-md-go-backend
cd ash-md-go-backend

# 1. Install Go packages
go mod tidy

# 2. Configure secrets/integrations (.env is required — the server exits without it)
cp .env.example .env
#    then edit .env (ACCESS_TOKEN_SECRET, AWS_*, FIREBASE_CREDENTIALS, PORT)

# 3. Point config.json at your PostgreSQL server
#    (the committed config.json uses localhost placeholder credentials)
$EDITOR config.json

# 4. Start the server
go run .
```

The server listens on `$PORT` (default `3000`, see `.env.example`).

## Usage

```sh
# Sign up (password: min. 6 chars)
curl -X POST http://localhost:3000/signup \
  -H 'Content-Type: application/json' \
  -d '{"fullname": "Ankit Das", "email": "ankit@example.com", "password": "secret1"}'

# Sign in — returns an access_token on success
curl -X POST http://localhost:3000/signin \
  -H 'Content-Type: application/json' \
  -d '{"email": "ankit@example.com", "password": "secret1"}'

# Latest blogs (public)
curl -X POST http://localhost:3000/latest-blogs \
  -H 'Content-Type: application/json' -d '{}'

# Trending blogs (public)
curl http://localhost:3000/trending-blogs

# Authenticated endpoints need the JWT from sign-in:
curl http://localhost:3000/get-upload-url \
  -H "Authorization: Bearer <access_token>"
```

## Project structure

```
main.go            # Entry point: config, DB/Firebase/AWS init, Gin router
config.json        # PostgreSQL connection settings (edit before running)
.env.example       # Example environment (copy to .env)
constants/         # Shared constants
controllers/       # Handlers: auth.go, blog.go, storage.go
middleware/        # authenticate.go (JWT gate for protected routes)
models/            # GORM models + migrations (users, blogs, comments)
routes/            # Route registration: auth.go, blog.go, storage.go
utils/             # Config, database, Firebase and AWS setup
rest/              # REST Client example requests (.rest files)
```

## Development

```sh
go vet ./...    # Vet (there are currently no _test.go files)
go test ./...   # Tests (currently none — verifies everything compiles)
gofmt -l .      # List files that need formatting
```

## License

MIT — see [LICENSE](LICENSE).
