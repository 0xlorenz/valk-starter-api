# valk-starter-api

A production-ready JSON API starter in Valk — CLI commands, SQLite with embedded migrations, JWT sessions with revocation, Redis caching & rate limiting, UUIDv7, and Prometheus metrics.

**[Source](src/) · [Migrations](migrations/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Run it

Requires Valk 0.12.0 or newer and SQLite on the system. Redis is optional: without it, the API reads SQLite directly and tracks logged-out tokens in-process.

```sh
vman install                       # Fetch packages
make api                           # Build ./api

./api migrate --database app.db
./api user create ada@example.com "a-good-password" --database app.db
./api serve --secret "$(head -c 32 /dev/urandom | base64)" --database app.db --redis 127.0.0.1:6379
```

Exercise the running server:

```sh
curl -s localhost:8080/health
curl -s -XPOST localhost:8080/users -d '{"email":"bob@example.com","password":"a-good-password"}'
TOKEN=$(curl -s -XPOST localhost:8080/login -d '{"email":"bob@example.com","password":"a-good-password"}' | jq -r .token)
curl -s localhost:8080/me -H "Authorization: Bearer $TOKEN"
curl -s -XPATCH localhost:8080/me -H "Authorization: Bearer $TOKEN" -d '{"email":"bob2@example.com"}'
curl -s -XPOST localhost:8080/logout -H "Authorization: Bearer $TOKEN"
curl -s localhost:8080/metrics
```

## Endpoints

| Method & path | Auth | Description |
| :--- | :--- | :--- |
| `GET /health` | none | Verifies SQLite (`count_users`) and Redis (`ping`), returning `200` or `503` |
| `POST /users` | none | Registers an account (`201`, `400` invalid, `409` taken, `413` too large) |
| `POST /login` | none | Signs an HS256 JWT with `sub`, `email`, `jti`, `iat`, `exp` (`200`, `401`, `429`) |
| `POST /logout` | Bearer | Revokes the token's `jti` and clears the cached profile (`204`) |
| `GET /me` | Bearer | Returns the authenticated user profile (`200`, `401`, `503`) |
| `PATCH /me` | Bearer | Updates email and/or password (optional `current_password`), invalidates cache (`200`) |
| `DELETE /me` | Bearer | Deletes the account, invalidates cache, and revokes the token (`204`) |
| `GET /metrics` | none | Prometheus exposition metrics via `valk-metrics` middleware |

## Highlights

- **Real Valk ecosystem stack** — Combines [valk-cli](https://github.com/0xlorenz/valk-cli), [valk-sql](https://github.com/0xlorenz/valk-sql) + [valk-sqlite](https://github.com/0xlorenz/valk-sqlite), [valk-jwt](https://github.com/0xlorenz/valk-jwt), [valk-uuid](https://github.com/0xlorenz/valk-uuid), [valk-redis](https://github.com/0xlorenz/valk-redis), and [valk-metrics](https://github.com/0xlorenz/valk-metrics) with stdlib HTTP, Argon2id, JSON, and signals.
- **Security hardened by default** — `Cache-Control: no-store` on auth responses, case-insensitive RFC 9110 `Bearer` parsing, 64 KiB body cap, 8–1024 byte password bounds, dummy Argon2id check on missing emails to prevent timing enumeration, and sanitized `503` database errors.
- **Resilient optional Redis** — Supports `host:port`, `[::1]:6379`, Unix sockets, and `redis://` / `rediss://` / `unix://` URLs with bounded I/O timeouts, exponential-backoff reconnect, profile caching, revocation denylist, and atomic Lua rate limiting.
- **Full CLI & graceful shutdown** — `serve`, `migrate`, `user create`/`list`/`delete`, shell completion generation (`./api completion bash|zsh|fish|powershell`), and `SIGINT`/`SIGTERM` connection draining.
- **Embedded SQL migrations** — SQLite schema in `migrations/` compiled into the binary with `#embed_dir` and applied once before worker threads start.
- **Composable, low-allocation handler** — Use `api.serve(config)` for one-call startup or instantiate `api.Api.new(config)` / `api.Api.with_handles(...)` with precomputed `HmacSigner`/`HmacVerifier`, `one_to`/`all_to`, and buffer reuse (`json.encode_into`, `Cache.get_into`, `Cache.set_bytes`).

## Project structure

| Path | Responsibility |
| :--- | :--- |
| [`src/main.valk`](src/main.valk) | `build_app()` and commands: `serve`, `migrate`, `user create`, `user list`, `user delete` |
| [`src/config.valk`](src/config.valk) | `Config`, range validation (`validate`, `from`, `from_environment`), rate-limit defaults |
| [`src/store.valk`](src/store.valk) | `open_database`, worker-safe `connect_database`, `default_sqlite_options`, embedded `migrate` |
| [`src/users.valk`](src/users.valk) | `User`, `UserError`, email/password validation, constant-time login guard, CRUD & pagination |
| [`src/cache.valk`](src/cache.valk) | `Cache`: URL/IPv6/Unix parsing, bounded timeouts, backoff reconnect, atomic Lua rate limit, `get_into`/`set_bytes` |
| [`src/api.valk`](src/api.valk) | Composable `Api`, `http.Router`, JWT auth + revocation, `serve`/`stop`, and `valk-metrics` middleware |
| [`migrations/`](migrations/) | SQLite schema, embedded into the binary with `#embed_dir` |

<details>
<summary><strong>Configuration flags, environment variables & composable API</strong></summary>

| CLI flag | Env var | Default | Command |
| :--- | :--- | :--- | :--- |
| `--database`, `-d` | `API_DATABASE` | `app.db` | all commands (global) |
| `--host`, `-H` | `API_HOST` | `127.0.0.1` | `serve` |
| `--port`, `-p` | `API_PORT` | `8080` (`1..65535`) | `serve` |
| `--secret`, `-s` | `API_SECRET` | *(required)* | `serve` |
| `--session-seconds` | `API_SESSION_SECONDS` | `3600` (`1..31536000`) | `serve` |
| `--redis`, `-r` | `API_REDIS` | `""` (disabled) | `serve` |

- **Simple server facade**: `api.serve(config)` (and `api.stop()`) validates config, runs embedded migrations once before starting workers (avoiding concurrent DDL races), publishes settings via a shared lock (no POSIX-unsafe `setenv`), enables graceful `SIGINT`/`SIGTERM` shutdown, and cleans up thread-local handles on exit.
- **Composable handler**: `api.Api.new(config)` or `api.Api.with_handles(config, db, cache)` lets you embed or test routes directly via `app.handle(req)` or `app.dispatch(...)` with precomputed HMAC key schedules and reusable buffers.

</details>

## Development

```sh
make deps        # Fetch package dependencies
make api         # Build ./api binary
make lint        # Lint with --deny-warnings
make test        # Run unit, config, CLI, Api, and HTTP tests
make cache       # Start Redis test container on 127.0.0.1:6399 (then re-run make test)
make cache-down  # Stop and remove Redis test container
make docs        # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
