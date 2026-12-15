# HTTP - JWT Authentication

The `jwt` middleware verifies JSON Web Tokens (JWT) on incoming HTTP requests before they reach downstream middlewares or PHP workers. It validates JWS signatures, enforces standard token claims, and propagates verified claims to PHP as PSR-7 request attributes or verified HTTP headers.

## Availability

The default RoadRunner build includes [JWT middleware v6.0.1](https://github.com/roadrunner-server/jwt/releases/tag/v6.0.1) starting with [RoadRunner v3.4.0](../releases/v3-4-0.md). For a [custom Velox build](../customization/build.md), include `github.com/roadrunner-server/jwt/v6` under `[plugins.jwt]`.

## Configuration

Add `jwt` to `http.middleware`. Configure its settings under `http.jwt`:

{% code title=".rr.yaml" %}

```yaml
version: "3"

server:
  command: "php worker.php"
  relay: pipes

http:
  address: "127.0.0.1:8080"
  middleware: ["headers", "jwt"]
  jwt:
    algorithms: ["RS256"]
    jwks_uri: "https://auth.example.com/.well-known/jwks.json"
    jwks_refresh_interval: 1h
    jwks_timeout: 5s
    jwks_unknown_kid_rate_limit: 5m
    sources:
      - header: "Authorization"
        prefix: "Bearer "
    strip_token: false
    issuers: ["https://auth.example.com"]
    audiences: ["https://api.example.com"]
    types: ["at+jwt", "JWT"]
    leeway: 30s
    require_exp: true
    require_nbf: false
    require_sub: false
    mode: required
    include_paths: ["/api/**"]
    skip_paths: ["/api/health", "/api/login"]
    skip_methods: ["OPTIONS"]
    claims_attribute: "jwt_claims"
    attributes:
      jwt_sub: "sub"
      jwt_role: "realm_access.role"
```

{% endcode %}

| Field | Default | Meaning |
| --- | --- | --- |
| `algorithms` | Required | Non-empty list of allowed JWS algorithms (`HS256/384/512`, `RS256/384/512`, `PS256/384/512`, `ES256/384/512`, `EdDSA`). `none` is rejected. |
| `secret` | Empty | Shared HMAC secret for `HS*` algorithms. Mutually exclusive with other key sources. |
| `secret_base64` | `false` | Decode `secret` with standard Base64 when `true`. Requires `secret`. |
| `public_key` | Empty | Inline PEM `PUBLIC KEY`, `RSA PUBLIC KEY`, or X.509 `CERTIFICATE` for asymmetric verification. |
| `public_key_file` | Empty | File path to a PEM public key or X.509 certificate. |
| `jwks_file` | Empty | File path to a local RFC 7517 JWK Set JSON file. |
| `jwks_uri` | Empty | Remote HTTP or HTTPS JWK Set URL. Supports asymmetric algorithms only. |
| `jwks_refresh_interval` | `1h` | Background refresh interval when `jwks_uri` is set. |
| `jwks_timeout` | `5s` | HTTP timeout for `jwks_uri` requests. |
| `jwks_unknown_kid_rate_limit` | `5m` | Minimum interval between remote refreshes triggered by unknown `kid` headers. |
| `jwks_root_ca` | Empty | PEM CA certificate bundle for private HTTPS `jwks_uri` endpoints. |
| `sources` | `Authorization: Bearer ` | Ordered list of `header` (`prefix` optional), `cookie`, or `query` token locations. |
| `strip_token` | `false` | Remove only the matched credential from the request before forwarding downstream. |
| `issuers` | Empty | Optional allow-list of expected `iss` claim values. |
| `audiences` | Empty | Optional allow-list of expected `aud` claim values (at least one must match). |
| `types` | Empty | Optional case-insensitive allow-list of expected JOSE `typ` header values. |
| `leeway` | `0s` | Non-negative clock skew tolerance for `exp`, `nbf`, and `iat` checks. |
| `require_exp` | `true` | Require the `exp` claim on every token. |
| `require_nbf` | `false` | Require the `nbf` claim on every token (`nbf` is still checked when present). |
| `require_sub` | `false` | Require a non-empty `sub` claim on every token. |
| `mode` | `required` | Set `required` to reject missing tokens with `401`, or `optional` to pass missing tokens unauthenticated. |
| `include_paths` | Empty | Optional `doublestar` glob patterns starting with `/` matched against `path.Clean(r.URL.Path)`. |
| `skip_paths` | Empty | Optional `doublestar` glob patterns starting with `/` that bypass JWT checks (`skip_paths` overrides `include_paths`). |
| `skip_methods` | `["OPTIONS"]` | Uppercase HTTP methods that bypass JWT checks. Set `skip_methods: []` to protect all methods. |
| `claims_attribute` | `"jwt_claims"` | PSR-7 attribute receiving deterministic JSON claims. Set `""` to disable. |
| `attributes` | Empty | Map of lowercase PSR-7 attribute names (`^[a-z0-9_.-]+$`) to JWT claim paths. |
| `headers` | Empty | Map of HTTP header names to JWT claim paths. Configured headers are stripped on every incoming request first. |

An absent `http.jwt` section disables the plugin. Invalid settings fail server startup. A configured `http.jwt` section has no effect unless `"jwt"` appears in `http.middleware`.

## Key Sources

Configure exactly one of `secret`, `public_key`, `public_key_file`, `jwks_file`, or `jwks_uri`. For `public_key` and `public_key_file`, RoadRunner verifies at startup that the key type and ECDSA curve (`P-256`, `P-384`, `P-521`) match every entry in `algorithms` to prevent algorithm confusion.

For `jwks_uri`, RoadRunner fetches the initial key set during startup and stops startup when the initial fetch fails. A background ticker refreshes the key set on `jwks_refresh_interval`, and an unknown `kid` triggers one rate-limited refresh bounded by `jwks_unknown_kid_rate_limit`. Symmetric `HS*` algorithms are forbidden with `jwks_uri`.

## Token Extraction And Stripping

The middleware checks `sources` in listed order and stops after selecting the first source that carries a credential. When a selected source contains a duplicate, empty, or invalid token, RoadRunner returns `401 Unauthorized` instead of falling through to later sources.

When a custom `header` source omits `prefix`, the middleware reads the trimmed header value directly. For `header` sources with a `prefix` (such as `Bearer `), prefix matching is case-insensitive and non-matching schemes (such as `Authorization: Basic ...`) count as absent.

{% hint style="warning" %}
Query parameter tokens can appear in reverse-proxy logs and `Referer` headers. When you enable `cookie` extraction for browser requests, add CSRF protection (`SameSite` cookies, origin checks, or anti-CSRF tokens) on state-changing routes.
{% endhint %}

When `strip_token: true` is set, RoadRunner removes only the matched header, cookie, or query parameter before calling downstream middlewares or PHP workers while keeping unrelated cookies and query parameters intact.

## Route Scoping And Modes

The middleware checks `skip_methods` first, then cleans the request URL path with `path.Clean` so traversal paths such as `/api/public/../secret` normalize to `/api/secret` before matching. Paths matching `skip_paths` bypass token checks even when they also match `include_paths`.

- `mode: required`: Rejects requests without a token using `401 Unauthorized` with `WWW-Authenticate: Bearer`.
- `mode: optional`: Passes requests without a token downstream without setting JWT attributes or claim headers. Invalid or expired tokens still fail with `401 Unauthorized` and `WWW-Authenticate: Bearer error="invalid_token"`.

## Claim Propagation To PHP

By default, RoadRunner serializes the verified claims map into deterministic JSON in the `jwt_claims` PSR-7 attribute and resolves each key in `attributes` by checking exact top-level claim names (such as URL claim keys) before walking dot-separated nested objects.

{% code title="worker.php" %}

```php
<?php

$claimsJson = $request->getAttribute('jwt_claims');
$claims = is_string($claimsJson) ? json_decode($claimsJson, true, 512, JSON_THROW_ON_ERROR) : null;
$sub = $request->getAttribute('jwt_sub');
```

{% endcode %}

Because RoadRunner passes one string per PSR-7 attribute (`array_shift` in `spiral/roadrunner-http`), scalars and `json.Number` integers become strings, scalar arrays join with commas, and objects serialize to deterministic JSON. RoadRunner's YAML loader lowercases map keys, so configure `attributes` keys in lowercase. The `rr_parsed_body` attribute name is reserved by RoadRunner.

When you configure `headers`, RoadRunner deletes every target header name from every incoming request (including skipped and optional routes) before verifying tokens or writing verified claim values, preventing client header spoofing. Values containing invalid HTTP header control characters are dropped before setting headers.

## Responses And Metrics

| Condition | Response |
| --- | --- |
| Valid token, skipped method/path, or anonymous `optional` request | Forwarded downstream with spoofed headers removed. |
| Missing token in `required` mode | `401 Unauthorized` with `WWW-Authenticate: Bearer` and `Cache-Control: no-store`. |
| Malformed, expired, or invalid token | `401 Unauthorized` with `WWW-Authenticate: Bearer error="invalid_token"` and `Cache-Control: no-store`. |

Rejected HEAD requests omit the response body. Verification error details stay in RoadRunner debug logs and never appear in HTTP response bodies. See [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750), [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519), and [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725).

When the `metrics` plugin is active, `jwt` exports `rr_http_jwt_requests_total` with a `status` label (`valid`, `skipped`, `anonymous`, `rejected`).

## Middleware Order

Requests run through `http.middleware` from left to right. Place `headers` before `jwt` so CORS preflight requests succeed, and place `jwt` before `rate_limiter` when per-user rate limits read a verified claim header:

{% code title=".rr.yaml" %}

```yaml
http:
  middleware: ["otel", "proxy_ip_parser", "headers", "http_metrics", "jwt", "rate_limiter"]
  jwt:
    algorithms: ["RS256"]
    jwks_uri: "https://auth.example.com/.well-known/jwks.json"
    headers:
      X-Auth-Sub: "sub"
  rate_limiter:
    key: header
    header: X-Auth-Sub
    rate: 60
    interval: 1m
    burst: 10
```

{% endcode %}

When `otel` runs before `jwt`, the `jwt` middleware creates an internal child span named `jwt` and ends it before forwarding the request or returning `401`.
