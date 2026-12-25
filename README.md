# valk-web

Production-ready HTTP middleware and security utilities in pure Valk — cookies, sessions, CSRF, CORS, CSP, rate limiting, compression, caching, and zero-copy pipelines with zero external dependencies and zero `@unsafe` blocks.

**[Documentation](https://0xlorenz.github.io/valk-web/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-web/tutorial.html) · [Cookbook](https://0xlorenz.github.io/valk-web/gallery.html) · [API Reference](docs/api.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-web
```

## Quick start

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

Want to build a hardened web service from scratch? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-web/tutorial.html)**.

## Highlights

- **Signed & encrypted cookies** — HMAC-SHA256 (`CookieSigner`) and AES-256-GCM (`CookieCipher`) with AAD binding, zero-downtime key rotation (`fallback` keys + `needs_rekey`), fluent `CookieOptions`, and deduplicating `ResponseCookieJar`.
- **Pluggable & stateless sessions** — Lazy-allocated `Session` with typed helpers (`get_int`, `get_bool`, `get_json[T]`), one-time flash messages, idle + absolute timeouts, and `MemorySessionStore`, atomic `FileSessionStore`, stateless `CookieSessionStore`, or custom `SessionStore` backends.
- **Defense-in-depth security** — CSRF (`double_submit`, `synchronizer`, and cookie-less Fetch Metadata), spec-compliant CORS with non-clobbering `Vary: Origin`, security headers, `CspBuilder` + per-request `csp_nonce_middleware`, `html_escape`, and `is_safe_redirect`.
- **Sharded rate limiting** — 16-shard LRU-bounded `RateLimiter` (`fixed_window`, `sliding_window`, `token_bucket` with burst), weighted costs, IETF `RateLimit-*` & legacy headers, and custom `RateLimitStore` support.
- **Compression, negotiation & caching** — `compress_middleware` (`zstd`, `gzip`, `deflate`), RFC 9110 `accepts` / `accepts_language` / `accepts_encoding`, SHA-256 ETags, automatic `304 Not Modified`, and `If-Match` `412` preconditions.
- **Composable & zero-copy pipelines** — Request IDs, structured access logging, Basic/Bearer auth, timeouts with `sync.CancelToken`, body limits, trailing-slash & HTTPS redirects — composable via `Pipeline` or zero-copy `DirectPipeline` for `http.DirectHandler`. See the **[Cookbook](https://0xlorenz.github.io/valk-web/gallery.html)**.

<details>
<summary><strong>Simple vs. high-performance APIs</strong></summary>

`valk-web` provides two safe API tiers side by side:

| Area | Simple Ergonomic API | High-Performance Zero-Copy / Buffer-Reusing API |
| :--- | :--- | :--- |
| Signed cookies | `sign_cookie`, `verify_cookie`, `verify_cookie_any` | `CookieSigner` (`sign_in`, `sign_into`, `verify_in`, `verify_into`, pre-normalized keys + rotation) |
| Encrypted cookies | `encrypt_cookie`, `decrypt_cookie`, `decrypt_cookie_any` | `CookieCipher` (`encrypt_in`, `encrypt_into`, `decrypt_in`, `decrypt_into`, rotation) |
| Cookie parsing & formatting | `parse_cookies`, `format_set_cookie`, `ResponseCookieJar` | `find_cookie_view`, `CookieScanner`, `each_cookie`, `format_set_cookie_into` |
| HTML, CSP & CSRF helpers | `html_escape`, `csrf_hidden_input`, `csrf_meta_tag`, `CspBuilder` | `html_escape_into`, `csrf_hidden_input_into`, `csrf_meta_tag_into`, `CspBuilder.build_into` |
| Content negotiation & caching | `accepts`, `accepts_language`, `accepts_encoding`, `etag`, `etag_middleware` | `negotiate_*`, `accepts_*_view`, `etag_in`, `etag_into`, `is_not_modified_view`, `precondition_failed_view` |
| Rate limiting | `rate_limit_middleware`, `RateLimiter.check` | Sharded `RateLimiter` (`check_view`, `check_n_view`, `peek_view`), `rate_limit_direct_middleware` |
| DirectHandler servers | `Middleware`, `apply`, `chain`, `Pipeline` | `DirectMiddleware`, `apply_direct`, `chain_direct`, `DirectPipeline`, `*_direct_middleware`, `apply_*`, `*_view` |

</details>

<details>
<summary><strong>Security notes</strong></summary>

- **Reverse proxies (`trust_proxy`)**: Only set `trust_proxy: true` when deployed behind a trusted reverse proxy. Counting from the right with `trusted_hops` (default `1`), setting `trusted_proxies`, or using an overwritten `client_ip_header` (such as `"CF-Connecting-IP"` or `"X-Real-IP"`) prevents clients from spoofing leftmost `X-Forwarded-For` addresses.
- **CORS wildcard + credentials**: Avoid combining `allowed_origins: .{ "*" }` with `allow_credentials: true` on authenticated endpoints, as it reflects any untrusted origin with credentials. Use an explicit origin allowlist or `allow_origin_fn`.
- **Direct `Session.data` mutation**: Mutating `sess.data` directly (instead of calling `sess.set` / `sess.remove`) does not automatically mark `sess.dirty = true`; set `sess.dirty = true` manually if you mutate `sess.data` directly.
- **Plain-HTTP local development**: `CookieOptions` defaults to `secure: true`. Pass `cookie: web.CookieOptions.insecure_dev()` (or `web.CookieOptions { secure: false }`) when testing on non-localhost plain HTTP addresses where browsers drop `Secure` cookies.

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
