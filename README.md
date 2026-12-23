# valk-starter-api

A small, production-hardened JSON API in [Valk](https://valk-lang.dev), built out of the packages
rather than as a demo of one of them: a command line, a database with embedded migrations,
sessions with revocation, a resilient Redis cache and rate limiter, time-ordered IDs, and
Prometheus metrics.

| what | package |
| --- | --- |
| commands, options, help, tab completion | [valk-cli](https://github.com/0xlorenz/valk-cli) |
| storage, migrations, query builder, row mapping | [valk-sql](https://github.com/0xlorenz/valk-sql) + [valk-sqlite](https://github.com/0xlorenz/valk-sqlite) |
| session tokens (`HmacSigner` / `HmacVerifier`) | [valk-jwt](https://github.com/0xlorenz/valk-jwt) |
| account and token IDs (UUIDv7) | [valk-uuid](https://github.com/0xlorenz/valk-uuid) |
| cache, revocation denylist, atomic Lua rate limit | [valk-redis](https://github.com/0xlorenz/valk-redis) |
| Prometheus HTTP metrics (`/metrics`) | [valk-metrics](https://github.com/0xlorenz/valk-metrics) |
| HTTP server, router, Argon2id, JSON, signals | the standard library |

Requires Valk 0.10.0 or newer, and SQLite on the system. Redis is optional: without it the API
still works (reading SQLite directly and tracking logged-out tokens in-process), and when Redis is
configured it supports `host:port`, `[::1]:6379`, Unix sockets, and `redis://` / `rediss://` /
`unix://` URLs with bounded I/O timeouts and exponential-backoff reconnection.

## Running it

```sh
vman install                       # fetch the packages
make api                           # build ./api

./api migrate --database app.db
./api user create ada@example.com "a-good-password" --database app.db
./api user list --database app.db --limit 20
./api user delete ada@example.com --database app.db
./api serve --secret "$(head -c 32 /dev/urandom | base64)" --database app.db --redis 127.0.0.1:6379
```

```sh
curl -s localhost:8080/health
curl -s -XPOST localhost:8080/users -d '{"email":"bob@example.com","password":"a-good-password"}'
TOKEN=$(curl -s -XPOST localhost:8080/login -d '{"email":"bob@example.com","password":"a-good-password"}' | jq -r .token)
curl -s localhost:8080/me -H "Authorization: Bearer $TOKEN"
curl -s -XPATCH localhost:8080/me -H "Authorization: Bearer $TOKEN" -d '{"email":"bob2@example.com"}'
curl -s -XPOST localhost:8080/logout -H "Authorization: Bearer $TOKEN"
curl -s -XDELETE localhost:8080/me -H "Authorization: Bearer $TOKEN"
curl -s localhost:8080/metrics
```

`./api completion bash` (or `zsh`, `fish`, `powershell`) prints the shell completion script.
`serve` handles `SIGINT` and `SIGTERM` for graceful shutdown with connection draining.

## HTTP endpoints

| method & path | auth | description |
| --- | --- | --- |
| `GET /health` | none | verifies SQLite (`count_users`) and Redis (`ping`), returning `200` or `503` |
| `POST /users` | none | registers an account (`201`, `400` invalid, `409` taken, `413` too large) |
| `POST /login` | none | signs an HS256 JWT with `sub`, `email`, `jti`, `iat`, `exp` (`200`, `401`, `429`) |
| `POST /logout` | Bearer | revokes the current token's `jti` and clears the cached profile (`204`) |
| `GET /me` | Bearer | returns the authenticated user profile (`200`, `401`, `503`) |
| `PATCH /me` | Bearer | updates email and/or password (optional `current_password`), invalidates cache (`200`) |
| `DELETE /me` | Bearer | deletes the authenticated account, invalidates cache, and revokes token (`204`) |
| `GET /metrics` | none | Prometheus exposition metrics via `valk-metrics` middleware |

Auth responses carry `Cache-Control: no-store`, `Authorization: Bearer` scheme matching is
case-insensitive per RFC 9110, request bodies are capped at 64 KiB, passwords are bounded to
8..1024 bytes before Argon2id, missing-email logins execute a dummy Argon2id check to close the
account-enumeration timing side-channel, and database errors map to `503` without leaking internal
file paths or SQLite details.

## Configuration & environment variables

| CLI flag | env var | default | command |
| --- | --- | --- | --- |
| `--database`, `-d` | `API_DATABASE` | `app.db` | all commands (global) |
| `--host`, `-H` | `API_HOST` | `127.0.0.1` | `serve` |
| `--port`, `-p` | `API_PORT` | `8080` (`1..65535`) | `serve` |
| `--secret`, `-s` | `API_SECRET` | *(required)* | `serve` |
| `--session-seconds` | `API_SESSION_SECONDS` | `3600` (`1..31536000`) | `serve` |
| `--redis`, `-r` | `API_REDIS` | `""` (disabled) | `serve` |

## Simple vs. composable / high-performance APIs

- **Simple server facade:** call `api.serve(config)` (and `api.stop()`). It validates `config`,
  runs embedded migrations once before starting workers (preventing concurrent DDL races),
  publishes settings safely via a shared lock (no POSIX-unsafe `setenv` on active threads),
  enables graceful `SIGINT`/`SIGTERM` shutdown, and cleans up thread-local handles on exit.
- **Composable, non-global handler:** instantiate `api.Api.new(config)` (or
  `api.Api.with_handles(config, db, cache)`) and call `app.handle(req)` or `app.dispatch(...)`.
  Each `Api` instance precomputes HMAC key schedules with `jwt.HmacSigner` / `jwt.HmacVerifier`,
  streams SQLite rows with `one_to`/`all_to`, and reuses an internal `ByteBuffer` with
  `json.encode_into`, `Cache.get_into`, and `Cache.set_bytes` to minimize hot-path allocations.

Full generated API documentation is in [docs/api.md](docs/api.md).

## What is where

| file | what it holds |
| --- | --- |
| `src/main.valk` | `build_app()` and commands: `serve`, `migrate`, `user create`, `user list`, `user delete` |
| `src/config.valk` | `Config`, range validation (`validate`, `from`, `from_environment`), rate-limit defaults |
| `src/store.valk` | `open_database`, worker-safe `connect_database`, `default_sqlite_options`, embedded `migrate` |
| `src/users.valk` | `User`, `UserError`, email/password validation, constant-time login guard, CRUD & pagination |
| `src/cache.valk` | `Cache`: URL/IPv6/Unix parsing, bounded timeouts, backoff reconnect, atomic Lua rate limit, `get_into`/`set_bytes` |
| `src/api.valk` | composable `Api`, `http.Router`, JWT auth + revocation, `serve`/`stop`, and `valk-metrics` middleware |
| `migrations/` | SQLite schema, embedded into the binary with `#embed_dir` |

## Tests

```sh
make lint        # valk build ./src --lint --deny-warnings
make test        # runs unit, config, CLI, composable Api, and HTTP tests
make cache       # starts Redis on 127.0.0.1:6399 for cache, TTL, and rate-limit tests
make test
make cache-down  # stops and removes the test Redis container
```

## License

[MIT](LICENSE).
