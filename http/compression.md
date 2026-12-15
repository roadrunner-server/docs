# HTTP - Response compression

In RoadRunner v3.5.0 and later, the `compression` middleware reads the client's [Accept-Encoding](https://www.rfc-editor.org/rfc/rfc9110.html#section-12.5.3) header once. It selects one encoding for each eligible HTTP response: Zstandard (`zstd`), Brotli (`br`) or gzip (`gzip`). It does not decompress request bodies.

## Configuration

Add `compression` to `http.middleware` to enable all three encodings. Put it before `static` or `sendfile` to compress eligible file responses. See [middleware order](http.md#middleware-order).

{% code title=".rr.yaml" %}

```yaml
version: "3"

http:
  address: 127.0.0.1:8080
  middleware: [ "compression" ]
```

{% endcode %}

By default, RoadRunner prefers `zstd`, then `br`, then `gzip` when the client gives them equal quality values. To change this order or enable only some encodings, set `http.compression.encodings`:

{% code title=".rr.yaml" %}

```yaml
version: "3"

http:
  address: 127.0.0.1:8080
  middleware: [ "compression" ]
  compression:
    encodings: [ "br", "zstd" ]
```

{% endcode %}

This example disables gzip. An empty list, a duplicate name or an unknown encoding causes a startup error.

## Encoding selection

RoadRunner selects the enabled encoding with the highest positive quality value (`q`). An omitted `q` means `1`. A value of `0` excludes that encoding. If the client repeats a name, the first value for that name applies. A wildcard (`*`) applies only to names that the client omits.

For a response that RoadRunner can compress, the example above gives these results:

| `Accept-Encoding` | Result | Reason |
| --- | --- | --- |
| `gzip, zstd, br` | `Content-Encoding: br` | `br` comes first in the configured list. |
| `br;q=0.5, zstd` | `Content-Encoding: zstd` | The client gives `zstd` a higher quality value. |
| `br;q=0, *` | `Content-Encoding: zstd` | The client excludes `br`. |
| `gzip` | Uncompressed | The list excludes `gzip`. |

If the header is absent or no enabled encoding matches, RoadRunner passes the response through without compression.

## Migration from gzip and zstd

Replace `gzip`, `zstd` or both in `http.middleware` with a single `compression` entry. The default bundle logs `requested middleware does not exist` and skips each old name.

| Encodings to keep | `http.compression.encodings` |
| --- | --- |
| gzip only | `[ "gzip" ]` |
| Zstandard only | `[ "zstd" ]` |
| Zstandard and gzip, with Zstandard first for equal values | `[ "zstd", "gzip" ]` |
| All three encodings | Omit the setting. |

For a custom build, replace the standalone plugins with [roadrunner-server/compression](https://github.com/roadrunner-server/compression). The plugin uses pure Go and supports `CGO_ENABLED=0`.

## Response headers and streaming

- The middleware adds `Vary: Accept-Encoding`. When it compresses a response, it sets `Content-Encoding` and removes the original `Content-Length`, `Accept-Ranges` and `ETag`.
- It skips `HEAD` requests, empty bodies, partial responses, responses with `Content-Encoding` and excluded media types such as `image/jpeg`.
- It preserves the original body for `Content-Digest` and `Repr-Digest` headers. For a digest or `ETag` trailer, send both the `Trailer` declaration and the matching field value before the first body write to prevent compression.
- The normal minimum size is 1,024 bytes. If the worker omits `Content-Length`, a flush can start compression below this limit. Middleware that buffers the response, such as `sendfile`, can prevent these flushes. See [HTTP response streaming](resp-streaming.md).

For [OpenTelemetry tracing](http.md#tracing), put `otel` before `compression`.
