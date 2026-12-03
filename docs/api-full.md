
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default TCP connect / handshake timeout for Redis connections, in milliseconds.
+ value CACHE_DEFAULT_CONNECT_TIMEOUT_MS (2000)
// Default socket read and write timeout for Redis commands, in milliseconds.
+ value CACHE_DEFAULT_IO_TIMEOUT_MS (1000)
// Default failed-login attempts allowed per client IP within the rate-limit window.
+ value DEFAULT_LOGIN_IP_RATE_LIMIT (30)
// Default failed-login attempts allowed per email within the rate-limit window.
+ value DEFAULT_LOGIN_RATE_LIMIT (5)
// Default login rate-limit window in seconds.
+ value DEFAULT_LOGIN_RATE_WINDOW_SECONDS (60)
// Maximum allowed email address length in bytes (RFC 5321).
+ value MAX_EMAIL_BYTES (254)
// Maximum number of users returned by a single `list_users` call.
+ value MAX_LIST_LIMIT (1000)
// Maximum allowed password length in bytes before Argon2id hashing/verification (CPU DoS guard).
+ value MAX_PASSWORD_BYTES (1024)
// Maximum accepted JSON request body size in bytes (64 KiB).
+ value MAX_REQUEST_BODY_BYTES (65_536)
// Maximum allowed JWT session lifetime (365 days), preventing timestamp overflow.
+ value MAX_SESSION_SECONDS (31_536_000)
// Minimum allowed password length in bytes.
+ value MIN_PASSWORD_BYTES (8)
// The CLI version reported by `--version`.
+ value VERSION ("0.2.2")
```

### CACHE_DEFAULT_CONNECT_TIMEOUT_MS

Default TCP connect / handshake timeout for Redis connections, in milliseconds.

### CACHE_DEFAULT_IO_TIMEOUT_MS

Default socket read and write timeout for Redis commands, in milliseconds.

### DEFAULT_LOGIN_IP_RATE_LIMIT

Default failed-login attempts allowed per client IP within the rate-limit window.

### DEFAULT_LOGIN_RATE_LIMIT

Default failed-login attempts allowed per email within the rate-limit window.

### DEFAULT_LOGIN_RATE_WINDOW_SECONDS

Default login rate-limit window in seconds.

### MAX_EMAIL_BYTES

Maximum allowed email address length in bytes (RFC 5321).

### MAX_LIST_LIMIT

Maximum number of users returned by a single `list_users` call.

### MAX_PASSWORD_BYTES

Maximum allowed password length in bytes before Argon2id hashing/verification (CPU DoS guard).

### MAX_REQUEST_BODY_BYTES

Maximum accepted JSON request body size in bytes (64 KiB).

### MAX_SESSION_SECONDS

Maximum allowed JWT session lifetime (365 days), preventing timestamp overflow.

### MIN_PASSWORD_BYTES

Minimum allowed password length in bytes.

### VERSION

The CLI version reported by `--version`.

## Functions for 'main'

```js
// Builds the CLI application with `serve`, `migrate`, `user`, `help`, and `completion` commands.
+ fn build_app() App
// Closes any lazily opened database and cache handles held by the calling thread.
+ fn close_thread_resources() void
// Opens a SQLite connection without running migrations.
+ fn connect_database(path: String, options: ?OpenOptions (null)) Db !Error
// Returns how many users there are.
+ fn count_users(db: Db) uint !UserError
// Creates a user, and returns it.
+ fn create_user(db: Db, email: String, password: String) User !UserError
// Returns production-ready SQLite open options: WAL journal mode, `NORMAL` synchronous durability, foreign keys enabled, and a 5-second busy timeout.
+ fn default_sqlite_options() OpenOptions
// Deletes the user with this id and returns whether a row was removed.
+ fn delete_user(db: Db, id: String) bool !UserError
// Deletes the user with this email and returns whether a row was removed.
+ fn delete_user_by_email(db: Db, email: String) bool !UserError
// Returns the user with this id, or null.
+ fn find_user(db: Db, id: String) ?User !UserError
// Returns the user with this email (trimmed and lowercased), or null.
+ fn find_user_by_email(db: Db, email: String) ?User !UserError
// Answers one request using the calling thread's lazily initialized `Api` handle.
+ fn handle(req: Request) Response
// Returns the users, newest first, bounded by `MAX_LIST_LIMIT`.
+ fn list_users(db: Db, limit: uint (50), offset: uint (0), before_id: String ("")) Array[User] !UserError
// Runs the migrations that have not run yet, and returns their names.
+ fn migrate(db: Db) Array[String] !Error
// Trims, lowercases, and validates an email address (RFC 5321 length and structure bounds).
+ fn normalize_email(raw: String) String !UserError
// Opens the database and, when `auto_migrate` is true (the default), makes sure it has the tables this program needs.
+ fn open_database(path: String, auto_migrate: bool (true), options: ?OpenOptions (null)) Db !Error
// Parses an RFC 9110 `Authorization: Bearer <token>` header value (case-insensitive scheme).
+ fn parse_bearer_token(header_value: String) String
// Serves the API until it is asked to stop (via `stop()` or `SIGINT`/`SIGTERM`).
+ fn serve(config: Config, stop_on_signal: bool (true)) void !http:HttpError
// Returns the user with this email and password, or throws.
+ fn sign_in(db: Db, email: String, password: String) User !UserError
// Asks a server started by `serve` on this thread to stop, waits for it, and closes this thread's database and cache handles.
+ fn stop(timeout_ms: uint (2000)) void
// Updates a user's email and/or password and returns the updated `User`.
+ fn update_user(db: Db, id: String, email: ?String (null), password: ?String (null), current_password: ?String (null)) User !UserError
// Validates password length bounds before Argon2id hashing or verification.
+ fn validate_password(password: String) void !UserError
```

### build_app

Builds the CLI application with `serve`, `migrate`, `user`, `help`, and `completion` commands.

### close_thread_resources

Closes any lazily opened database and cache handles held by the calling thread.

### connect_database

Opens a SQLite connection without running migrations.

Worker threads use this after the main thread has migrated the schema once at startup,
avoiding concurrent `schema_migrations` DDL races.

### count_users

Returns how many users there are.

### create_user

Creates a user, and returns it.

The password is hashed with Argon2id; what goes in the database can never be read back.

### default_sqlite_options

Returns production-ready SQLite open options: WAL journal mode, `NORMAL` synchronous
durability, foreign keys enabled, and a 5-second busy timeout.

### delete_user

Deletes the user with this id and returns whether a row was removed.

### delete_user_by_email

Deletes the user with this email and returns whether a row was removed.

### find_user

Returns the user with this id, or null.

### find_user_by_email

Returns the user with this email (trimmed and lowercased), or null.

### handle

Answers one request using the calling thread's lazily initialized `Api` handle.

### list_users

Returns the users, newest first, bounded by `MAX_LIST_LIMIT`.

Supports both offset pagination (`offset`) and UUIDv7 keyset cursor pagination (`before_id`).

### migrate

Runs the migrations that have not run yet, and returns their names.

### normalize_email

Trims, lowercases, and validates an email address (RFC 5321 length and structure bounds).

### open_database

Opens the database and, when `auto_migrate` is true (the default), makes sure it has the
tables this program needs.

The migrations are embedded, so the program carries its own schema and needs no files where
it runs.

### parse_bearer_token

Parses an RFC 9110 `Authorization: Bearer <token>` header value (case-insensitive scheme).

### serve

Serves the API until it is asked to stop (via `stop()` or `SIGINT`/`SIGTERM`).

Validates `config`, runs pending database migrations once on the calling thread, shares
settings safely with worker threads, and closes thread-local resources on shutdown.

### sign_in

Returns the user with this email and password, or throws.

Runs a dummy Argon2id verification when no account matches `email`, closing the timing
side-channel that would otherwise distinguish registered from unregistered addresses.

### stop

Asks a server started by `serve` on this thread to stop, waits for it, and closes this
thread's database and cache handles.

### update_user

Updates a user's email and/or password and returns the updated `User`.

When `current_password` is provided, it is verified against the stored hash before applying
any changes.

### validate_password

Validates password length bounds before Argon2id hashing or verification.

## Classes for 'main'

```js
// An instantiable, self-contained API handler with no global or environment-variable state.
+ class Api {
    // Releases the database and cache handles if this `Api` owns them.
    + fn close() void
    // Directly dispatches a synthetic request without a socket or `http.Server`, useful for unit tests, embedding, and microbenchmarks.
    + fn dispatch(method: String, path: String, body: String (""), headers: ?Headers (null), peer_ip: String ("")) Response
    // Handles an `http.Request` using this instance's database, cache, and JWT keys.
    + fn handle(req: Request) Response
    // Creates a new `Api` instance from a validated `Config`, opening its database and optional Redis cache.
    + static fn new(config: Config, auto_migrate: bool (true), db_options: ?OpenOptions (null)) Api !ApiError
    // Creates an `Api` instance backed by caller-provided `db` and `cache` handles.
    + static fn with_handles(config: Config, db: Db, cache: Cache, owns_handles: bool (false)) Api !ApiError
}
```

### Api

An instantiable, self-contained API handler with no global or environment-variable state.

Owns (or borrows) its SQLite database handle, optional Redis cache, precomputed HMAC JWT
signer/verifier, and reusable scratch buffer for high-throughput, low-allocation request
handling. Use `Api.new(config)` for embedding, direct in-process testing, or benchmarking;
use `serve(config)` for the ready-to-run multi-threaded HTTP server.

#### close

Releases the database and cache handles if this `Api` owns them.

#### dispatch

Directly dispatches a synthetic request without a socket or `http.Server`, useful for
unit tests, embedding, and microbenchmarks.

#### handle

Handles an `http.Request` using this instance's database, cache, and JWT keys.

#### new

Creates a new `Api` instance from a validated `Config`, opening its database and
optional Redis cache.

#### with_handles

Creates an `Api` instance backed by caller-provided `db` and `cache` handles.

When `owns_handles` is `false` (the default), `close()` leaves the caller's handles open.

```js
// Thrown when constructing an `Api` instance fails.
+ union ApiError {
    config(Error) $auto
    database(Error) $auto
    jwt(Error) $auto

    + get message: String
    + fn to_string() String
}
```

### ApiError

Thrown when constructing an `Api` instance fails.

```js
// A place to keep answers that are asked for again and again.
+ class Cache {
    // Whether there is a live redis connection behind this cache.
    ~ enabled: bool

    // Closes the connection, if there is one, and disables automatic reconnection.
    + fn close() void
    // Returns whether the cache is configured with a Redis address.
    + get configured: bool
    // Returns whether `key` exists in Redis, or `false` when the cache is unavailable.
    + fn exists(key: String) bool
    // Forgets `key`.
    + fn forget(key: String) void
    // Returns what was kept under `key`, or null.
    + fn get(key: String) ?String
    // High-performance buffer-reusing `GET`: appends the cached bytes for `key` directly into `out` without allocating an intermediate `String` or `redis.Value`. Returns `true` on a cache hit and `false` on a miss or when the cache is unavailable.
    + fn get_into(key: local &[u8], out: ByteBuffer) bool
    // Returns whether `key` has already reached or exceeded `limit` without incrementing it.
    + fn is_over_limit(key: String, limit: uint) bool
    // Returns the current counter value for `key` without incrementing it, or `0` when absent or when the cache is unavailable.
    + fn limit_count(key: String) uint
    // Opens a cache. `address` may be `host:port`, `[ipv6]:port`, a Unix socket path, a `redis://` / `rediss://` / `unix://` URL, or `""` for a cache that does nothing.
    + static fn open(address: String, timeout_ms: uint (CACHE_DEFAULT_CONNECT_TIMEOUT_MS), io_timeout_ms: uint (CACHE_DEFAULT_IO_TIMEOUT_MS)) Cache
    // Atomically increments the counter for `key` with a guaranteed TTL of `seconds` and returns whether the new count exceeds `limit`.
    + fn over_limit(key: String, limit: uint, seconds: uint) bool
    // Parses a Redis address (`host:port`, `[::1]:6379`, `/path/to/redis.sock`, or a `redis://`, `rediss://`, `unix://` URL) into a `redis.Config` with safe default timeouts.
    + static fn parse_config(address: String, timeout_ms: uint (CACHE_DEFAULT_CONNECT_TIMEOUT_MS), io_timeout_ms: uint (CACHE_DEFAULT_IO_TIMEOUT_MS)) Config !Error
    // Checks whether the backing Redis connection is alive, reconnecting if the backoff window has elapsed, and updates `enabled` accordingly.
    + fn ping() bool
    // Keeps `value` under `key` for `seconds`.
    + fn set(key: String, value: String, seconds: uint (60)) void
    // High-performance zero-copy `SET` taking byte slices directly.
    + fn set_bytes(key: local &[u8], value: local &[u8], seconds: uint (60)) void
    // Returns the remaining TTL in seconds for `key`, `-1` when it has no expiry, or `-2` when the key does not exist or the cache is unavailable.
    + fn ttl(key: String) int
}
```

### Cache

A place to keep answers that are asked for again and again.

Redis is optional here: a program that is given no redis keeps working, it just asks the
database every time. That is what `enabled` is for.

Connections use bounded connect/read/write timeouts so a stalled Redis never hangs worker
threads, and a dropped connection closes cleanly and reconnects with exponential backoff.

#### enabled

Whether there is a live redis connection behind this cache.

#### close

Closes the connection, if there is one, and disables automatic reconnection.

#### configured

Returns whether the cache is configured with a Redis address.

#### exists

Returns whether `key` exists in Redis, or `false` when the cache is unavailable.

#### forget

Forgets `key`.

#### get

Returns what was kept under `key`, or null.

#### get_into

High-performance buffer-reusing `GET`: appends the cached bytes for `key` directly into
`out` without allocating an intermediate `String` or `redis.Value`. Returns `true` on a
cache hit and `false` on a miss or when the cache is unavailable.

#### is_over_limit

Returns whether `key` has already reached or exceeded `limit` without incrementing it.

#### limit_count

Returns the current counter value for `key` without incrementing it, or `0` when absent
or when the cache is unavailable.

#### open

Opens a cache. `address` may be `host:port`, `[ipv6]:port`, a Unix socket path, a
`redis://` / `rediss://` / `unix://` URL, or `""` for a cache that does nothing.

A cache that cannot be reached at startup stays disabled (`enabled == false`) and retries
lazily with exponential backoff once the server comes back.

#### over_limit

Atomically increments the counter for `key` with a guaranteed TTL of `seconds` and
returns whether the new count exceeds `limit`.

Uses an atomic Lua script so `INCR` and `EXPIRE` can never split across a dropped
connection and permanently lock out a key. Without Redis, never limits.

#### parse_config

Parses a Redis address (`host:port`, `[::1]:6379`, `/path/to/redis.sock`, or a
`redis://`, `rediss://`, `unix://` URL) into a `redis.Config` with safe default timeouts.

#### ping

Checks whether the backing Redis connection is alive, reconnecting if the backoff window
has elapsed, and updates `enabled` accordingly.

#### set

Keeps `value` under `key` for `seconds`.

#### set_bytes

High-performance zero-copy `SET` taking byte slices directly.

#### ttl

Returns the remaining TTL in seconds for `key`, `-1` when it has no expiry, or `-2`
when the key does not exist or the cache is unavailable.

```js
// Everything the program needs to run.
+ class Config {
    // Where the database file lives.
    + database: String
    // The host the server listens on.
    + host: String
    // Maximum failed login attempts allowed per client IP per window (0 disables per-IP limit).
    + login_ip_rate_limit: uint
    // Maximum failed login attempts allowed per email per window (0 disables per-email limit).
    + login_rate_limit: uint
    // Length of the login rate-limit window in seconds.
    + login_rate_window_seconds: uint
    // The port the server listens on.
    + port: u16
    // Redis address (`host:port`, `[::1]:6379`, `/path/to/sock`) or URL (`redis://`, `rediss://`, `unix://`), or `""` for none.
    + redis: String
    // The secret that signs and verifies session tokens.
    + secret: String
    // How long a session token is valid, in seconds.
    + session_seconds: uint

    // Returns an independent copy of this config.
    + fn clone() Config
    // Reads and validates the settings from what was typed, falling back to the environment.
    + static fn from(ctx: Context) Config !Error
    // Reads the settings from environment variables, falling back to safe defaults for missing or out-of-range values.
    + static fn from_environment() Config
    // Writes the settings into process environment variables.
    + fn publish() void
    // Validates all fields and range bounds, throwing `cli.Error` when invalid.
    + fn validate(command_path: String ("serve")) void !Error
}
```

### Config

Everything the program needs to run.

Pass a `Config` to `Api.new(config)` for an isolated, non-global handler instance, or to
`serve(config)` to start the multi-threaded HTTP server (which shares the validated config
safely across worker threads without mutating process-wide environment variables).

#### database

Where the database file lives.

#### host

The host the server listens on.

#### login_ip_rate_limit

Maximum failed login attempts allowed per client IP per window (0 disables per-IP limit).

#### login_rate_limit

Maximum failed login attempts allowed per email per window (0 disables per-email limit).

#### login_rate_window_seconds

Length of the login rate-limit window in seconds.

#### port

The port the server listens on.

#### redis

Redis address (`host:port`, `[::1]:6379`, `/path/to/sock`) or URL (`redis://`,
`rediss://`, `unix://`), or `""` for none.

#### secret

The secret that signs and verifies session tokens.

#### session_seconds

How long a session token is valid, in seconds.

#### clone

Returns an independent copy of this config.

#### from

Reads and validates the settings from what was typed, falling back to the environment.

#### from_environment

Reads the settings from environment variables, falling back to safe defaults for missing
or out-of-range values.

#### publish

Writes the settings into process environment variables.

Prefer `serve(config)` or `Api.new(config)` over calling `publish()` once background
threads are running, as mutating environment variables is not thread-safe on POSIX.

#### validate

Validates all fields and range bounds, throwing `cli.Error` when invalid.

```js
// A person who can log in.
+ class User {
    // When the account was made.
    + created_at: String
    // What they log in with.
    + email: String
    // The id, a version 7 uuid: time ordered, so rows land next to each other in the index.
    + id: Uuid
}
```

### User

A person who can log in.

#### created_at

When the account was made.

#### email

What they log in with.

#### id

The id, a version 7 uuid: time ordered, so rows land next to each other in the index.

```js
// Thrown by the things a user can do.
+ union UserError {
    taken(String)
    unknown(String)
    password(String)
    database(String)

    + get message: String
    + fn to_string() String
}
```

### UserError

Thrown by the things a user can do.
