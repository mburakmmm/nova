# Nova API Reference

## Top-Level Functions

Imported from `nova`:

```nox
import nova
from nova import Response
```

### `nova.get(url: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP GET request.

### `nova.post(url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP POST request with raw text or JSON body.

### `nova.put(url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP PUT request.

### `nova.patch(url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP PATCH request.

### `nova.delete(url: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP DELETE request.

### `nova.head(url: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP HEAD request.

### `nova.options(url: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP OPTIONS request.

### `nova.stream(method: str, url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> StreamResponse`
Sends a request and returns an incremental `StreamResponse`.

### `nova.set_connection_pool(max_idle: int = 32, idle_timeout_ms: int = 90000) -> None`
Configures process-wide HTTP connection pool parameters.

### `nova.idle_connections() -> int`
Returns the count of active idle connections currently held in the pool.

### `nova.download_to_file(url: str, target_path: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> int`
Streams remote response directly to local disk file without whole-body memory buffering. Returns HTTP status code.

### `nova.upload_file(url: str, source_path: str, method: str = "POST", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Streams local disk file directly to remote server without loading file into RAM. Returns Response.

### `nova.post_json(url: str, json_str: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP POST request with `Content-Type: application/json`.

### `nova.post_form(url: str, data: dict[str, str], params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
Sends an HTTP POST request with `Content-Type: application/x-www-form-urlencoded`.

### `nova.safe_client(base_url: str = "", timeout_ms: int = 15000, max_redirects: int = 3, ssrf_policy: SSRFPolicy | None = None, resolver: HostResolver | None = None) -> Client`
Returns a pre-hardened `Client` instance configured for untrusted URLs with active `SSRFPolicy` (blocking private/loopback/metadata ranges), optional DNS `resolver`, `raise_for_status=True`, default 15s timeout, and strict 3-redirect limit.

---

## `Client` Class

```nox
from nova import Client, create_safe_client, Response, StreamResponse, SSRFPolicy, HostResolver
```

### Constructor
`Client(base_url: str = "", raise_for_status: bool = False, timeout_ms: int = -1, max_redirects: int = 5, ssrf_policy: SSRFPolicy | None = None)`

### Factory Functions
- `create_safe_client(base_url: str = "", timeout_ms: int = 15000, max_redirects: int = 3, ssrf_policy: SSRFPolicy | None = None, resolver: HostResolver | None = None) -> Client`: Pre-hardened client for untrusted destinations.

### Configuration Methods
- `set_header(name: str, value: str) -> Client`
- `set_basic_auth(username: str, password: str) -> Client`
- `set_bearer_auth(token: str) -> Client`
- `enable_cookies() -> Client`
- `set_retry_policy(policy: RetryPolicy) -> Client`
- `set_ssrf_policy(policy: SSRFPolicy) -> Client`
- `set_connection_pool(max_idle: int = 32, idle_timeout_ms: int = 90000) -> Client`
- `get_idle_connections() -> int`

### Request Methods
- `get(url: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
- `post(url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
- `put(url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
- `patch(url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
- `delete(url: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
- `head(url: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
- `options(url: str, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
- `post_multipart(url: str, encoder: MultipartEncoder, params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`
- `stream(method: str, url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> StreamResponse`
- `request(method: str, url: str, body: str = "", json: str = "", params: dict[str, str] | None = None, headers: dict[str, str] | None = None, timeout_ms: int = -1) -> Response`

---

## `Response` Class

```nox
from nova import Response
```

### Properties
- `status_code: int`: HTTP status code (e.g. 200, 404).
- `body: str`: Raw response body as string.
- `headers: Headers`: Case-insensitive response headers.
- `url: str`: Final request URL.
- `method: str`: HTTP method used.
- `elapsed_ms: int`: Total request duration in milliseconds.

### Predicates & Helpers
- `is_success() -> bool`: Returns `True` if `200 <= status_code <= 299`.
- `is_redirect() -> bool`: Returns `True` if `300 <= status_code <= 399`.
- `is_client_error() -> bool`: Returns `True` if `400 <= status_code <= 499`.
- `is_server_error() -> bool`: Returns `True` if `500 <= status_code <= 599`.
- `is_error() -> bool`: Returns `True` if `status_code >= 400`.
- `raise_for_status() -> None`: Raises `HttpStatusError` if `status_code >= 400`.
- `json() -> JsonValue`: Parses body using `nox.json.parse()`. Raises `DecodeError` on failure.
- `text() -> str`: Returns body string.
- `bytes() -> Buffer`: Returns raw response body as a binary `Buffer` (preserving embedded NUL and arbitrary byte values).

---

## `StreamResponse` Class

```nox
from nova import StreamResponse
```

### Properties
- `status_code: int`: HTTP status code.
- `headers: Headers`: Case-insensitive headers.
- `url: str`: Request URL.
- `method: str`: HTTP method.
- `is_closed: bool`: Flag indicating if the stream has been closed.

### Methods
- `read_chunk(chunk_size: int = 8192) -> str`: Reads up to `chunk_size` characters as text. Returns `""` on EOF.
- `read_chunk_bytes(chunk_size: int = 8192) -> Buffer`: Reads up to `chunk_size` bytes as a binary `Buffer`. Returns an empty `Buffer` on EOF.
- `iter_bytes(chunk_size: int = 8192) -> list[Buffer]`: Yields all chunks as a list of binary `Buffer` blocks.
- `iter_lines() -> list[str]`: Yields lines split by `\n` (stripping trailing `\r`).
- `read_all() -> str`: Reads all remaining characters until EOF.
- `close() -> None`: Closes the stream and releases the underlying socket.
- `__enter__() -> StreamResponse`: Context manager entry.
- `__exit__(exc_type, exc_val, exc_tb) -> None`: Closes stream automatically upon exiting `with` block.

---

## `nova.transfer` Module

```nox
from nova.transfer import download_file, upload_file, download, upload
```

- `download_file(cli: Client, url: str, target_path: str, params: dict | None = None, headers: dict | None = None, timeout_ms: int = -1) -> int`: Streams directly from socket to file on disk. Returns status code.
- `upload_file(cli: Client, url: str, source_path: str, method: str = "POST", params: dict | None = None, headers: dict | None = None, timeout_ms: int = -1) -> Response`: Streams directly from file on disk to socket.
- `download(url: str, target_path: str, ...) -> int`: Top-level standalone shortcut.
- `upload(url: str, source_path: str, ...) -> Response`: Top-level standalone shortcut.

---

## `SSRFPolicy` Class

```nox
from nova import SSRFPolicy
```

### Constructor
`SSRFPolicy(allow_private: bool = False, allow_loopback: bool = False, allow_link_local: bool = False)`

- `validate_target(url_str: str) -> None`: Validates target host and scheme. Raises `SSRFSecurityError` if the destination targets restricted IP ranges (IPv4/IPv6 private, loopback, link-local, cloud metadata `169.254.169.254`, IPv4-mapped IPv6, or dangerous hostnames).
- `allow_host(host: str) -> SSRFPolicy`: Adds host to explicit allowlist.
- `block_host(host: str) -> SSRFPolicy`: Adds host to explicit blocklist.
- `set_resolver(resolver: HostResolver) -> SSRFPolicy`: Attaches a DNS resolver to validate all resolved IP addresses (fail-closed).
- `set_skip_dns_for_allowlist(skip: bool = True) -> SSRFPolicy`: When `False` (default), allowlisted hostnames also have their resolved IPs validated against private ranges.
- `set_strict_hostnames(enabled: bool = True) -> SSRFPolicy`: Requires all targets to be validated IP literals or explicitly allowed hostnames.

---

## `RetryPolicy` Class

```nox
from nova import RetryPolicy
```

### Constructor
`RetryPolicy(max_retries: int = 0, backoff_factor_ms: int = 100, max_backoff_ms: int = 10000, retry_on_transport_error: bool = True, retry_post: bool = False)`

- `calculate_delay_ms(attempt: int) -> int`: Returns bounded exponential backoff duration.
- `is_status_retryable(status_code: int) -> bool`: Identifies transient status codes (408, 429, 500, 502, 503, 504).

---

## v0.6.0 additions

### `SSRFPolicy`
- `set_resolver(r: HostResolver) -> SSRFPolicy` — validate every resolved IP (fail-closed).
- `set_strict_hostnames(enabled: bool = True) -> SSRFPolicy` — only IP literals and allow-listed hostnames.
- `validate_resolved(url: str, host: str, ips: list[str]) -> None`
- `HostResolver.resolve(host: str) -> list[str]` (subclass), `StaticResolver.add(host, ips)`.
- `parse_ip(host: str) -> IPAddress`, `classify_ip(ip) -> str` (`""`, `loopback`, `link_local`, `private`, `reserved`).

### `StreamResponse` (lazy)
- `read_line() -> str | None`, `for_each_line(handler: LineHandler) -> int`, `for_each_chunk(handler: ChunkHandler, chunk_size: int = 4096) -> int`, `max_line_bytes` (default 1 MiB).

### `CookieJar`
- `add_public_suffix(suffix)`, `purge_expired() -> int`, `now_override_s` (deterministic clock); `Cookie.expires`, `Cookie.same_site`.

### `Headers`
- `set_multi(name, values)`, `get_all(name) -> list[str]`; `response_headers_from_dict(d)`.

### `RetryPolicy`
- `set_jitter(mode: str)` (`"none"`, `"full"`, `"equal"`), `next_delay_ms(attempt)`, `jittered_delay_ms(attempt, sample_permille)`; `parse_retry_after_ms(value, now_s)`.

### Transport injection
- `Transport` (base), `TransportAdapter` (nox.http), `MockTransport` (`add_response`, `add_error`, `route`, `requests`, `uploads`, `last_upload`), `Client.set_transport(t)`.
- `Client.connection_pool_scope() -> str` — always `"process"`.

---

## v0.7.0 additions

### HTTP/3 (QUIC / Alt-Svc)
- `Client.set_http3(enabled: bool) -> Client`, `nova.set_http3(enabled: bool) -> None` — enables process-wide Alt-Svc HTTP/3 discovery for HTTPS requests (transparent TCP fallback if UDP/OpenSSL 3.5 unavailable).
- `Client.http3_scope() -> str` — returns `"process"`.

### Streaming Request Uploads (`UploadStream`)
- `Client.stream_upload(method, url, content_length=-1, params=None, headers=None, timeout_ms=-1) -> UploadStream`
- `nova.stream_upload(method, url_target, content_length=-1, params=None, headers_dict=None, timeout_ms=-1) -> UploadStream`
- `UploadStream`: `write(chunk: str)`, `write_bytes(buf: Buffer)`, `finish() -> Response`, `finish_stream() -> StreamResponse`, `close()`, `with ... as up:` context manager, `bytes_sent: int`. Validates `POST`/`PUT`/`PATCH` methods and exact fixed `content_length` bounds (`EncodeError`).

### Protected Cross-Platform Content Codecs (`codec.nox` + Desktop `brotli_codec.nox`)
- Pure-Nox Core (desktop, WASM, iOS, Android): `ContentDecoder`, `FallbackContentDecoder`, `decode_response_with(resp, decoder, from_nox_http_transport=True)`, `Client.set_content_decoder(decoder, advertise_accept_encoding=False)`.
- Opt-in Desktop (`nox.brotli`, `noxclibs.a`): `brotli_codec.BrotliDecoder(max_output_bytes=67108864)`, `brotli_codec.decompress_brotli(data, max_output_bytes)`, `brotli_codec.decompress_response(resp)`, `brotli_codec.is_brotli_supported()`.

### Unified Fast JSON Adapter (`json_adapter.nox` + Desktop `yyjson_adapter.nox`)
- Pure-Nox Core (desktop, WASM, iOS, Android): `JsonDocument`, `NoxJsonDocument`, `JsonReader`, `NoxJsonReader` (`parse`, `parse_response`, `get`, `get_str`, `get_int`, `get_float`, `get_bool`, `has`, `array_len`, `array_get`, `dump`, `dump_pretty`).
- Opt-in Desktop (`nox.yyjson`, `noxclibs.a`): `yyjson_adapter.YyJsonDocument`, `yyjson_adapter.YyJsonReader(relaxed=False, json5=False)`, `yyjson_adapter.parse_yyjson(raw, relaxed, json5)`, `yyjson_adapter.parse_yyjson_response(resp, relaxed, json5)`, `yyjson_adapter.is_yyjson_supported()`.

---

## v0.7.1 additions

### Full PSL Prevailing-Rule Engine (`psl.nox` & `cookies.nox`)
- `psl.public_suffix(domain_in, extras=None) -> str` — computes effective TLD (eTLD) across exact, `*.` wildcard, and `!` exception rules.
- `psl.is_public_suffix_with_extras(domain_in, extras) -> bool` — prevailing-rule suffix check combining embedded Mozilla PSL with `CookieJar` runtime rules (`"*.tld"`, `"!host.tld"`, `"exact.tld"`).

### Streaming Lifecycle & Unified Pipeline (`client.nox` & `stream.nox`)
- `Client.stream()` now follows redirects (with cross-origin `Authorization`/`Cookie` stripping and intermediate stream closure), retries transient failures, extracts `Set-Cookie`, and guarantees `StreamResponse.close()` if `raise_for_status()` throws.
- `UploadStream.finish()` / `finish_stream()` now synchronize `Set-Cookie` into `Client.cookies`, apply `Client.content_decoder` (e.g. `BrotliDecoder`), and close the stream deterministically on exceptions.

### SSRF & idempotent retry hardening
- `SSRFPolicy.set_require_dns_or_allowlist(enabled=True)` and `create_safe_client(..., require_dns_or_allowlist=False)` / `nova.safe_client(..., require_dns_or_allowlist=False)`.
- `RetryPolicy(..., retry_put_delete=True)` — retries RFC 9110 idempotent `PUT` and `DELETE` methods alongside `GET`/`HEAD`/`OPTIONS` by default (`POST` remains opt-in).

---

## v0.8.0 additions (Nox v2.2.38 Parity)

### SSRF IP Pinning, `NoxDnsResolver` & Custom CA TLS
- `NoxDnsResolver(timeout_ms=3000, doh_url="")` — `HostResolver` backed by `nox.dns.resolve` (`SSRFSecurityError` chains underlying `DnsError` cause).
- `SSRFPolicy.set_pin_resolved_ip(enabled=True) -> SSRFPolicy`, `SSRFPolicy.validate_and_pin(target_url) -> str` — resolves, canonicalizes, and pins verified `connect_ip` on `Request` (initial hop and every redirect hop).
- `Client.set_ca_file(ca_path: str) -> Client` — strict custom PEM CA bundle for buffered requests (never disables hostname/cert verification; `stream()`/`stream_upload()` raise `UnsupportedFeatureError`).
- `Client.set_allow_https_downgrade(allow: bool = True) -> Client` — `create_safe_client` / `nova.safe_client` set `allow_https_downgrade=False` (`use_system_dns=True`, `pin_dns=True`) by default to block `https -> http` redirect downgrades.

### Per-Client Private Connection Pools & Lifecycle (`nox.http.Pool`)
- `Client.enable_private_pool(max_idle=32, idle_timeout_ms=90000) -> Client` — isolates connections into an independent per-Client `nox.http.Pool` (`Client.connection_pool_scope()` returns `"client"`).
- `Client.close() -> None`, `Client.__enter__() -> Client`, `Client.__exit__() -> None` (`with Client(...) as cli:`).

### Lazy Stream Generators (`Iterator[str]`) & Zero-Alloc JSON Cursors
- `StreamResponse.lines() -> Iterator[str]` and `StreamResponse.chunks(chunk_size=4096) -> Iterator[str]` — lazy `yield` generators (`for line in stream.lines():`).
- `NoxJsonDocument` internally uses `nox.json.pos_*` cursor APIs (`pos_find`, `pos_kind`, `pos_str`, `pos_int`, `pos_number`, `pos_bool`, `pos_len`, `pos_at`, `pos_dump`) for faster pure-Nox JSON parsing/traversal across Desktop, WASM, and mobile.
- Error cause preservation via `raise ... from e` (`Exception.cause`) across `TransportAdapter`, `UploadStream`, `NoxDnsResolver`, `NoxJsonDocument`, `NoxJsonReader`, `BrotliDecoder`, and `YyJsonDocument`/`YyJsonReader`.
- Compile-time `__all__` API hygiene enforced on internal modules (`ssrf`, `url`, `headers`, `cookies`, `psl`).

---

## v0.9.0 additions (Nox v2.2.194 Parity)

### Immutable Builtin `bytes` API (`response.nox`, `stream.nox`, `client.nox`, `nova.nox`)
- `Response.content() -> bytes` — zero-ambiguity immutable binary body view alongside legacy `Response.bytes() -> Buffer`.
- `StreamResponse.read_chunk_raw(chunk_size=4096) -> bytes` and `StreamResponse.chunks_bytes(chunk_size=4096) -> Iterator[bytes]`.
- `UploadStream.write_raw(data: bytes) -> None`.
- `Client.post_bytes(url_or_path, data: bytes, content_type="application/octet-stream", ...)` / `nova.post_bytes(...)` and `Client.put_bytes(...)` / `nova.put_bytes(...)`.

### Portable Compression, Checksums & Binary Helpers (`codec.nox`, `nova.nox`)
- `bytes_to_wire_str(data: bytes) -> str`, `wire_str_to_bytes(data: str) -> bytes`.
- `compress_gzip(data: bytes) -> bytes`, `decompress_gzip(data: bytes) -> bytes` (backed by `nox.gzip`).
- `compress_deflate(data: bytes) -> bytes`, `decompress_deflate(data: bytes) -> bytes` (RFC 1950 zlib + RFC 1951 raw deflate fallback via `nox.zlib`).
- `crc32_bytes(data: bytes, prev=0) -> int`, `adler32_bytes(data: bytes, prev=1) -> int`.
- `FallbackContentDecoder` now natively supports `gzip` and `deflate` across Desktop, WASM, and mobile (`br` still raises explicit `UnsupportedFeatureError`).
- `nova.nox` facade and `codec.nox` enforce compile-time `__all__` export lists (`v2.2.63`); `Response.json()` chains `JsonError` cause (`from e`) including clear `nesting depth exceeds 32` errors (`v2.2.152`).
