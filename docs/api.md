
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
