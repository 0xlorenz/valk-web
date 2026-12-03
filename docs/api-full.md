
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default maximum number of cookies parsed from a single `Cookie` request header.
+ value DEFAULT_MAX_COOKIES (128)
// Default maximum number of keys tracked simultaneously by a `RateLimiter`.
+ value DEFAULT_MAX_RATE_LIMIT_ENTRIES (100000)
// Default maximum number of sessions stored in a `MemorySessionStore`.
+ value DEFAULT_MAX_SESSIONS (100000)
type DirectMiddleware (atomic fn(&RequestView, ResponseWriter, atomic fn(&RequestView, ResponseWriter)())())
type Handler (atomic fn(Request)(Response))
// Maximum browser cookie size per RFC 6265 (4096 bytes).
+ value MAX_SESSION_COOKIE_BYTES (4096)
type Middleware (atomic fn(Request, atomic fn(Request)(Response))(Response))
```

### DEFAULT_MAX_COOKIES

Default maximum number of cookies parsed from a single `Cookie` request header.

### DEFAULT_MAX_RATE_LIMIT_ENTRIES

Default maximum number of keys tracked simultaneously by a `RateLimiter`.

### DEFAULT_MAX_SESSIONS

Default maximum number of sessions stored in a `MemorySessionStore`.

### MAX_SESSION_COOKIE_BYTES

Maximum browser cookie size per RFC 6265 (4096 bytes).

## Enums for 'main'

```js
// Rate-limiting algorithm used by `RateLimiter`.
+ enum RateLimitStrategy { fixed_window, sliding_window }
```

### RateLimitStrategy

Rate-limiting algorithm used by `RateLimiter`.

## Functions for 'main'

```js
// Wraps `handler` with a single `middleware`, returning a new `Handler`.
+ fn apply(middleware: atomic fn(Request, atomic fn(Request)(Response))(Response), handler: atomic fn(Request)(Response)) atomic fn(Request)(Response)
// Applies `Cache-Control: <value>` onto `headers` when no `Cache-Control` header is already set.
+ fn apply_cache_control(headers: Headers, value: String) void
// Applies CORS headers (and `Vary: Origin`) to `headers` for a non-preflight response, useful inside zero-copy `http.DirectHandler` endpoints.
+ fn apply_cors_headers(origin: local &[u8], headers: Headers, options: ?CorsOptions (null)) void
// Wraps a zero-copy `valk.http.DirectHandler` with a single `DirectMiddleware`.
+ fn apply_direct(middleware: atomic fn(&RequestView, ResponseWriter, atomic fn(&RequestView, ResponseWriter)())(), handler: atomic fn(&RequestView, ResponseWriter)()) atomic fn(&RequestView, ResponseWriter)()
// Applies `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (and `Retry-After` when blocked) onto `headers` without overwriting headers already set by a handler.
+ fn apply_rate_limit_headers(headers: Headers, result: RateLimitResult) void
// Applies configured security headers onto `headers` without overwriting existing headers.
+ fn apply_security_headers(headers: Headers, options: ?SecurityHeaders (null)) void
// Zero-copy `DirectMiddleware` HTTP Basic authentication for `http.DirectHandler`.
+ fn basic_auth_direct_middleware(options: BasicAuthOptions) atomic fn(&RequestView, ResponseWriter, atomic fn(&RequestView, ResponseWriter)())()
// Creates an HTTP Basic authentication middleware using constant-time credential comparison and emitting `401 Unauthorized` with a `WWW-Authenticate: Basic realm="..."` header.
+ fn basic_auth_middleware(options: BasicAuthOptions) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Returns the authenticated HTTP Basic username attached to `req` by `basic_auth_middleware`, or `null` if unauthenticated or middleware is not active.
+ fn basic_auth_user(req: Request) ?String
// Zero-copy `DirectMiddleware` Bearer token authentication for `http.DirectHandler`.
+ fn bearer_auth_direct_middleware(options: BearerAuthOptions) atomic fn(&RequestView, ResponseWriter, atomic fn(&RequestView, ResponseWriter)())()
// Creates a Bearer token authentication middleware checking `Authorization: Bearer <token>` via `options.verify_fn` and responding with `401 Unauthorized` + `WWW-Authenticate: Bearer`.
+ fn bearer_auth_middleware(options: BearerAuthOptions) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Extracts the Bearer token from `Authorization: Bearer <token>` on `req`, or `null` when absent.
+ fn bearer_token(req: Request) ?String
// Zero-copy extraction of the Bearer token from `Authorization: Bearer <token>` on `&http.RequestView`.
+ fn bearer_token_view(req: &RequestView) ?local &[u8]
// Creates a middleware that sets `Cache-Control: <value>` on responses that do not already define their own `Cache-Control` header.
+ fn cache_control_middleware(value: String) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Wraps `handler` in `middlewares`, with the first middleware running outermost.
+ fn chain(handler: atomic fn(Request)(Response), middlewares: Array[atomic fn(Request, atomic fn(Request)(Response))(Response)]) atomic fn(Request)(Response)
// Wraps a zero-copy `valk.http.DirectHandler` in `middlewares`, with the first middleware running outermost.
+ fn chain_direct(handler: atomic fn(&RequestView, ResponseWriter)(), middlewares: Array[atomic fn(&RequestView, ResponseWriter, atomic fn(&RequestView, ResponseWriter)())()]) atomic fn(&RequestView, ResponseWriter)()
// Expires cookie `name` on `res` using the path, domain, and flags from `options`.
+ fn clear_cookie(res: Response, name: String, options: ?CookieOptions (null)) void
// Appends an expired `Set-Cookie` header to `headers` (useful with `http.DirectHandler`).
+ fn clear_cookie_header(headers: Headers, name: String, options: ?CookieOptions (null)) void
// Extracts the client IP address from `req` using `options` (defaults to `req.peer_address.ip()`).
+ fn client_ip(req: Request, options: ?ClientIpOptions (null)) String
// Extracts the client IP address from a zero-copy `http.RequestView` using `options`.
+ fn client_ip_view(req: &RequestView, options: ?ClientIpOptions (null)) String
// Creates a CORS middleware supporting exact origin lists, `"*"`, custom origin predicates, credentialed requests, spec-compliant `Vary: Origin` (including on requests without an `Origin` header when origin matching is dynamic), and automatic `OPTIONS` preflight responses.
+ fn cors_middleware(options: ?CorsOptions (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Zero-copy `DirectMiddleware` that answers CORS `OPTIONS` preflight requests directly without allocating an `http.Request`, delegating all non-preflight requests to `next`.
+ fn cors_preflight_direct_middleware(options: ?CorsOptions (null)) atomic fn(&RequestView, ResponseWriter, atomic fn(&RequestView, ResponseWriter)())()
// Zero-copy `DirectMiddleware` version of `cross_origin_protection_middleware` for `http.DirectHandler`.
+ fn cross_origin_direct_middleware(options: ?CrossOriginOptions (null)) atomic fn(&RequestView, ResponseWriter, atomic fn(&RequestView, ResponseWriter)())()
// Creates a cookie-less Fetch Metadata (`Sec-Fetch-Site` / `Origin`) CSRF protection middleware.
+ fn cross_origin_protection_middleware(options: ?CrossOriginOptions (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Returns an HTML hidden input element carrying the request's CSRF token: `<input type="hidden" name="_csrf" value="...">`.
+ fn csrf_hidden_input(req: Request) String
// Writes the HTML hidden input element carrying the request's CSRF token directly to `out`, returning the number of bytes written (0 when `csrf_middleware` is not active for `req`).
+ fn csrf_hidden_input_into(req: Request, out: Writer) uint !io:IoError
// Creates a signed double-submit cookie CSRF protection middleware.
+ fn csrf_middleware(options: ?CsrfOptions (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Returns the CSRF token associated with `req` by `csrf_middleware`, or `null` if `csrf_middleware` is not active for this request (or the request was exempt).
+ fn csrf_token(req: Request) ?String
// Decrypts and verifies a token produced by `encrypt_cookie`.
+ fn decrypt_cookie(token: local &[u8], key: local &[u8], aad: local &[u8] ("")) String !CookieError
// Decrypts a token produced by `encrypt_cookie` against a list of candidate `keys` (for zero-downtime key rotation), trying each non-empty key in order.
+ fn decrypt_cookie_any(token: local &[u8], keys: Array[String], aad: local &[u8] ("")) String !CookieError
// Iterates over cookies in `header` without allocating Strings or a Map.
+ fn each_cookie(header: local &[u8], callback: fn(local &[u8], local &[u8])(bool), max_cookies: uint (DEFAULT_MAX_COOKIES)) void
// Encrypts and authenticates `value` with AES-256-GCM using a key derived from `key` and a fresh random 12-byte nonce, returning a cookie-safe base64url token.
+ fn encrypt_cookie(value: local &[u8], key: local &[u8], aad: local &[u8] ("")) String !CookieError
// Finds the first cookie named `name` inside a raw `Cookie` header without allocating.
+ fn find_cookie_view(header: local &[u8], name: local &[u8], max_cookies: uint (DEFAULT_MAX_COOKIES)) ?local &[u8]
// Formats a `Set-Cookie` header value for `name` and `value` with `options`.
+ fn format_set_cookie(name: String, value: String, options: ?CookieOptions (null)) String
// Writes a formatted `Set-Cookie` header value for `name` and `value` directly to `out`, returning the bytes written (0 when `name` or `value` is invalid).
+ fn format_set_cookie_into(name: local &[u8], value: local &[u8], out: Writer, options: ?CookieOptions (null)) uint !io:IoError
// Reads and decrypts encrypted cookie `name` (with `name` as AAD) from `req`.
+ fn get_encrypted_cookie(req: Request, name: String, key: local &[u8]) String !CookieError
// Reads and decrypts encrypted cookie `name` (with `name` as AAD) from a zero-copy `http.RequestView`.
+ fn get_encrypted_cookie_view(req: &RequestView, name: local &[u8], key: local &[u8]) String !CookieError
// Reads and verifies signed cookie `name` from `req` (with optional `aad`).
+ fn get_signed_cookie(req: Request, name: String, secret: local &[u8], aad: local &[u8] ("")) String !CookieError
// Reads and verifies signed cookie `name` from a zero-copy `http.RequestView` (with optional `aad`).
+ fn get_signed_cookie_view(req: &RequestView, name: local &[u8], secret: local &[u8], aad: local &[u8] ("")) String !CookieError
// Escapes HTML special characters (`&`, `"`, `'`, `<`, `>`) for safe embedding in HTML text and quoted attribute values.
+ fn html_escape(text: local &[u8]) String
// Writes `text` with HTML special characters (`&`, `"`, `'`, `<`, `>`) escaped to `out`, returning the number of bytes written.
+ fn html_escape_into(text: local &[u8], out: Writer) uint !io:IoError
// Returns whether `target` is a safe relative same-origin redirect path.
+ fn is_safe_redirect(target: local &[u8]) bool
// Creates a structured access logging middleware recording method, path, status, latency, client IP, request ID, and response size.
+ fn logger_middleware(options: ?LoggerOptions (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Creates a middleware that sets `Cache-Control: no-store` on responses (unless overridden by a route), preventing browsers and shared proxies from caching authenticated or sensitive data.
+ fn no_store_middleware() atomic fn(Request, atomic fn(Request)(Response))(Response)
// Parses an HTTP `Authorization: Basic <base64>` header value into `BasicCredentials`, returning `null` if the header is missing, uses another scheme, or is malformed.
+ fn parse_basic_auth(header: local &[u8]) ?BasicCredentials
// Parses a `Cookie` request header string into a `Map[String]` of cookie names to values.
+ fn parse_cookies(header: String, max_cookies: uint (DEFAULT_MAX_COOKIES)) Map[String]
// Zero-copy `DirectMiddleware` rate limiter backed by `limiter` (`RateLimiter` or any `RateLimitStore`) for use with `http.DirectHandler`.
+ fn rate_limit_direct_middleware(limiter: $L, options: ?RateLimitOptions (null)) atomic fn(&RequestView, ResponseWriter, atomic fn(&RequestView, ResponseWriter)())()
// Creates a thread-safe in-memory rate limiter middleware.
+ fn rate_limit_middleware(options: ?RateLimitOptions (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Creates a rate-limiting middleware backed by an existing `RateLimiter` or custom `RateLimitStore` (for example shared across routes or backed by Redis).
+ fn rate_limit_middleware_with(limiter: $L, options: ?RateLimitOptions (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Returns the request ID attached to `req` by `request_id_middleware`, or `null` when absent.
+ fn request_id(req: Request) ?String
// Creates a middleware that assigns a unique request ID to each request (propagating a safe incoming header when `trust_incoming` is true), exposes it via `request_id(req)`, and echoes it on the response header.
+ fn request_id_middleware(options: ?RequestIdOptions (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Generates a fresh CSRF token for `req` and schedules `csrf_middleware` to set the updated signed CSRF cookie on the response.
+ fn rotate_csrf_token(req: Request) ?String
// Creates a middleware that sets standard HTTP security headers on every response.
+ fn security_headers_middleware(options: ?SecurityHeaders (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Returns the active `Session` attached to `req` by `session_middleware`, or `null` if `session_middleware` is not active for this request.
+ fn session(req: Request) ?Session
// Creates a middleware that loads, exposes (via `session(req)`), and persists sessions using `store`.
+ fn session_middleware(store: $S, options: ?SessionOptions (null)) atomic fn(Request, atomic fn(Request)(Response))(Response)
// Attaches a `Set-Cookie` header to `res`.
+ fn set_cookie(res: Response, name: String, value: String, options: ?CookieOptions (null)) void
// Appends a `Set-Cookie` header to `headers` (useful with `http.DirectHandler`).
+ fn set_cookie_header(headers: Headers, name: String, value: String, options: ?CookieOptions (null)) void
// Encrypts `value` with `key` (binding `name` as AAD) and attaches it to `res`.
+ fn set_encrypted_cookie(res: Response, name: String, value: local &[u8], key: local &[u8], options: ?CookieOptions (null)) void !CookieError
// Signs `value` with `secret` (and optional `aad`) and attaches it as cookie `name` on `res`.
+ fn set_signed_cookie(res: Response, name: String, value: local &[u8], secret: local &[u8], options: ?CookieOptions (null), aad: local &[u8] ("")) void !CookieError
// Signs `value` with HMAC-SHA256 using `secret`, returning a cookie-safe base64url token of the form `<payload>.<signature>`.
+ fn sign_cookie(value: local &[u8], secret: local &[u8], aad: local &[u8] ("")) String !CookieError
// Verifies a token produced by `sign_cookie` using constant-time HMAC-SHA256 comparison and returns the original value.
+ fn verify_cookie(signed: local &[u8], secret: local &[u8], aad: local &[u8] ("")) String !CookieError
// Verifies a signed cookie against a list of candidate `secrets` (for zero-downtime key rotation), trying each non-empty secret in order.
+ fn verify_cookie_any(signed: local &[u8], secrets: Array[String], aad: local &[u8] ("")) String !CookieError
```

### apply

Wraps `handler` with a single `middleware`, returning a new `Handler`.

Useful for applying middleware to individual `valk.http.Router` routes.

### apply_cache_control

Applies `Cache-Control: <value>` onto `headers` when no `Cache-Control` header is already set.

### apply_cors_headers

Applies CORS headers (and `Vary: Origin`) to `headers` for a non-preflight response,
useful inside zero-copy `http.DirectHandler` endpoints.

### apply_direct

Wraps a zero-copy `valk.http.DirectHandler` with a single `DirectMiddleware`.

### apply_rate_limit_headers

Applies `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (and `Retry-After`
when blocked) onto `headers` without overwriting headers already set by a handler.

### apply_security_headers

Applies configured security headers onto `headers` without overwriting existing headers.

Useful inside zero-copy `http.DirectHandler` endpoints.

### basic_auth_direct_middleware

Zero-copy `DirectMiddleware` HTTP Basic authentication for `http.DirectHandler`.

### basic_auth_middleware

Creates an HTTP Basic authentication middleware using constant-time credential comparison
and emitting `401 Unauthorized` with a `WWW-Authenticate: Basic realm="..."` header.

### basic_auth_user

Returns the authenticated HTTP Basic username attached to `req` by `basic_auth_middleware`,
or `null` if unauthenticated or middleware is not active.

### bearer_auth_direct_middleware

Zero-copy `DirectMiddleware` Bearer token authentication for `http.DirectHandler`.

### bearer_auth_middleware

Creates a Bearer token authentication middleware checking `Authorization: Bearer <token>`
via `options.verify_fn` and responding with `401 Unauthorized` + `WWW-Authenticate: Bearer`.

### bearer_token

Extracts the Bearer token from `Authorization: Bearer <token>` on `req`, or `null` when absent.

### bearer_token_view

Zero-copy extraction of the Bearer token from `Authorization: Bearer <token>` on `&http.RequestView`.

### cache_control_middleware

Creates a middleware that sets `Cache-Control: <value>` on responses that do not already
define their own `Cache-Control` header.

### chain

Wraps `handler` in `middlewares`, with the first middleware running outermost.

### chain_direct

Wraps a zero-copy `valk.http.DirectHandler` in `middlewares`, with the first middleware running outermost.

### clear_cookie

Expires cookie `name` on `res` using the path, domain, and flags from `options`.

### clear_cookie_header

Appends an expired `Set-Cookie` header to `headers` (useful with `http.DirectHandler`).

### client_ip

Extracts the client IP address from `req` using `options` (defaults to `req.peer_address.ip()`).

When `trust_proxy` is true, checks `client_ip_header` first (if configured), then selects
the `trusted_hops`-th address from the right across all `X-Forwarded-For` headers, falling
back to `req.peer_address.ip()`.

### client_ip_view

Extracts the client IP address from a zero-copy `http.RequestView` using `options`.

### cors_middleware

Creates a CORS middleware supporting exact origin lists, `"*"`, custom origin predicates,
credentialed requests, spec-compliant `Vary: Origin` (including on requests without an
`Origin` header when origin matching is dynamic), and automatic `OPTIONS` preflight responses.

### cors_preflight_direct_middleware

Zero-copy `DirectMiddleware` that answers CORS `OPTIONS` preflight requests directly
without allocating an `http.Request`, delegating all non-preflight requests to `next`.

Pair with `apply_cors_headers(req.header_view("origin") !? "", headers, opts)` inside
the inner `http.DirectHandler` when sending non-preflight responses.

### cross_origin_direct_middleware

Zero-copy `DirectMiddleware` version of `cross_origin_protection_middleware` for `http.DirectHandler`.

### cross_origin_protection_middleware

Creates a cookie-less Fetch Metadata (`Sec-Fetch-Site` / `Origin`) CSRF protection middleware.

Safe methods (`GET`, `HEAD`, `OPTIONS`, `TRACE`) are always allowed. Unsafe methods are
checked via `Sec-Fetch-Site` (`same-origin` or `none` allowed; `cross-site` and optionally
`same-site` blocked unless `Origin` is in `allowed_origins`), falling back to `Origin` vs
`Host` comparison when `Sec-Fetch-Site` is absent.

### csrf_hidden_input

Returns an HTML hidden input element carrying the request's CSRF token:
`<input type="hidden" name="_csrf" value="...">`.

Returns an empty string when `csrf_middleware` is not active for `req`.

### csrf_hidden_input_into

Writes the HTML hidden input element carrying the request's CSRF token directly to `out`,
returning the number of bytes written (0 when `csrf_middleware` is not active for `req`).

### csrf_middleware

Creates a signed double-submit cookie CSRF protection middleware.

Safe methods (`GET`, `HEAD`, `OPTIONS`, `TRACE`) pass through and ensure a signed CSRF
token cookie is set on the response. Unsafe methods (`POST`, `PUT`, `PATCH`, `DELETE`,
etc.) must submit the matching token in one of `header_names` (`X-CSRF-Token` /
`X-XSRF-Token`) or the form field `field_name` (`_csrf`), verified in constant time,
or receive `403 Forbidden`.

### csrf_token

Returns the CSRF token associated with `req` by `csrf_middleware`, or `null` if
`csrf_middleware` is not active for this request (or the request was exempt).

### decrypt_cookie

Decrypts and verifies a token produced by `encrypt_cookie`.

Throws `key` when `key` is empty, `invalid` when the token is not valid base64url,
and `decrypt` when the authentication tag, key, or `aad` does not match.

### decrypt_cookie_any

Decrypts a token produced by `encrypt_cookie` against a list of candidate `keys`
(for zero-downtime key rotation), trying each non-empty key in order.

### each_cookie

Iterates over cookies in `header` without allocating Strings or a Map.

Stops early when `callback` returns `false` or after `max_cookies` entries (`0` for unlimited).

### encrypt_cookie

Encrypts and authenticates `value` with AES-256-GCM using a key derived from `key` and
a fresh random 12-byte nonce, returning a cookie-safe base64url token.

Optional `aad` binds additional authenticated data (such as a cookie name) to the
ciphertext; the exact same `aad` must be passed to `decrypt_cookie`.
Throws `key` when `key` is empty.

### find_cookie_view

Finds the first cookie named `name` inside a raw `Cookie` header without allocating.

Respects `max_cookies` (`0` for unlimited) and strips surrounding double quotes from the value.

### format_set_cookie

Formats a `Set-Cookie` header value for `name` and `value` with `options`.

### format_set_cookie_into

Writes a formatted `Set-Cookie` header value for `name` and `value` directly to `out`,
returning the bytes written (0 when `name` or `value` is invalid).

### get_encrypted_cookie

Reads and decrypts encrypted cookie `name` (with `name` as AAD) from `req`.

### get_encrypted_cookie_view

Reads and decrypts encrypted cookie `name` (with `name` as AAD) from a zero-copy `http.RequestView`.

### get_signed_cookie

Reads and verifies signed cookie `name` from `req` (with optional `aad`).

### get_signed_cookie_view

Reads and verifies signed cookie `name` from a zero-copy `http.RequestView` (with optional `aad`).

### html_escape

Escapes HTML special characters (`&`, `"`, `'`, `<`, `>`) for safe embedding in HTML text
and quoted attribute values.

### html_escape_into

Writes `text` with HTML special characters (`&`, `"`, `'`, `<`, `>`) escaped to `out`,
returning the number of bytes written.

### is_safe_redirect

Returns whether `target` is a safe relative same-origin redirect path.

Rejects empty strings, absolute URLs (`https://...`), protocol-relative URLs (`//evil.com`),
backslash tricks (`/\evil.com` or any `\`), and any ASCII control characters (`\r`, `\n`,
`\t`, `\0`) to prevent open-redirect and header-injection vulnerabilities.

### logger_middleware

Creates a structured access logging middleware recording method, path, status, latency,
client IP, request ID, and response size.

### no_store_middleware

Creates a middleware that sets `Cache-Control: no-store` on responses (unless overridden by
a route), preventing browsers and shared proxies from caching authenticated or sensitive data.

### parse_basic_auth

Parses an HTTP `Authorization: Basic <base64>` header value into `BasicCredentials`,
returning `null` if the header is missing, uses another scheme, or is malformed.

### parse_cookies

Parses a `Cookie` request header string into a `Map[String]` of cookie names to values.

Preserves `=` inside values (such as base64), strips surrounding double quotes, keeps
the first occurrence when a name appears more than once, and caps the number of parsed
cookies at `max_cookies` (default `DEFAULT_MAX_COOKIES`, `0` for unlimited) to prevent DoS.

### rate_limit_direct_middleware

Zero-copy `DirectMiddleware` rate limiter backed by `limiter` (`RateLimiter` or any
`RateLimitStore`) for use with `http.DirectHandler`.

Short-circuits blocked requests with `status_code` (default 429) and `X-RateLimit-*` /
`Retry-After` headers without allocating an `http.Request`.

### rate_limit_middleware

Creates a thread-safe in-memory rate limiter middleware.

Adds `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` to every
response. When a key exceeds `max_requests` in the window, responds with `429 Too Many
Requests` and a `Retry-After` header.

### rate_limit_middleware_with

Creates a rate-limiting middleware backed by an existing `RateLimiter` or custom
`RateLimitStore` (for example shared across routes or backed by Redis).

### request_id

Returns the request ID attached to `req` by `request_id_middleware`, or `null` when absent.

### request_id_middleware

Creates a middleware that assigns a unique request ID to each request (propagating a safe
incoming header when `trust_incoming` is true), exposes it via `request_id(req)`, and
echoes it on the response header.

### rotate_csrf_token

Generates a fresh CSRF token for `req` and schedules `csrf_middleware` to set the
updated signed CSRF cookie on the response.

Call after login or privilege changes alongside `session.regenerate_id()`.
Returns `null` when `csrf_middleware` is not active for `req`.

### security_headers_middleware

Creates a middleware that sets standard HTTP security headers on every response.

### session

Returns the active `Session` attached to `req` by `session_middleware`, or `null` if
`session_middleware` is not active for this request.

### session_middleware

Creates a middleware that loads, exposes (via `session(req)`), and persists sessions
using `store`.

Works with `MemorySessionStore`, `CookieSessionStore`, or any thread-safe `SessionStore`.

### set_cookie

Attaches a `Set-Cookie` header to `res`.

### set_cookie_header

Appends a `Set-Cookie` header to `headers` (useful with `http.DirectHandler`).

### set_encrypted_cookie

Encrypts `value` with `key` (binding `name` as AAD) and attaches it to `res`.

### set_signed_cookie

Signs `value` with `secret` (and optional `aad`) and attaches it as cookie `name` on `res`.

### sign_cookie

Signs `value` with HMAC-SHA256 using `secret`, returning a cookie-safe base64url token
of the form `<payload>.<signature>`.

Optional `aad` binds additional authenticated data (such as a cookie name or purpose) to
prevent cookie-swap attacks; empty `aad` (default) is wire-compatible with unsigned-AAD tokens.
Throws `key` when `secret` is empty.

### verify_cookie

Verifies a token produced by `sign_cookie` using constant-time HMAC-SHA256 comparison
and returns the original value.

Throws `key` when `secret` is empty, `invalid` when the format or encoding is malformed,
and `signature` when verification fails.

### verify_cookie_any

Verifies a signed cookie against a list of candidate `secrets` (for zero-downtime key rotation),
trying each non-empty secret in order.

Throws `key` when `secrets` is empty or contains only empty strings.

## Classes for 'main'

```js
// Structured access log record produced by `logger_middleware`.
+ class AccessLogEntry {
    // Extracted client IP address.
    + client_ip: String
    // Handler duration in milliseconds.
    + duration_ms: uint
    // Handler duration in microseconds.
    + duration_us: uint
    // HTTP request method (e.g. `"GET"`).
    + method: String
    // Request path (without query string).
    + path: String
    // Request query string (empty when absent).
    + query_string: String
    // Active request ID (empty if `request_id_middleware` is not active).
    + request_id: String
    // Response body size in bytes (0 for streamed/file responses without an in-memory body).
    + response_bytes: uint
    // HTTP response status code.
    + status: u16
}
```

### AccessLogEntry

Structured access log record produced by `logger_middleware`.

#### client_ip

Extracted client IP address.

#### duration_ms

Handler duration in milliseconds.

#### duration_us

Handler duration in microseconds.

#### method

HTTP request method (e.g. `"GET"`).

#### path

Request path (without query string).

#### query_string

Request query string (empty when absent).

#### request_id

Active request ID (empty if `request_id_middleware` is not active).

#### response_bytes

Response body size in bytes (0 for streamed/file responses without an in-memory body).

#### status

HTTP response status code.

```js
// Configuration for `basic_auth_middleware` and `basic_auth_direct_middleware`.
+ class BasicAuthOptions {
    // Optional custom 401 response builder (`Middleware` only); `WWW-Authenticate` is added automatically.
    + on_unauthorized: ?atomic fn(Request)(Response)
    // Authentication realm included in the `WWW-Authenticate` challenge; defaults to `"Restricted"`.
    + realm: String
    // Static map of `username => password` pairs verified using constant-time comparison. Ignored when `verify_fn` is set.
    + users: Map[String]
    // Optional custom credential verifier `(username, password) -> bool` (recommended when verifying hashed passwords with `crypto.argon2_verify` / `crypto.bcrypt_verify`).
    + verify_fn: ?atomic fn(String, String)(bool)
}
```

### BasicAuthOptions

Configuration for `basic_auth_middleware` and `basic_auth_direct_middleware`.

#### on_unauthorized

Optional custom 401 response builder (`Middleware` only); `WWW-Authenticate` is added automatically.

#### realm

Authentication realm included in the `WWW-Authenticate` challenge; defaults to `"Restricted"`.

#### users

Static map of `username => password` pairs verified using constant-time comparison.
Ignored when `verify_fn` is set.

#### verify_fn

Optional custom credential verifier `(username, password) -> bool` (recommended when
verifying hashed passwords with `crypto.argon2_verify` / `crypto.bcrypt_verify`).

```js
// Decoded credentials from an HTTP `Authorization: Basic ...` header.
+ class BasicCredentials {
    // Decoded password.
    + password: String
    // Decoded username.
    + username: String
}
```

### BasicCredentials

Decoded credentials from an HTTP `Authorization: Basic ...` header.

#### password

Decoded password.

#### username

Decoded username.

```js
// Configuration for `bearer_auth_middleware` and `bearer_auth_direct_middleware`.
+ class BearerAuthOptions {
    // Optional custom 401 response builder (`Middleware` only); `WWW-Authenticate` is added automatically.
    + on_unauthorized: ?atomic fn(Request)(Response)
    // Optional realm included in `WWW-Authenticate: Bearer realm="..."`.
    + realm: String
    // Token verifier returning `true` when the submitted Bearer token is valid.
    + verify_fn: atomic fn(String)(bool)
}
```

### BearerAuthOptions

Configuration for `bearer_auth_middleware` and `bearer_auth_direct_middleware`.

#### on_unauthorized

Optional custom 401 response builder (`Middleware` only); `WWW-Authenticate` is added automatically.

#### realm

Optional realm included in `WWW-Authenticate: Bearer realm="..."`.

#### verify_fn

Token verifier returning `true` when the submitted Bearer token is valid.

```js
// Configuration for extracting the client IP address from requests behind reverse proxies.
+ class ClientIpOptions {
    // Optional single-value header overwritten by your reverse proxy (for example `"CF-Connecting-IP"` or `"X-Real-IP"`). Checked before `X-Forwarded-For` when set and `trust_proxy` is true.
    + client_ip_header: String
    // When false (default), ignores proxy headers and always returns `peer_address.ip()`.
    + trust_proxy: bool
    // Number of trusted reverse-proxy hops appending to `X-Forwarded-For` from the right; defaults to `1` (the rightmost entry appended by your immediate proxy). Setting `0` disables `X-Forwarded-For` extraction even when `trust_proxy` is true.
    + trusted_hops: uint
}
```

### ClientIpOptions

Configuration for extracting the client IP address from requests behind reverse proxies.

**Security note**: Only enable `trust_proxy: true` when your server is deployed behind a
trusted reverse proxy that sets or appends forwarding headers. Taking the leftmost
`X-Forwarded-For` address is spoofable by arbitrary clients; prefer `trusted_hops` (which
counts trusted proxies from the right, defaulting to `1`) or an explicit proxy-overwritten
`client_ip_header` (such as `"CF-Connecting-IP"` or `"X-Real-IP"`).

#### client_ip_header

Optional single-value header overwritten by your reverse proxy (for example
`"CF-Connecting-IP"` or `"X-Real-IP"`). Checked before `X-Forwarded-For` when set
and `trust_proxy` is true.

#### trust_proxy

When false (default), ignores proxy headers and always returns `peer_address.ip()`.

#### trusted_hops

Number of trusted reverse-proxy hops appending to `X-Forwarded-For` from the right;
defaults to `1` (the rightmost entry appended by your immediate proxy).
Setting `0` disables `X-Forwarded-For` extraction even when `trust_proxy` is true.

```js
// Thread-safe reusable AES-256-GCM cookie cipher that derives its 32-byte encryption keys once at construction time, supporting zero-downtime key rotation and buffer-reusing APIs.
+ class CookieCipher {
    // Decrypts and authenticates `token` using the primary key and then any fallback keys.
    + fn decrypt(token: local &[u8], aad: local &[u8] ("")) String !CookieError
    // Decrypts `token` and writes the plaintext into `out`, returning bytes written.
    + fn decrypt_in(token: local &[u8], out: local mut &[u8], aad: local &[u8] ("")) uint !CookieError
    // Decrypts `token` and writes the plaintext to `out`, returning bytes written.
    + fn decrypt_into(token: local &[u8], out: Writer, aad: local &[u8] ("")) uint !CookieError
    // Encrypts and authenticates `value` with the primary key and a fresh 12-byte random nonce.
    + fn encrypt(value: local &[u8], aad: local &[u8] ("")) String !CookieError
    // Encrypts `value` and writes the base64url token directly into `out`, returning bytes written.
    + fn encrypt_in(value: local &[u8], out: local mut &[u8], aad: local &[u8] ("")) uint !CookieError
    // Encrypts `value` and writes the base64url token to `out`, returning bytes written.
    + fn encrypt_into(value: local &[u8], out: Writer, aad: local &[u8] ("")) uint !CookieError
    // Returns the exact base64url token size produced by `encrypt_in` for `plaintext_len` bytes.
    + static fn encrypted_size(plaintext_len: uint) uint
    // Returns an upper bound on the decrypted plaintext size for a token of `token_len` bytes.
    + static fn max_decrypted_size(token_len: uint) uint
    // Creates a `CookieCipher` from `key` and optional `fallbacks` for zero-downtime key rotation.
    + static fn new(key: local &[u8], fallbacks: ?Array[String] (null)) CookieCipher !CookieError
}
```

### CookieCipher

Thread-safe reusable AES-256-GCM cookie cipher that derives its 32-byte encryption keys
once at construction time, supporting zero-downtime key rotation and buffer-reusing APIs.

#### decrypt

Decrypts and authenticates `token` using the primary key and then any fallback keys.

#### decrypt_in

Decrypts `token` and writes the plaintext into `out`, returning bytes written.

`out` must hold at least `CookieCipher.max_decrypted_size(token.length)` bytes.

#### decrypt_into

Decrypts `token` and writes the plaintext to `out`, returning bytes written.

#### encrypt

Encrypts and authenticates `value` with the primary key and a fresh 12-byte random nonce.

#### encrypt_in

Encrypts `value` and writes the base64url token directly into `out`, returning bytes written.

`out` must hold at least `CookieCipher.encrypted_size(value.length)` bytes.

#### encrypt_into

Encrypts `value` and writes the base64url token to `out`, returning bytes written.

#### encrypted_size

Returns the exact base64url token size produced by `encrypt_in` for `plaintext_len` bytes.

#### max_decrypted_size

Returns an upper bound on the decrypted plaintext size for a token of `token_len` bytes.

#### new

Creates a `CookieCipher` from `key` and optional `fallbacks` for zero-downtime key rotation.

Throws `CookieError.key` when `key` or any fallback key is empty.

```js
// Thrown when signing, verifying, encrypting, or decrypting a cookie fails.
+ union CookieError {
    invalid(String)
    signature(String)
    decrypt(String)
    key(String)

    // Returns the error description carried by any variant.
    + get message: String
    + fn to_string() String
}
```

### CookieError

Thrown when signing, verifying, encrypting, or decrypting a cookie fails.

- `invalid(message)`: the cookie text is missing, malformed, exceeds size limits, or is not valid base64url.
- `signature(message)`: the HMAC signature does not match the payload and secret.
- `decrypt(message)`: AEAD decryption or authentication tag verification failed.
- `key(message)`: the signing secret or encryption key is empty.

#### message

Returns the error description carried by any variant.

```js
// Attributes used when formatting or attaching a `Set-Cookie` header.
+ class CookieOptions {
    // Optional `Domain` attribute.
    + domain: ?String
    // Optional absolute expiry timestamp (`Expires`). Browsers prefer `max_age` when both are set.
    + expires: ?DateTime
    // Marks the cookie `HttpOnly` so page scripts cannot read it; defaults to `true`.
    + http_only: bool
    // Cookie lifetime in seconds (`Max-Age`); `null` creates a browser session cookie.
    + max_age: ?int
    // Marks the cookie `Partitioned` (CHIPS — Cookies Having Independent Partitioned State). Browsers require `secure: true` and `path: "/"` for partitioned cookies.
    + partitioned: bool
    // Cookie `Path` attribute; defaults to `"/"`.
    + path: String
    // `SameSite` policy: `"Lax"`, `"Strict"`, or `"None"`; defaults to `"Lax"`.
    + same_site: String
    // Marks the cookie `Secure` so browsers send it over HTTPS only; defaults to `true`.
    + secure: bool

    // Returns a copy of these options.
    + fn clone() CookieOptions
    // Formats a `Set-Cookie` header value for `name` and `value` using these options.
    + fn format(name: String, value: String) String
    // Writes the formatted `Set-Cookie` header value for `name` and `value` to `out`, returning the bytes written (0 when `name` or `value` is invalid).
    + fn format_into(name: local &[u8], value: local &[u8], out: Writer) uint !io:IoError
    // Converts these options with `name` and `value` into a `valk.http.Cookie`.
    + fn to_http_cookie(name: String, value: String) Cookie
    // Validates cookie attributes against browser rules.
    + fn validate() void !CookieError
}
```

### CookieOptions

Attributes used when formatting or attaching a `Set-Cookie` header.

Defaults follow safe browser settings (`http_only: true`, `secure: true`,
`same_site: "Lax"`, `path: "/"`). Set `secure: false` for local plain-HTTP development.

#### domain

Optional `Domain` attribute.

#### expires

Optional absolute expiry timestamp (`Expires`). Browsers prefer `max_age` when both are set.

#### http_only

Marks the cookie `HttpOnly` so page scripts cannot read it; defaults to `true`.

#### max_age

Cookie lifetime in seconds (`Max-Age`); `null` creates a browser session cookie.

#### partitioned

Marks the cookie `Partitioned` (CHIPS — Cookies Having Independent Partitioned State).
Browsers require `secure: true` and `path: "/"` for partitioned cookies.

#### path

Cookie `Path` attribute; defaults to `"/"`.

#### same_site

`SameSite` policy: `"Lax"`, `"Strict"`, or `"None"`; defaults to `"Lax"`.

#### secure

Marks the cookie `Secure` so browsers send it over HTTPS only; defaults to `true`.

#### clone

Returns a copy of these options.

#### format

Formats a `Set-Cookie` header value for `name` and `value` using these options.

Returns an empty string when `name` or `value` contains characters illegal in a cookie header.

#### format_into

Writes the formatted `Set-Cookie` header value for `name` and `value` to `out`,
returning the bytes written (0 when `name` or `value` is invalid).

#### to_http_cookie

Converts these options with `name` and `value` into a `valk.http.Cookie`.

#### validate

Validates cookie attributes against browser rules.

Throws `CookieError.invalid` when `same_site` is not `"Lax"`, `"Strict"`, or `"None"`,
when `SameSite=None` is combined with `secure: false`, or when `partitioned: true`
is combined with `secure: false` or a non-root `path`.

```js
// Zero-copy streaming scanner over a `Cookie` request header.
+ local struct CookieScanner {
    // Creates a scanner over `header` capped at `max_cookies` entries (`0` means unlimited).
    + static fn new(header: local &[u8], max_cookies: uint (DEFAULT_MAX_COOKIES)) CookieScanner
    // Returns the next valid `name=value` cookie pair, or `null` when exhausted or at cap.
    + fn next() ?CookieView
}
```

### CookieScanner

Zero-copy streaming scanner over a `Cookie` request header.

Stops after `max_cookies` valid entries (default `DEFAULT_MAX_COOKIES`) to bound CPU work.

#### new

Creates a scanner over `header` capped at `max_cookies` entries (`0` means unlimited).

#### next

Returns the next valid `name=value` cookie pair, or `null` when exhausted or at cap.

```js
// Stateless encrypted cookie `SessionStore` using AES-256-GCM with a pre-derived key cipher.
+ class CookieSessionStore is SessionStore {
    // Maximum allowed encoded cookie size in bytes (default `MAX_SESSION_COOKIE_BYTES`; `0` = unlimited).
    ~ max_cookie_bytes: uint

    // No-op for stateless cookie sessions; `session_middleware` clears the cookie on destroy.
    + fn delete(id: String) void
    // Encrypts `id`, `data`, and expiry (`ttl_seconds`) into a cookie value.
    + fn encode(id: String, data: Map[String], ttl_seconds: uint) String !CookieError
    // Decrypts `token` and returns its session data map, or `null` if invalid or expired.
    + fn load(id: String) ?Map[String]
    // Creates a stateless encrypted cookie session store using `key`.
    + static fn new(key: String, fallback_keys: ?Array[String] (null), aad: String (SESSION_COOKIE_AAD), max_cookie_bytes: uint (MAX_SESSION_COOKIE_BYTES)) CookieSessionStore !CookieError
    // No-op for stateless cookie sessions; `session_middleware` writes the encrypted cookie.
    + fn save(id: String, data: Map[String], ttl_seconds: uint) void
}
```

### CookieSessionStore

Stateless encrypted cookie `SessionStore` using AES-256-GCM with a pre-derived key cipher.

Session data is serialized as JSON, sealed with AES-256-GCM, and stored directly inside
the browser cookie so no server-side session storage is required. Supports zero-downtime
key rotation via `fallback_keys`, custom AAD binding, and RFC 6265 4096-byte cookie size limits.

#### max_cookie_bytes

Maximum allowed encoded cookie size in bytes (default `MAX_SESSION_COOKIE_BYTES`; `0` = unlimited).

#### delete

No-op for stateless cookie sessions; `session_middleware` clears the cookie on destroy.

#### encode

Encrypts `id`, `data`, and expiry (`ttl_seconds`) into a cookie value.

Throws `CookieError.invalid` when the resulting token exceeds `max_cookie_bytes`.

#### load

Decrypts `token` and returns its session data map, or `null` if invalid or expired.

#### new

Creates a stateless encrypted cookie session store using `key`.

Optional `fallback_keys` accept cookies encrypted with previous keys during key rotation.
Optional `aad` binds additional authenticated data (for example the cookie name).
Optional `max_cookie_bytes` caps encoded cookie size (default 4096 bytes per RFC 6265).
Throws `CookieError.key` when `key` or any fallback key is empty.

#### save

No-op for stateless cookie sessions; `session_middleware` writes the encrypted cookie.

```js
// Thread-safe reusable HMAC-SHA256 cookie signer supporting zero-downtime key rotation and zero-allocation buffer-reusing APIs (`sign_in`, `verify_in`, `sign_into`, `verify_into`).
+ class CookieSigner {
    // Returns an upper bound on the decoded plaintext size for a signed token of `signed_len` bytes.
    + static fn max_verified_size(signed_len: uint) uint
    // Returns true if `signed` is valid under a fallback secret (not the primary secret), indicating the caller should re-sign and re-issue the cookie with the new primary key.
    + fn needs_rekey(signed: local &[u8], aad: local &[u8] ("")) bool
    // Creates a `CookieSigner` with `secret` as the primary signing key and optional `fallbacks` accepted during verification for zero-downtime key rotation.
    + static fn new(secret: local &[u8], fallbacks: ?Array[String] (null)) CookieSigner !CookieError
    // Signs `value` with the primary secret (and optional `aad`), returning `<payload>.<sig>`.
    + fn sign(value: local &[u8], aad: local &[u8] ("")) String
    // Signs `value` directly into `out`, returning the number of bytes written.
    + fn sign_in(value: local &[u8], out: local mut &[u8], aad: local &[u8] ("")) uint
    // Writes the signed cookie token for `value` to `out`, returning the bytes written.
    + fn sign_into(value: local &[u8], out: Writer, aad: local &[u8] ("")) uint !io:IoError
    // Returns the exact byte length produced by `sign_in` for a plaintext of `value_len` bytes.
    + static fn signed_size(value_len: uint) uint
    // Verifies `signed` against the primary key and then any fallback keys, returning the original value.
    + fn verify(signed: local &[u8], aad: local &[u8] ("")) String !CookieError
    // Verifies `signed` and writes the decoded plaintext directly into `out`, returning the bytes written.
    + fn verify_in(signed: local &[u8], out: local mut &[u8], aad: local &[u8] ("")) uint !CookieError
    // Verifies `signed` and writes the decoded plaintext to `out`, returning the bytes written.
    + fn verify_into(signed: local &[u8], out: Writer, aad: local &[u8] ("")) uint !CookieError
}
```

### CookieSigner

Thread-safe reusable HMAC-SHA256 cookie signer supporting zero-downtime key rotation and
zero-allocation buffer-reusing APIs (`sign_in`, `verify_in`, `sign_into`, `verify_into`).

Signs with the primary secret and verifies against the primary secret followed by any
configured fallback secrets.

#### max_verified_size

Returns an upper bound on the decoded plaintext size for a signed token of `signed_len` bytes.

#### needs_rekey

Returns true if `signed` is valid under a fallback secret (not the primary secret),
indicating the caller should re-sign and re-issue the cookie with the new primary key.

#### new

Creates a `CookieSigner` with `secret` as the primary signing key and optional
`fallbacks` accepted during verification for zero-downtime key rotation.

Throws `CookieError.key` when `secret` or any fallback secret is empty.

#### sign

Signs `value` with the primary secret (and optional `aad`), returning `<payload>.<sig>`.

#### sign_in

Signs `value` directly into `out`, returning the number of bytes written.

`out` must hold at least `CookieSigner.signed_size(value.length)` bytes; a shorter buffer panics.

#### sign_into

Writes the signed cookie token for `value` to `out`, returning the bytes written.

#### signed_size

Returns the exact byte length produced by `sign_in` for a plaintext of `value_len` bytes.

#### verify

Verifies `signed` against the primary key and then any fallback keys, returning the original value.

#### verify_in

Verifies `signed` and writes the decoded plaintext directly into `out`, returning the bytes written.

`out` must hold at least `CookieSigner.max_verified_size(signed.length)` bytes.

#### verify_into

Verifies `signed` and writes the decoded plaintext to `out`, returning the bytes written.

```js
// Zero-copy view of one `name=value` pair parsed from a `Cookie` request header.
+ local struct CookieView {
    // Cookie name slice borrowing from the original header.
    + name: local &[u8]
    // Cookie value slice borrowing from the original header (surrounding quotes stripped).
    + value: local &[u8]
}
```

### CookieView

Zero-copy view of one `name=value` pair parsed from a `Cookie` request header.

#### name

Cookie name slice borrowing from the original header.

#### value

Cookie value slice borrowing from the original header (surrounding quotes stripped).

```js
// Configuration for `cors_middleware`, `apply_cors_headers`, and `cors_preflight_direct_middleware`.
+ class CorsOptions {
    // Whether `Access-Control-Allow-Credentials: true` is sent.
    + allow_credentials: bool
    // Optional predicate that decides whether a given `Origin` header is allowed.
    + allow_origin_fn: ?atomic fn(String)(bool)
    // Request headers allowed on CORS preflight requests; when empty, echoes `Access-Control-Request-Headers`.
    + allowed_headers: Array[String]
    // HTTP methods allowed on CORS requests.
    + allowed_methods: Array[String]
    // Allowed origins, or `{ "*" }` to allow any origin.
    + allowed_origins: Array[String]
    // Response headers exposed to browser JavaScript via `Access-Control-Expose-Headers`.
    + exposed_headers: Array[String]
    // Optional preflight cache duration in seconds (`Access-Control-Max-Age`).
    + max_age: ?uint
}
```

### CorsOptions

Configuration for `cors_middleware`, `apply_cors_headers`, and `cors_preflight_direct_middleware`.

**Security warning**: Avoid combining `allowed_origins: .{ "*" }` with `allow_credentials: true`
in production unless you intentionally want to reflect arbitrary untrusted origins with
credentials. Prefer an explicit origin allowlist or a strict `allow_origin_fn`.

#### allow_credentials

Whether `Access-Control-Allow-Credentials: true` is sent.

When true, the exact matched `Origin` is echoed instead of `"*"`.
Do not combine with `allowed_origins: .{ "*" }` for authenticated endpoints unless
you intend to allow every origin to send credentialed requests.

#### allow_origin_fn

Optional predicate that decides whether a given `Origin` header is allowed.

When set, takes precedence over `allowed_origins`.

#### allowed_headers

Request headers allowed on CORS preflight requests; when empty, echoes
`Access-Control-Request-Headers`.

#### allowed_methods

HTTP methods allowed on CORS requests.

#### allowed_origins

Allowed origins, or `{ "*" }` to allow any origin.

#### exposed_headers

Response headers exposed to browser JavaScript via `Access-Control-Expose-Headers`.

#### max_age

Optional preflight cache duration in seconds (`Access-Control-Max-Age`).

```js
// Configuration for `cross_origin_protection_middleware` and `cross_origin_direct_middleware`.
+ class CrossOriginOptions {
    // When true, allows `Sec-Fetch-Site: same-site` requests (different subdomains of the same registrable domain); defaults to `false` for strict same-origin protection.
    + allow_same_site: bool
    // Trusted cross-origin `Origin` values explicitly permitted on unsafe requests (for example `"https://partner.example.com"`).
    + allowed_origins: Array[String]
    // Optional predicate returning `true` to exempt a request (`Middleware` only).
    + exempt_fn: ?atomic fn(Request)(bool)
    // Exact request paths exempt from cross-origin checks.
    + exempt_paths: Array[String]
    // Path prefixes exempt from cross-origin checks.
    + exempt_prefixes: Array[String]
    // Optional custom error handler returning the rejection response (`Middleware` only).
    + on_error: ?atomic fn(Request, String)(Response)
}
```

### CrossOriginOptions

Configuration for `cross_origin_protection_middleware` and `cross_origin_direct_middleware`.

Implements cookie-less Fetch Metadata (`Sec-Fetch-Site`) and `Origin`-vs-`Host` CSRF
protection for modern browsers, mitigating subdomain cookie-tossing without requiring tokens.

#### allow_same_site

When true, allows `Sec-Fetch-Site: same-site` requests (different subdomains of the
same registrable domain); defaults to `false` for strict same-origin protection.

#### allowed_origins

Trusted cross-origin `Origin` values explicitly permitted on unsafe requests
(for example `"https://partner.example.com"`).

#### exempt_fn

Optional predicate returning `true` to exempt a request (`Middleware` only).

#### exempt_paths

Exact request paths exempt from cross-origin checks.

#### exempt_prefixes

Path prefixes exempt from cross-origin checks.

#### on_error

Optional custom error handler returning the rejection response (`Middleware` only).

```js
// Configuration for `csrf_middleware`.
+ class CsrfOptions {
    // Additional trusted cross-origin `Origin` values allowed when `check_fetch_metadata` is true.
    + allowed_origins: Array[String]
    // When true, also validates `Sec-Fetch-Site` / `Origin` headers on unsafe requests to defend against subdomain cookie-tossing in addition to double-submit token checks.
    + check_fetch_metadata: bool
    // Cookie attributes for the CSRF cookie.
    + cookie: CookieOptions
    // Name of the cookie holding the signed CSRF token; defaults to `"_csrf"`.
    + cookie_name: String
    // Optional predicate returning `true` to exempt a request from CSRF verification (for example Bearer-authenticated API requests).
    + exempt_fn: ?atomic fn(Request)(bool)
    // Exact request paths exempt from CSRF verification (and cookie generation).
    + exempt_paths: Array[String]
    // Path prefixes exempt from CSRF verification (e.g. `"/webhooks"` matches `"/webhooks"` and `"/webhooks/stripe"`).
    + exempt_prefixes: Array[String]
    // Optional previous HMAC secrets accepted when verifying existing CSRF cookies during zero-downtime secret rotation. Cookies verified with a fallback secret are automatically re-signed with the primary `secret`.
    + fallback_secrets: Array[String]
    // Form field name inspected on unsafe requests; defaults to `"_csrf"`.
    + field_name: String
    // Request header names inspected on unsafe requests, in priority order.
    + header_names: Array[String]
    // Optional custom error handler invoked on CSRF failure; receives `(req, reason)` and returns the response (defaults to `403 Forbidden` plain text).
    + on_error: ?atomic fn(Request, String)(Response)
    // HMAC secret used to sign the CSRF cookie.
    + secret: String
    // Number of random bytes used to generate each token; defaults to 32.
    + token_bytes: uint
}
```

### CsrfOptions

Configuration for `csrf_middleware`.

#### allowed_origins

Additional trusted cross-origin `Origin` values allowed when `check_fetch_metadata` is true.

#### check_fetch_metadata

When true, also validates `Sec-Fetch-Site` / `Origin` headers on unsafe requests to
defend against subdomain cookie-tossing in addition to double-submit token checks.

#### cookie

Cookie attributes for the CSRF cookie.

#### cookie_name

Name of the cookie holding the signed CSRF token; defaults to `"_csrf"`.

#### exempt_fn

Optional predicate returning `true` to exempt a request from CSRF verification
(for example Bearer-authenticated API requests).

#### exempt_paths

Exact request paths exempt from CSRF verification (and cookie generation).

#### exempt_prefixes

Path prefixes exempt from CSRF verification (e.g. `"/webhooks"` matches `"/webhooks"`
and `"/webhooks/stripe"`).

#### fallback_secrets

Optional previous HMAC secrets accepted when verifying existing CSRF cookies during
zero-downtime secret rotation. Cookies verified with a fallback secret are automatically
re-signed with the primary `secret`.

#### field_name

Form field name inspected on unsafe requests; defaults to `"_csrf"`.

#### header_names

Request header names inspected on unsafe requests, in priority order.

#### on_error

Optional custom error handler invoked on CSRF failure; receives `(req, reason)` and
returns the response (defaults to `403 Forbidden` plain text).

#### secret

HMAC secret used to sign the CSRF cookie.

Leave empty to generate a random per-process secret; set an explicit secret when
running multiple server instances behind a load balancer.

#### token_bytes

Number of random bytes used to generate each token; defaults to 32.

```js
// Configuration for `logger_middleware`.
+ class LoggerOptions {
    // Optional single-IP proxy header (e.g. `"CF-Connecting-IP"` / `"X-Real-IP"`).
    + client_ip_header: String
    // Optional structured log sink; when `null`, prints a formatted line to stdout.
    + sink: ?atomic fn(AccessLogEntry)()
    // Optional predicate returning `true` to skip logging for a request (e.g. `/healthz`).
    + skip_fn: ?atomic fn(Request)(bool)
    // Whether to extract `client_ip` using reverse-proxy headers; defaults to `false`.
    + trust_proxy: bool
    // Number of trusted proxy hops from the right in `X-Forwarded-For`; defaults to `1`.
    + trusted_hops: uint
}
```

### LoggerOptions

Configuration for `logger_middleware`.

#### client_ip_header

Optional single-IP proxy header (e.g. `"CF-Connecting-IP"` / `"X-Real-IP"`).

#### sink

Optional structured log sink; when `null`, prints a formatted line to stdout.

#### skip_fn

Optional predicate returning `true` to skip logging for a request (e.g. `/healthz`).

#### trust_proxy

Whether to extract `client_ip` using reverse-proxy headers; defaults to `false`.

#### trusted_hops

Number of trusted proxy hops from the right in `X-Forwarded-For`; defaults to `1`.

```js
// Thread-safe, bounded in-memory `SessionStore` with automatic expiry cleanup and oldest-entry eviction.
+ class MemorySessionStore is SessionStore {
    // Maximum number of concurrent sessions held in memory (`0` means unlimited).
    ~ max_sessions: uint

    // Removes all expired sessions and returns how many were removed.
    + fn cleanup() uint
    // Returns the number of currently stored (non-expired) sessions.
    + fn count() uint
    // Removes session `id` from memory.
    + fn delete(id: String) void
    // Loads session data for `id`, returning `null` if absent or expired.
    + fn load(id: String) ?Map[String]
    // Creates an empty in-memory session store capped at `max_sessions` (default `DEFAULT_MAX_SESSIONS`).
    + static fn new(max_sessions: uint (DEFAULT_MAX_SESSIONS)) MemorySessionStore
    // Saves a copy of `data` under `id` with lifetime `ttl_seconds`.
    + fn save(id: String, data: Map[String], ttl_seconds: uint) void
}
```

### MemorySessionStore

Thread-safe, bounded in-memory `SessionStore` with automatic expiry cleanup and oldest-entry eviction.

#### max_sessions

Maximum number of concurrent sessions held in memory (`0` means unlimited).

#### cleanup

Removes all expired sessions and returns how many were removed.

#### count

Returns the number of currently stored (non-expired) sessions.

#### delete

Removes session `id` from memory.

#### load

Loads session data for `id`, returning `null` if absent or expired.

#### new

Creates an empty in-memory session store capped at `max_sessions` (default `DEFAULT_MAX_SESSIONS`).

When the store is full on `save`, expired sessions are purged first; if still at capacity,
the oldest session is evicted to prevent unbounded memory growth.

#### save

Saves a copy of `data` under `id` with lifetime `ttl_seconds`.

```js
// Configuration for `rate_limit_middleware`, `rate_limit_middleware_with`, and `rate_limit_direct_middleware`.
+ class RateLimitOptions {
    // Optional proxy-overwritten single-IP header (such as `"CF-Connecting-IP"` or `"X-Real-IP"`) checked before `X-Forwarded-For` when `trust_proxy` is true.
    + client_ip_header: String
    // Optional per-request quota cost function (defaults to `1` per request).
    + cost_fn: ?atomic fn(Request)(uint)
    // Optional custom key extractor; defaults to the client's IP address.
    + key_fn: ?atomic fn(Request)(String)
    // Maximum number of distinct keys tracked in memory (`0` = unlimited); defaults to `DEFAULT_MAX_RATE_LIMIT_ENTRIES`.
    + max_entries: uint
    // Maximum number of requests allowed per key in each window; defaults to 100.
    + max_requests: uint
    // Response body sent when the limit is exceeded (ignored when `on_limited` is set); defaults to `"Too Many Requests"`.
    + message: String
    // Optional custom handler invoked when a request is rate-limited; receives `(req, result)` and returns the response. Rate-limit headers are added automatically if not already set.
    + on_limited: ?atomic fn(Request, RateLimitResult)(Response)
    // Optional predicate returning `true` to bypass rate limiting for a request (for example health-check endpoints or internal traffic).
    + skip_fn: ?atomic fn(Request)(bool)
    // HTTP status code sent when the limit is exceeded (ignored when `on_limited` is set); defaults to `429`.
    + status_code: u16
    // Rate-limiting algorithm (`fixed_window` or `sliding_window`); defaults to `fixed_window`.
    + strategy: RateLimitStrategy
    // When true and no `key_fn` is set, extracts the client IP from `client_ip_header` or the `trusted_hops`-th address from the right in `X-Forwarded-For` before falling back to `req.peer_address`.
    + trust_proxy: bool
    // Number of trusted reverse proxies appending to `X-Forwarded-For` from the right; defaults to `1` (the rightmost entry added by your immediate proxy).
    + trusted_hops: uint
    // Optional window length in milliseconds (overrides `window_seconds` when set).
    + window_ms: ?uint
    // Window length in seconds; defaults to 60. Ignored when `window_ms` is set.
    + window_seconds: uint
}
```

### RateLimitOptions

Configuration for `rate_limit_middleware`, `rate_limit_middleware_with`, and
`rate_limit_direct_middleware`.

#### client_ip_header

Optional proxy-overwritten single-IP header (such as `"CF-Connecting-IP"` or `"X-Real-IP"`)
checked before `X-Forwarded-For` when `trust_proxy` is true.

#### cost_fn

Optional per-request quota cost function (defaults to `1` per request).

#### key_fn

Optional custom key extractor; defaults to the client's IP address.

#### max_entries

Maximum number of distinct keys tracked in memory (`0` = unlimited); defaults to `DEFAULT_MAX_RATE_LIMIT_ENTRIES`.

#### max_requests

Maximum number of requests allowed per key in each window; defaults to 100.

#### message

Response body sent when the limit is exceeded (ignored when `on_limited` is set);
defaults to `"Too Many Requests"`.

#### on_limited

Optional custom handler invoked when a request is rate-limited; receives `(req, result)`
and returns the response. Rate-limit headers are added automatically if not already set.

#### skip_fn

Optional predicate returning `true` to bypass rate limiting for a request (for example
health-check endpoints or internal traffic).

#### status_code

HTTP status code sent when the limit is exceeded (ignored when `on_limited` is set);
defaults to `429`.

#### strategy

Rate-limiting algorithm (`fixed_window` or `sliding_window`); defaults to `fixed_window`.

#### trust_proxy

When true and no `key_fn` is set, extracts the client IP from `client_ip_header`
or the `trusted_hops`-th address from the right in `X-Forwarded-For` before falling
back to `req.peer_address`.

**Security note**: Never enable `trust_proxy` unless your server sits behind a
trusted reverse proxy. Counting from the right with `trusted_hops` prevents clients
from spoofing arbitrary leftmost `X-Forwarded-For` values.

#### trusted_hops

Number of trusted reverse proxies appending to `X-Forwarded-For` from the right;
defaults to `1` (the rightmost entry added by your immediate proxy).

#### window_ms

Optional window length in milliseconds (overrides `window_seconds` when set).

#### window_seconds

Window length in seconds; defaults to 60. Ignored when `window_ms` is set.

```js
// Outcome of a single rate-limiter check or peek call.
+ class RateLimitResult {
    // True when the request is within the allowed quota.
    + allowed: bool
    // Configured maximum requests per window.
    + limit: uint
    // Remaining requests in the current window.
    + remaining: uint
    // Unix timestamp (seconds) when the current window resets.
    + reset_unix_seconds: uint
    // Seconds to wait before retrying (0 when allowed, at least 1 when blocked).
    + retry_after_seconds: uint
}
```

### RateLimitResult

Outcome of a single rate-limiter check or peek call.

#### allowed

True when the request is within the allowed quota.

#### limit

Configured maximum requests per window.

#### remaining

Remaining requests in the current window.

#### reset_unix_seconds

Unix timestamp (seconds) when the current window resets.

#### retry_after_seconds

Seconds to wait before retrying (0 when allowed, at least 1 when blocked).

```js
// Pluggable backend interface for rate limiting (for example Redis or distributed stores).
+ interface RateLimitStore {
    // Consumes 1 unit of quota for `key`.
    + fn check(key: String) RateLimitResult
    // Consumes `cost` units of quota for `key`.
    + fn check_n(key: String, cost: uint) RateLimitResult
    // Inspects the current quota for `key` without consuming any units.
    + fn peek(key: String) RateLimitResult
    // Resets the tracked state for `key`.
    + fn reset(key: String) void
}
```

### RateLimitStore

Pluggable backend interface for rate limiting (for example Redis or distributed stores).

Implement this interface on an `$atomic` class with `@threadsafe` methods and pass it to
`rate_limit_middleware_with`.

#### check

Consumes 1 unit of quota for `key`.

#### check_n

Consumes `cost` units of quota for `key`.

#### peek

Inspects the current quota for `key` without consuming any units.

#### reset

Resets the tracked state for `key`.

```js
// Thread-safe, sharded, bounded in-memory rate limiter supporting fixed-window and sliding-window counter strategies.
+ class RateLimiter is RateLimitStore {
    // Maximum entries configured for this limiter (`0` = unlimited).
    ~ max_entries: uint

    // Consumes one unit of quota for `key` and returns the resulting allowance and header info.
    + fn check(key: String) RateLimitResult
    // Consumes `cost` units of quota for `key` and returns the resulting allowance and header info.
    + fn check_n(key: String, cost: uint) RateLimitResult
    // Zero-copy-key variant of `check_n` accepting a borrowed byte slice `local &[u8]`.
    + fn check_n_view(key: local &[u8], cost: uint) RateLimitResult
    // Zero-copy-key variant of `check` accepting a borrowed byte slice `local &[u8]`.
    + fn check_view(key: local &[u8]) RateLimitResult
    // Removes expired buckets across all shards and returns how many were removed.
    + fn cleanup() uint
    // Clears all tracked keys across all shards.
    + fn clear() void
    // Returns the number of currently tracked (non-expired) keys across all shards.
    + fn count() uint
    // Creates a rate limiter allowing `max_requests` requests per `window_ms` milliseconds.
    + static fn new(max_requests: uint, window_ms: uint, max_entries: uint (DEFAULT_MAX_RATE_LIMIT_ENTRIES), strategy: RateLimitStrategy (RateLimitStrategy.fixed_window)) RateLimiter
    // Inspects the current quota for `key` without consuming any units.
    + fn peek(key: String) RateLimitResult
    // Zero-copy-key variant of `peek` accepting a borrowed byte slice `local &[u8]`.
    + fn peek_view(key: local &[u8]) RateLimitResult
    // Resets the counter for `key`.
    + fn reset(key: String) void
    // Zero-copy-key variant of `reset`.
    + fn reset_view(key: local &[u8]) void
}
```

### RateLimiter

Thread-safe, sharded, bounded in-memory rate limiter supporting fixed-window and
sliding-window counter strategies.

#### max_entries

Maximum entries configured for this limiter (`0` = unlimited).

#### check

Consumes one unit of quota for `key` and returns the resulting allowance and header info.

#### check_n

Consumes `cost` units of quota for `key` and returns the resulting allowance and header info.

#### check_n_view

Zero-copy-key variant of `check_n` accepting a borrowed byte slice `local &[u8]`.

#### check_view

Zero-copy-key variant of `check` accepting a borrowed byte slice `local &[u8]`.

#### cleanup

Removes expired buckets across all shards and returns how many were removed.

#### clear

Clears all tracked keys across all shards.

#### count

Returns the number of currently tracked (non-expired) keys across all shards.

#### new

Creates a rate limiter allowing `max_requests` requests per `window_ms` milliseconds.

Optional `max_entries` bounds memory usage (default `DEFAULT_MAX_RATE_LIMIT_ENTRIES`, `0` = unlimited).
Optional `strategy` chooses `fixed_window` (default) or `sliding_window`.

#### peek

Inspects the current quota for `key` without consuming any units.

#### peek_view

Zero-copy-key variant of `peek` accepting a borrowed byte slice `local &[u8]`.

#### reset

Resets the counter for `key`.

#### reset_view

Zero-copy-key variant of `reset`.

```js
// Configuration for `request_id_middleware`.
+ class RequestIdOptions {
    // Optional custom ID generator; defaults to 16 cryptographically random bytes encoded as base64url.
    + generator: ?atomic fn()(String)
    // Header name used to read and emit the request ID; defaults to `"X-Request-Id"`.
    + header_name: String
    // Maximum accepted length of an incoming request ID; defaults to 128 bytes.
    + max_length: uint
    // When true (default), reuses a valid incoming request ID header instead of generating a new one.
    + trust_incoming: bool
}
```

### RequestIdOptions

Configuration for `request_id_middleware`.

#### generator

Optional custom ID generator; defaults to 16 cryptographically random bytes encoded as base64url.

#### header_name

Header name used to read and emit the request ID; defaults to `"X-Request-Id"`.

#### max_length

Maximum accepted length of an incoming request ID; defaults to 128 bytes.

#### trust_incoming

When true (default), reuses a valid incoming request ID header instead of generating a new one.

```js
// Configuration for `security_headers_middleware` and `apply_security_headers`.
+ class SecurityHeaders {
    // Optional `Content-Security-Policy` header value; omitted when empty.
    + content_security_policy: String
    // Optional `Content-Security-Policy-Report-Only` header value; omitted when empty.
    + content_security_policy_report_only: String
    // `X-Content-Type-Options` header value; defaults to `"nosniff"`.
    + content_type_options: String
    // Optional `Cross-Origin-Embedder-Policy` header value (e.g. `"require-corp"`); omitted when empty.
    + cross_origin_embedder_policy: String
    // Optional `Cross-Origin-Opener-Policy` header value; omitted when empty.
    + cross_origin_opener_policy: String
    // Optional `Cross-Origin-Resource-Policy` header value (e.g. `"same-origin"`); omitted when empty.
    + cross_origin_resource_policy: String
    // `X-Frame-Options` header value; defaults to `"DENY"`.
    + frame_options: String
    // Optional `Permissions-Policy` header value; omitted when empty.
    + permissions_policy: String
    // `Referrer-Policy` header value; defaults to `"strict-origin-when-cross-origin"`.
    + referrer_policy: String
    // `Strict-Transport-Security` header value; defaults to `"max-age=31536000; includeSubDomains"`.
    + strict_transport_security: String
}
```

### SecurityHeaders

Configuration for `security_headers_middleware` and `apply_security_headers`.

Any field set to `""` omits that header. Existing headers already set by a handler are
preserved so individual routes can override defaults.

#### content_security_policy

Optional `Content-Security-Policy` header value; omitted when empty.

#### content_security_policy_report_only

Optional `Content-Security-Policy-Report-Only` header value; omitted when empty.

#### content_type_options

`X-Content-Type-Options` header value; defaults to `"nosniff"`.

#### cross_origin_embedder_policy

Optional `Cross-Origin-Embedder-Policy` header value (e.g. `"require-corp"`); omitted when empty.

#### cross_origin_opener_policy

Optional `Cross-Origin-Opener-Policy` header value; omitted when empty.

#### cross_origin_resource_policy

Optional `Cross-Origin-Resource-Policy` header value (e.g. `"same-origin"`); omitted when empty.

#### frame_options

`X-Frame-Options` header value; defaults to `"DENY"`.

#### permissions_policy

Optional `Permissions-Policy` header value; omitted when empty.

#### referrer_policy

`Referrer-Policy` header value; defaults to `"strict-origin-when-cross-origin"`.

#### strict_transport_security

`Strict-Transport-Security` header value; defaults to `"max-age=31536000; includeSubDomains"`.

```js
// A per-request web session with key-value storage and one-time flash messages.
+ class Session {
    // True when `destroy` has been called; the middleware deletes the session and clears its cookie.
    + destroyed: bool
    // True when the session has been modified and must be saved.
    + dirty: bool
    // True when no existing session was loaded for this request.
    + is_new: bool

    // Removes all keys and flash messages from the session and marks it dirty.
    + fn clear() void
    // Underlying key-value store (allocated lazily on first access).
    + get data: Map[String]
    // Marks the session for deletion and clears its data.
    + fn destroy() void
    // Stores a one-time flash message under `key`.
    + fn flash(key: String, value: String) void
    // Reads and immediately removes all pending flash messages.
    + fn flashes() Map[String]
    // Returns the value stored under `key`, or `null` when absent.
    + fn get(key: String) ?String
    // Returns the `bool` stored under `key` (`"true"`/`"1"` or `"false"`/`"0"`), or `null`.
    + fn get_bool(key: String) ?bool
    // Reads and immediately removes the flash message stored under `key`.
    + fn get_flash(key: String) ?String
    // Returns the `int` stored under `key`, or `null` when absent or not a valid integer.
    + fn get_int(key: String) ?int
    // Decodes a JSON-serialized value of type `T` stored under `key`, or `null` when absent or invalid.
    + fn get_json[T](key: String) ?T
    // Returns whether `key` exists in the session.
    + fn has(key: String) bool
    // The session identifier (generated lazily on first access for new sessions).
    + get id: String
    // Creates a new empty session. When `id` is `null`, a cryptographically secure random ID is generated lazily when `id` is first read or the session is saved.
    + static fn new(id: ?String (null)) Session
    // Reads the flash message stored under `key` without removing it or marking the session dirty.
    + fn peek_flash(key: String) ?String
    // Assigns a fresh random session ID while preserving session data.
    + fn regenerate_id() String
    // Removes `key` from the session and marks it dirty if the key existed.
    + fn remove(key: String) void
    // Stores `value` under `key` and marks the session dirty.
    + fn set(key: String, value: String) void
    // Replaces the underlying key-value map.
    + set data(value: Map[String])
    // Replaces the session identifier directly.
    + set id(value: String)
    // Stores boolean `value` under `key` and marks the session dirty.
    + fn set_bool(key: String, value: bool) void
    // Stores integer `value` under `key` and marks the session dirty.
    + fn set_int(key: String, value: int) void
    // JSON-encodes `value` under `key` and marks the session dirty.
    + fn set_json[T](key: String, value: T) void
}
```

### Session

A per-request web session with key-value storage and one-time flash messages.

Session IDs and storage maps are created lazily so untouched anonymous requests incur
zero CSPRNG syscalls and minimal allocations. Mutating methods automatically mark
`dirty = true` so `session_middleware` persists changes and updates `Set-Cookie`.
Note: mutating `session.data` directly bypasses dirty tracking; set `session.dirty = true`
manually if you edit `session.data` directly.

#### destroyed

True when `destroy` has been called; the middleware deletes the session and clears its cookie.

#### dirty

True when the session has been modified and must be saved.

#### is_new

True when no existing session was loaded for this request.

#### clear

Removes all keys and flash messages from the session and marks it dirty.

#### data

Underlying key-value store (allocated lazily on first access).

#### destroy

Marks the session for deletion and clears its data.

`session_middleware` removes the session from its store and sends an expired cookie.

#### flash

Stores a one-time flash message under `key`.

#### flashes

Reads and immediately removes all pending flash messages.

#### get

Returns the value stored under `key`, or `null` when absent.

#### get_bool

Returns the `bool` stored under `key` (`"true"`/`"1"` or `"false"`/`"0"`), or `null`.

#### get_flash

Reads and immediately removes the flash message stored under `key`.

Returns `null` when no flash message exists for `key`.

#### get_int

Returns the `int` stored under `key`, or `null` when absent or not a valid integer.

#### get_json

Decodes a JSON-serialized value of type `T` stored under `key`, or `null` when absent or invalid.

#### has

Returns whether `key` exists in the session.

#### id

The session identifier (generated lazily on first access for new sessions).

#### new

Creates a new empty session. When `id` is `null`, a cryptographically secure random
ID is generated lazily when `id` is first read or the session is saved.

#### peek_flash

Reads the flash message stored under `key` without removing it or marking the session dirty.

#### regenerate_id

Assigns a fresh random session ID while preserving session data.

Call after login or privilege changes to prevent session fixation; the middleware
deletes the previous session ID from the store and writes a new cookie.

#### remove

Removes `key` from the session and marks it dirty if the key existed.

#### set

Stores `value` under `key` and marks the session dirty.

#### set data

Replaces the underlying key-value map.

#### set id

Replaces the session identifier directly.

#### set_bool

Stores boolean `value` under `key` and marks the session dirty.

#### set_int

Stores integer `value` under `key` and marks the session dirty.

#### set_json

JSON-encodes `value` under `key` and marks the session dirty.

```js
// Configuration for `session_middleware`.
+ class SessionOptions {
    // Cookie attributes for the session cookie.
    + cookie: CookieOptions
    // Cookie name used to carry the session ID or encrypted session payload; defaults to `"valk_session"`.
    + cookie_name: String
    // Optional previous HMAC secrets accepted when verifying signed session ID cookies during zero-downtime secret rotation. Cookies verified with a fallback secret are re-signed with `secret`.
    + fallback_secrets: Array[String]
    // Optional absolute maximum session lifetime in seconds (enforced even with `rolling: true`); `0` disables the absolute cap.
    + max_lifetime_seconds: uint
    // Optional callback invoked when persisting, encoding, or signing a session cookie fails.
    + on_error: ?atomic fn(String)()
    // When true, refreshes session expiry and cookie on every request.
    + rolling: bool
    // When true, saves and sets a cookie even for untouched new sessions.
    + save_uninitialized: bool
    // Optional HMAC secret to sign server-side session ID cookies (ignored by `CookieSessionStore`).
    + secret: String
    // Session lifetime in seconds; defaults to 86400 (24 hours).
    + ttl_seconds: uint
}
```

### SessionOptions

Configuration for `session_middleware`.

#### cookie

Cookie attributes for the session cookie.

#### cookie_name

Cookie name used to carry the session ID or encrypted session payload; defaults to `"valk_session"`.

#### fallback_secrets

Optional previous HMAC secrets accepted when verifying signed session ID cookies during
zero-downtime secret rotation. Cookies verified with a fallback secret are re-signed with `secret`.

#### max_lifetime_seconds

Optional absolute maximum session lifetime in seconds (enforced even with `rolling: true`);
`0` disables the absolute cap.

#### on_error

Optional callback invoked when persisting, encoding, or signing a session cookie fails.

#### rolling

When true, refreshes session expiry and cookie on every request.

#### save_uninitialized

When true, saves and sets a cookie even for untouched new sessions.

#### secret

Optional HMAC secret to sign server-side session ID cookies (ignored by `CookieSessionStore`).

#### ttl_seconds

Session lifetime in seconds; defaults to 86400 (24 hours).

```js
// Pluggable backend interface for storing server-side sessions.
+ interface SessionStore {
    // Deletes the session identified by `id`.
    + fn delete(id: String) void
    // Loads session data for `id`, or `null` when missing or expired.
    + fn load(id: String) ?Map[String]
    // Persists `data` under `id` for `ttl_seconds` seconds.
    + fn save(id: String, data: Map[String], ttl_seconds: uint) void
}
```

### SessionStore

Pluggable backend interface for storing server-side sessions.

Implement this interface on an `$atomic` class with `@threadsafe` methods (for example
backed by `core.Lock`, Redis, or SQLite) to plug custom persistence into `session_middleware`.

#### delete

Deletes the session identified by `id`.

#### load

Loads session data for `id`, or `null` when missing or expired.

#### save

Persists `data` under `id` for `ttl_seconds` seconds.
