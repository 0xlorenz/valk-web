# valk-web

Security hardening and HTTP middleware toolkit for `valk.http` — signed & encrypted cookies, pluggable & stateless sessions, CSRF, CORS, CSP nonces, sharded rate limiting, response compression, ETag caching, and zero-copy `DirectHandler` pipelines. Pure Valk, zero external dependencies, zero `@unsafe` blocks.

**[Documentation](https://0xlorenz.github.io/valk-web/) · [Security & Sessions](https://0xlorenz.github.io/valk-web/security.html) · [HTTP & Assets](https://0xlorenz.github.io/valk-web/http.html) · [API Reference](docs/api.md)**

## Middleware at a Glance

| Layer | Key APIs | What it handles | Docs |
| :--- | :--- | :--- | :--- |
| **Cookies** | `CookieSigner`, `CookieCipher`, `ResponseCookieJar` | HMAC-SHA256 signing & AES-256-GCM encryption, AAD binding, zero-downtime key rotation, deduplicated `Set-Cookie` | [Cookies](https://0xlorenz.github.io/valk-web/security.html#cookies) |
| **Sessions & Flash** | `session_middleware`, `Memory`/`File`/`CookieSessionStore` | Lazy-allocated typed sessions, one-time flash messages, idle + absolute timeouts, pluggable `SessionStore` | [Sessions](https://0xlorenz.github.io/valk-web/security.html#sessions) |
| **CSRF & Fetch Metadata** | `csrf_middleware`, `cross_origin_protection_middleware` | Signed double-submit or synchronizer tokens, HTML form/meta helpers, cookie-less `Sec-Fetch-Site` defense | [CSRF](https://0xlorenz.github.io/valk-web/security.html#csrf) |
| **CORS** | `cors_middleware`, `cors_preflight_direct_middleware` | Exact origin allowlists or predicates, credentialed requests, preflight caching, non-clobbering `Vary: Origin` | [CORS](https://0xlorenz.github.io/valk-web/security.html#cors) |
| **Security Headers & CSP** | `security_headers_middleware`, `CspBuilder`, `csp_nonce_middleware` | HSTS, `X-Frame-Options`, COOP/CORP, injection-safe CSP with per-request nonces, `html_escape`, `is_safe_redirect` | [Headers & CSP](https://0xlorenz.github.io/valk-web/security.html#headers-csp) |
| **Rate Limiting** | `rate_limit_middleware`, `RateLimiter` | 16-shard LRU-bounded fixed/sliding window & token bucket (+ burst), weighted costs, IETF `RateLimit-*` headers | [Rate Limit](https://0xlorenz.github.io/valk-web/security.html#rate-limiting) |
| **Compression & Negotiation** | `compress_middleware`, `accepts`, `accepts_language` | `zstd`/`gzip`/`deflate` encoding with ETag weakening, zero-allocation RFC 9110 `Accept*` negotiation | [Compression](https://0xlorenz.github.io/valk-web/http.html#compression) |
| **Asset Caching & ETags** | `etag_middleware`, `conditional_middleware`, `cache_control_middleware` | SHA-256 strong/weak ETags, automatic `304 Not Modified`, `If-Match` `412` preconditions, `Cache-Control` / `no-store` | [Caching](https://0xlorenz.github.io/valk-web/http.html#caching) |
| **Ops, Auth & Edge** | `request_id`, `logger`, `basic`/`bearer_auth`, `body_limit`, `timeout`, `https_redirect`, `trailing_slash` | Request IDs, structured `AccessLogEntry` logs, constant-time auth, `413` caps, cooperative `CancelToken` deadlines, proxy-safe redirects | [Ops & Edge](https://0xlorenz.github.io/valk-web/http.html#ops) |
| **Pipelines & Zero-Copy** | `Pipeline`, `DirectPipeline`, `*_direct_middleware`, `*_view` | Prefix- and predicate-scoped chains plus allocation-free middleware for `http.DirectHandler` | [DirectHandler](https://0xlorenz.github.io/valk-web/http.html#direct-handler) |

## Install

Requires Valk `0.12.0` or newer.

```sh
vman install github.com/0xlorenz/valk-web
```

## Quick Start

Middleware added first runs **outermost** — wire request IDs, logging, limits, headers, CORS, rate limiting, and compression ahead of sessions and CSRF:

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
    return http.Response.html(
        web.html_escape(user + " " + notice) + web.csrf_hidden_input(req)
    )
})

server.add_middleware(web.request_id_middleware())
server.add_middleware(web.logger_middleware())
server.add_middleware(web.body_limit_middleware(web.BodyLimitOptions { max_bytes: 1024 * 1024 }))
server.add_middleware(web.security_headers_middleware())
server.add_middleware(web.cors_middleware(web.CorsOptions {
    allowed_origins: .{ "https://app.example.com" }
    allow_credentials: true
}))
server.add_middleware(web.rate_limit_middleware(web.RateLimitOptions {
    max_requests: 120
    window_seconds: 60
    strategy: web.RateLimitStrategy.sliding_window
    standard_headers: true
}))
server.add_middleware(web.compress_middleware())
server.add_middleware(web.session_middleware(store, web.SessionOptions {
    secret: "change-me-in-production"
}))
server.add_middleware(web.csrf_middleware(web.CsrfOptions {
    secret: "change-me-too"
    check_fetch_metadata: true
}))
```

<details>
<summary><strong>Simple vs. zero-copy APIs</strong></summary>

`valk-web` provides both ergonomic `http.Request` middleware and buffer-reusing / zero-copy APIs for `http.DirectHandler`:

| Area | Simple Ergonomic API | Zero-Copy / Buffer-Reusing API |
| :--- | :--- | :--- |
| Signed cookies | `sign_cookie`, `verify_cookie`, `verify_cookie_any` | `CookieSigner` (`sign_in`, `sign_into`, `verify_in`, `verify_into`) |
| Encrypted cookies | `encrypt_cookie`, `decrypt_cookie`, `decrypt_cookie_any` | `CookieCipher` (`encrypt_in`, `encrypt_into`, `decrypt_in`, `decrypt_into`) |
| Cookie parsing & headers | `parse_cookies`, `format_set_cookie`, `ResponseCookieJar` | `find_cookie_view`, `CookieScanner`, `each_cookie`, `format_set_cookie_into` |
| HTML, CSP & CSRF helpers | `html_escape`, `csrf_hidden_input`, `csrf_meta_tag`, `CspBuilder` | `html_escape_into`, `csrf_hidden_input_into`, `csrf_meta_tag_into`, `CspBuilder.build_into` |
| Negotiation & caching | `accepts`, `accepts_language`, `etag`, `etag_middleware` | `negotiate_*`, `accepts_*_view`, `etag_in`, `etag_into`, `is_not_modified_view`, `precondition_failed_view` |
| Rate limiting | `rate_limit_middleware`, `RateLimiter.check` | Sharded `RateLimiter` (`check_view`, `check_n_view`, `peek_view`), `rate_limit_direct_middleware` |
| Pipelines & handlers | `Middleware`, `apply`, `chain`, `Pipeline` | `DirectMiddleware`, `apply_direct`, `chain_direct`, `DirectPipeline`, `*_direct_middleware`, `apply_*`, `*_view` |

</details>

<details>
<summary><strong>Production security notes</strong></summary>

- **Reverse proxies (`trust_proxy`)**: Only enable `trust_proxy: true` behind a trusted reverse proxy. Use `trusted_proxies`, right-to-left `trusted_hops` (default `1`), or a proxy-overwritten `client_ip_header` (`"CF-Connecting-IP"`, `"X-Real-IP"`) to prevent clients from spoofing leftmost `X-Forwarded-For` addresses.
- **CORS wildcard + credentials**: Avoid combining `allowed_origins: .{ "*" }` with `allow_credentials: true` on authenticated endpoints; use an explicit allowlist or `allow_origin_fn`.
- **Direct `Session.data` mutation**: Mutating `sess.data` directly (instead of `sess.set` / `sess.remove`) does not mark `sess.dirty = true`; set `sess.dirty = true` manually if mutating the map directly.
- **Plain-HTTP local development**: `CookieOptions` defaults to `secure: true`. Pass `cookie: web.CookieOptions.insecure_dev()` when testing on non-localhost plain HTTP addresses where browsers drop `Secure` cookies.

See the full **[Production Security Checklist](https://0xlorenz.github.io/valk-web/security.html#checklist)** for key rotation, session fixation, and host-header redirect guidance.

</details>

## Development

```sh
make test        # Run the test suite
make lint        # Lint with --deny-warnings
make example     # Run the included end-to-end example
make docs        # Regenerate docs/api.md and docs/api-full.md
make site-serve  # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE).
