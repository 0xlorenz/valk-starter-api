# valk-starter-api

A starter template and working reference for building real-world HTTP JSON APIs in [Valk](https://valk-lang.dev).

Clone this repo to bootstrap a new backend without wiring up boilerplate from scratch — or read through `src/` to see how Valk's ecosystem libraries fit together in a single, production-hardened binary.

## What's already wired up

| Layer | Powered by | Included out of the box |
| :--- | :--- | :--- |
| **HTTP & JSON** | `valk.http`, `valk.json` | Router, 64 KiB body cap, graceful `SIGINT`/`SIGTERM` shutdown |
| **Database & Migrations** | [valk-sql](https://github.com/0xlorenz/valk-sql) + [valk-sqlite](https://github.com/0xlorenz/valk-sqlite) | SQLite WAL pool + SQL migrations embedded into the binary (`#embed_dir`) |
| **Auth & Passwords** | [valk-jwt](https://github.com/0xlorenz/valk-jwt) + `valk.crypto` | HS256 JWT sessions, Argon2id hashing, token revocation, timing-safe login |
| **Cache & Rate Limiting** | [valk-redis](https://github.com/0xlorenz/valk-redis) *(optional)* | Profile caching, logout denylist, atomic Lua rate limiter (falls back to SQLite + in-memory if omitted) |
| **CLI & Admin Tools** | [valk-cli](https://github.com/0xlorenz/valk-cli) | `serve`, `migrate`, `user create/list/delete`, shell tab completion |
| **IDs & Observability** | [valk-uuid](https://github.com/0xlorenz/valk-uuid) + [valk-metrics](https://github.com/0xlorenz/valk-metrics) | Time-ordered UUIDv7 IDs, `/health` probe, Prometheus `/metrics` |

## Get started

Requires Valk 0.12.0+ and `libsqlite3` installed on your system. Redis is optional.

```sh
git clone https://github.com/0xlorenz/valk-starter-api.git my-api
cd my-api

vman install   # Fetch Valk dependencies
make api       # Compile the ./api binary

# Run migrations and start the server
./api migrate --database app.db
./api serve --secret "$(head -c 32 /dev/urandom | base64)" --database app.db
```

Pass `--redis 127.0.0.1:6379` (or a `redis://` / `rediss://` / `unix://` URL) to enable Redis caching, distributed token revocation, and rate limiting.

Try the running API:

```sh
# Register and sign in
curl -s -XPOST localhost:8080/users -d '{"email":"ada@example.com","password":"a-good-password"}'
TOKEN=$(curl -s -XPOST localhost:8080/login -d '{"email":"ada@example.com","password":"a-good-password"}' | jq -r .token)

# Fetch your profile and inspect metrics
curl -s localhost:8080/me -H "Authorization: Bearer $TOKEN"
curl -s localhost:8080/metrics
```

## Project layout

Only six source files — easy to read end-to-end and adapt to your own domain:

```text
├── src/
│   ├── main.valk       # CLI entrypoint (serve, migrate, user commands, shell completions)
│   ├── api.valk        # HTTP router, JWT auth middleware, route handlers, Prometheus metrics
│   ├── users.valk      # User model, Argon2id password checks, CRUD queries
│   ├── store.valk      # SQLite connection setup & embedded migration runner
│   ├── cache.valk      # Optional Redis cache, token denylist & Lua rate limiter
│   └── config.valk     # Typed config loaded from CLI flags and environment variables
├── migrations/
│   └── 0001-users.sql  # SQLite schema (compiled into the binary via #embed_dir)
└── tests/
    └── api-tests.valk  # Unit, CLI, config, and end-to-end HTTP tests
```

**Where to start customizing:**
- Add a new table → drop `0002-your-table.sql` into `migrations/` and run `./api migrate`.
- Add a new endpoint → register the route and handler in [`src/api.valk`](src/api.valk).
- Add an admin CLI command → attach a subcommand in [`src/main.valk`](src/main.valk).

## Included starter endpoints

| Endpoint | Auth | Purpose |
| :--- | :--- | :--- |
| `GET /health` | None | Checks SQLite (and Redis if configured) |
| `GET /metrics` | None | Exposes Prometheus metrics |
| `POST /users` | None | Registers a new user |
| `POST /login` | None | Verifies credentials and returns a signed JWT |
| `POST /logout` | Bearer | Revokes the active token and clears cached profile |
| `GET /me` | Bearer | Returns the authenticated user |
| `PATCH /me` | Bearer | Updates email and/or password |
| `DELETE /me` | Bearer | Deletes the account and revokes the token |

## Configuration

Every setting can be passed as a CLI flag or environment variable:

| Flag | Env var | Default | Scope |
| :--- | :--- | :--- | :--- |
| `--database`, `-d` | `API_DATABASE` | `app.db` | All commands |
| `--host`, `-H` | `API_HOST` | `127.0.0.1` | `serve` |
| `--port`, `-p` | `API_PORT` | `8080` | `serve` |
| `--secret`, `-s` | `API_SECRET` | *(required)* | `serve` |
| `--session-seconds` | `API_SESSION_SECONDS` | `3600` | `serve` |
| `--redis`, `-r` | `API_REDIS` | *(disabled)* | `serve` |

Admin commands: `./api migrate`, `./api user create|list|delete`, and `./api completion bash|zsh|fish|powershell`.

## Development & testing

```sh
make deps        # Fetch package dependencies
make api         # Build ./api binary
make lint        # Lint with --deny-warnings
make test        # Run unit, CLI, and HTTP tests
make cache       # Optional: start a Redis container on 127.0.0.1:6399 for cache tests
make cache-down  # Stop and remove the Redis test container
```

## License

[MIT](LICENSE).
