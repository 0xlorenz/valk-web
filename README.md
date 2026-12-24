# valk-web

Web-application middleware and utilities for [Valk](https://valk-lang.dev) built on `valk.http`, `valk.crypto`, and `valk.compress`: signed and encrypted cookies with zero-downtime key rotation and response cookie jar, pluggable/file/stateless sessions with flash messages and idle+absolute timeouts, CSRF (double-submit, synchronizer token, & Fetch Metadata), CORS, security headers & CSP builder/nonces, sharded fixed/sliding-window/token-bucket rate limiting with IETF `RateLimit-*` headers, RFC 9110 content negotiation, ETag & conditional HTTP caching, compression, body-size limits, request timeouts, trailing-slash & HTTPS redirects, Request ID, structured access logging, Basic/Bearer auth, and middleware pipelines. Purely written in Valk, with zero external dependencies and zero `@unsafe` blocks.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-web
```

## Quick Start

```rust
use web
use valk.http

let store = web.MemorySessionStore.new()

let server = http.Server.new("127.0.0.1", 8080, fn(req: http.Request) http.Response {
    let sess = web.session(req) ?? return http.Response.empty(500)
    if req.method == "POST" && req.path == "/login" {
        sess.regenerate_id()
        web.rotate_csrf_token(req)
        sess.set("user", "alice")
        sess.flash("notice", "Welcome back!")
        return http.Response.text("ok")
    }
    let user = sess.get("user") ?? "guest"
    let notice = sess.get_flash("notice") ?? ""
    return http.Response.html(web.html_escape(user + " " + notice) + web.csrf_hidden_input(req))
})

server.add_middleware(web.request_id_middleware())
server.add_middleware(web.logger_middleware())
server.add_middleware(web.security_headers_middleware())
server.add_middleware(web.cors_middleware(web.CorsOptions {
    allowed_origins: .{ "https://app.example.com" }
    allow_credentials: true
}))
server.add_middleware(web.rate_limit_middleware(web.RateLimitOptions {
    max_requests: 100
    window_seconds: 60
    strategy: web.RateLimitStrategy.sliding_window
}))
server.add_middleware(web.session_middleware(store, web.SessionOptions {
    secret: "change-me-in-production"
}))
server.add_middleware(web.csrf_middleware(web.CsrfOptions {
    secret: "change-me-too"
}))
```

You can also compose middleware directly around any `http.Router` handler with `web.apply`, `web.chain`, `web.Pipeline` (`add`, `add_if`, `add_prefix`), `web.middleware_if`, and `web.middleware_for_prefix`, or around zero-copy `http.DirectHandler` endpoints with `web.apply_direct`, `web.chain_direct`, and `web.DirectPipeline`.

## Simple vs High-Performance APIs

`valk-web` provides two safe API tiers side by side:

| Area | Simple Ergonomic API | High-Performance Zero-Copy / Buffer-Reusing API |
|---|---|---|
| Signed cookies | `sign_cookie`, `verify_cookie`, `verify_cookie_any` | `CookieSigner` (`sign_in`, `sign_into`, `verify_in`, `verify_into`, pre-normalized keys + rotation) |
| Encrypted cookies | `encrypt_cookie`, `decrypt_cookie`, `decrypt_cookie_any` | `CookieCipher` (`encrypt_in`, `encrypt_into`, `decrypt_in`, `decrypt_into`, stack `seal_in`/`unseal_in` + rotation) |
| Cookie parsing & formatting | `parse_cookies`, `format_set_cookie`, `ResponseCookieJar` | `find_cookie_view`, `CookieScanner`, `each_cookie` (`local fn`), `format_set_cookie_into` |
| HTML, CSP & CSRF helpers | `html_escape`, `csrf_hidden_input`, `csrf_meta_tag`, `CspBuilder` | `html_escape_into`, `csrf_hidden_input_into`, `csrf_meta_tag_into`, `CspBuilder.build_into` |
| Content negotiation & caching | `accepts`, `accepts_language`, `accepts_encoding`, `etag`, `etag_middleware` | `negotiate_*` (`local &[u8]`), `accepts_*_view`, `etag_in`, `etag_into`, `is_not_modified_view`, `precondition_failed_view` |
| Rate limiting | `rate_limit_middleware`, `RateLimiter.check` | Sharded `RateLimiter` (`check_view`, `check_n_view`, `peek_view`), `rate_limit_direct_middleware` |
| DirectHandler servers | `Middleware`, `apply`, `chain`, `Pipeline` | `DirectMiddleware`, `apply_direct`, `chain_direct`, `DirectPipeline`, `apply_security_headers`, `apply_cors_headers`, `cors_preflight_direct_middleware`, `cross_origin_direct_middleware`, `basic_auth_direct_middleware`, `bearer_auth_direct_middleware`, `body_limit_direct_middleware`, `trailing_slash_direct_middleware`, `https_redirect_direct_middleware`, `bearer_token_view`, `client_ip_view`, `client_proto_view`, `client_host_view`, `get_signed_cookie_view`, `get_encrypted_cookie_view` |

## Features

### Signed & Encrypted Cookies

- `sign_cookie(value, secret, aad)` / `verify_cookie(signed, secret, aad)` / `verify_cookie_any(signed, secrets, aad)` — HMAC-SHA256 + canonical base64url + constant-time verification + optional AAD/purpose binding.
- `encrypt_cookie(value, key, aad)` / `decrypt_cookie(token, key, aad)` / `decrypt_cookie_any(token, keys, aad)` — AES-256-GCM authenticated encryption with random 12-byte nonces and optional AAD binding.
- Reusable `CookieSigner` and `CookieCipher` pre-derive keys once, support fallback keys for zero-downtime rotation (`needs_rekey`), request/response helpers (`set_cookie`, `get_cookie`, `get_cookie_view`), and zero-allocation `*_in` / `*_into` variants.
- Fluent `CookieOptions` builders (`session()`, `insecure_dev()`, `with_path`, `with_domain`, `with_max_age`, `with_expires`, `with_http_only`, `with_secure`, `with_same_site`, `with_partitioned`, `validate()`, `format`, `format_into`), deduplicating `ResponseCookieJar`, bounded `parse_cookies` (default `DEFAULT_MAX_COOKIES = 128`), `find_cookie_view`, `CookieScanner`, `each_cookie`, and `http.Request` / `http.Response` / `http.RequestView` / `http.Headers` helpers.

```rust
// Reusable signer & cipher with key rotation and buffer reuse:
let signer = web.CookieSigner.new(new_secret, .{ old_secret }) ! panic("%{E.message}")
let buf: [u8 x 256] = { 0... }
let n = signer.sign_in("user=alice", &buf, "session_cookie")

let cipher = web.CookieCipher.new(new_key, .{ old_key }) ! panic("%{E.message}")
let sealed = cipher.encrypt("{\"id\":42}", "prefs") ! panic("%{E.message}")
let plain = cipher.decrypt(sealed, "prefs") ! panic("%{E.message}")
```

### Sessions & Flash Messages

- `Session` with lazy ID & map allocation (zero CSPRNG syscalls on untouched anonymous requests), typed helpers (`get`, `set`, `get_int`/`set_int`, `get_bool`/`set_bool`, `get_json[T]`/`set_json[T]`, `keys`, `is_empty`, `created_at`, `remove`, `has`, `clear`, `destroy`, `regenerate_id`), and flash messages (`flash`, `has_flash`, `peek_flash`, `get_flash`, `flashes`).
- Bounded thread-safe `MemorySessionStore` (default `DEFAULT_MAX_SESSIONS = 100000`, evicting expired sessions first then oldest) with saturating TTL arithmetic.
- Disk-backed `FileSessionStore` with SHA-256 hashed filenames (path-traversal proof), atomic `0600` writes, expiry checking, `cleanup`, and `count`.
- Stateless AES-256-GCM `CookieSessionStore` with pre-derived `CookieCipher`, `fallback_keys` rotation, custom AAD, and RFC 6265 4096-byte cookie size enforcement.
- `SessionOptions` supports `fallback_secrets` (with automatic re-signing on fallback match), `idle_timeout_seconds` (inactivity expiry), `max_lifetime_seconds` (absolute expiry even with `rolling: true`), `save_uninitialized`, `rolling`, and `on_error`.
- Pluggable `interface SessionStore` (`load`, `save`, `delete`) for Redis, SQLite, or custom backends.

```rust
// Stateless encrypted cookie sessions with key rotation:
let store = web.CookieSessionStore.new(primary_key, .{ previous_key }) ! panic("%{E.message}")
server.add_middleware(web.session_middleware(store, web.SessionOptions {
    max_lifetime_seconds: 86400 * 7
    rolling: true
}))
```

### CSRF & Cross-Origin Protection

- `csrf_middleware` supporting both `CsrfMode.double_submit` (signed double-submit cookie with `fallback_secrets` rotation) and `CsrfMode.synchronizer` (session-backed synchronizer token), with `exempt_paths`, `exempt_prefixes`, `exempt_fn`, `rotate_csrf_token(req)`, custom `on_error`, `csrf_hidden_input` / `csrf_hidden_input_into`, `csrf_meta_tag` / `csrf_meta_tag_into`, and optional `check_fetch_metadata: true`.
- Standalone cookie-less Fetch Metadata protection (`cross_origin_protection_middleware` and `cross_origin_direct_middleware`) checking `Sec-Fetch-Site` and `Origin`-vs-`Host` to stop cross-site requests and subdomain cookie-tossing.

### CORS, Security Headers & CSP

- `cors_middleware(CorsOptions)` — exact allowed origins, `"*"`, or `allow_origin_fn`; credentials, preflight `OPTIONS`, `max_age`, spec-compliant `Vary: Origin` (emitted even when `Origin` is absent for dynamic policies), and multi-`Vary` header merging without clobbering. Plus `apply_cors_headers` and `cors_preflight_direct_middleware`.
- `security_headers_middleware(SecurityHeaders)` & `apply_security_headers` — `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Strict-Transport-Security`, `Content-Security-Policy`, `Content-Security-Policy-Report-Only`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`, and `Cross-Origin-Embedder-Policy`. Route overrides are preserved.
- `CspBuilder` (`new()`, `strict()`, fluent directives with header-injection sanitization, `build()`, `build_into()`), `csp_nonce_token`, `csp_nonce_source`, and per-request `csp_nonce_middleware` / `csp_nonce(req)`.
- Safe web & proxy utilities: `html_escape`, `html_escape_into`, `is_safe_redirect`, `client_ip`/`client_ip_view`, `client_proto`/`client_proto_view`, `client_host`/`client_host_view` (supporting `client_ip_header`, RFC 7239 `Forwarded`, `X-Forwarded-*`, `trusted_hops`, and `trusted_proxies`).

### Rate Limiter

- Thread-safe, 16-shard bounded `RateLimiter` with LRU eviction supporting `RateLimitStrategy.fixed_window`, `RateLimitStrategy.sliding_window`, and `RateLimitStrategy.token_bucket` (with configurable `burst`), weighted `check_n`, non-consuming `peek`, `check_view` / `peek_view`, `count`, `clear`, and `cleanup`.
- `rate_limit_middleware`, `rate_limit_middleware_with` (share a `RateLimiter` or plug any custom `RateLimitStore` like Redis), and `rate_limit_direct_middleware`.
- Supports legacy `X-RateLimit-*` and IETF draft `RateLimit-*` headers (`standard_headers`, `legacy_headers`), key helpers (`rate_limit_key_ip`, `rate_limit_key_ip_and_path`, `rate_limit_key_header`), `skip_fn`, `cost_fn`, custom `on_limited` responses, `trusted_hops`, `trusted_proxies`, `trust_forwarded`, and `client_ip_header`.

### Content Negotiation & HTTP Caching

- RFC 9110 content negotiation with zero-allocation integer quality-value parsing: `negotiate_media_type` / `accepts` / `accepts_view`, `negotiate_language` / `accepts_language` / `accepts_language_view`, and `negotiate_encoding` / `accepts_encoding` / `accepts_encoding_view`.
- Fast SHA-256 ETag generation (`etag`, `etag_in`, `etag_into`) and RFC 9110 conditional request evaluation (`etag_matches`, `is_not_modified` / `is_not_modified_view`, `precondition_failed` / `precondition_failed_view`), plus `etag_middleware` and `conditional_middleware` (automatic `304 Not Modified`).

### Standard Web Middleware

- `compress_middleware` — negotiates `zstd`, `gzip`, or `deflate`, sets `Vary: Accept-Encoding`, weakens strong ETags, and skips small, binary, or `no-transform` responses.
- `body_limit_middleware` & `body_limit_direct_middleware` — per-route `413 Payload Too Large` enforcement.
- `timeout_middleware` & `request_cancel(req)` — coroutine deadline enforcement returning `504 Gateway Timeout` with cooperative `sync.CancelToken` cancellation.
- `trailing_slash_middleware` & `trailing_slash_direct_middleware` — safe `strip_redirect`, `append_redirect`, `strip_rewrite`, and `append_rewrite` path normalization.
- `https_redirect_middleware` & `https_redirect_direct_middleware` — proxy-aware HTTP-to-HTTPS redirect with `allowed_hosts` validation and exempt paths/prefixes.
- `request_id_middleware` & `request_id(req)` — validates/propagates safe incoming `X-Request-Id` or generates a 128-bit random ID.
- `logger_middleware` & `AccessLogEntry` — structured access logging with method, path, status, microsecond/millisecond duration, client IP, request ID, response bytes, `skip_fn`, and custom `sink`.
- `basic_auth_middleware`, `basic_auth_direct_middleware`, `basic_auth_user(req)`, `parse_basic_auth` — constant-time credential verification with `WWW-Authenticate` realm escaping.
- `bearer_auth_middleware`, `bearer_auth_direct_middleware`, `bearer_token(req)`, `bearer_token_view(req_view)`.
- `cache_control_middleware`, `no_store_middleware`, `apply_cache_control`.

## Security Notes

- **Reverse proxies (`trust_proxy`)**: Only set `trust_proxy: true` when deployed behind a trusted reverse proxy. Counting from the right with `trusted_hops` (default `1`) or setting an overwritten `client_ip_header` (such as `"CF-Connecting-IP"` or `"X-Real-IP"`) prevents clients from spoofing leftmost `X-Forwarded-For` addresses.
- **CORS wildcard + credentials**: Avoid combining `allowed_origins: .{ "*" }` with `allow_credentials: true` on authenticated endpoints, as it reflects any untrusted origin with credentials. Use an explicit origin allowlist or `allow_origin_fn`.
- **Direct `Session.data` mutation**: Mutating `sess.data` directly (instead of calling `sess.set` / `sess.remove`) does not automatically mark `sess.dirty = true`; set `sess.dirty = true` manually if you mutate `sess.data` directly.
- **Plain-HTTP local development**: `CookieOptions` defaults to `secure: true`. Set `cookie: web.CookieOptions { secure: false }` when testing on non-localhost plain HTTP addresses where browsers drop `Secure` cookies.

## API Reference

Generated API docs live in [docs/api.md](docs/api.md) and [docs/api-full.md](docs/api-full.md).

## Development

`make test` runs the test suite, `make lint` checks sources with `--deny-warnings`, `make example` runs the example, and `make docs` regenerates the API documentation.

## License

[MIT](LICENSE).
