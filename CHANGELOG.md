# Changelog

All notable changes to **Nova** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.9.1] - 2026-12-08

### Performance — P0 + P1 Hot-Path Optimizations (Benchmarked on `noxc 2.2.194 --release`)
- **Domain-Indexed `CookieJar` (`cookies.nox`)**: Added `by_domain` bucket lookup, pre-normalized `Cookie.domain_norm`, hoisted `now_s()` clock lookup, and `nox.strings.join(parts, "; ")` header formatting while keeping `CookieJar.cookies` synchronized (`6.3x` faster across 10 domains with 500 cookies; `1.51x` faster single-domain).
- **Single-Pass `FallbackContentDecoder` (`codec.nox`)**: Removed redundant intermediate `bytes` / `list[int]` roundtrip on `gzip` and `deflate` decoding (`4.67x` faster `gzip`, `3.50x` faster `deflate` at 64 KiB).
- **Linear Streaming Accumulation (`stream.nox`)**: Replaced O(N²) string concatenation in `StreamResponse.read_all()` and multi-chunk `read_line()` with chunk list buffering + `nox.strings.join()` (`26x` faster 128 KiB single-line reads).
- **Fast `Headers.clone()`, `normalize_path()` & `MultipartEncoder.build()` (`headers.nox`, `url.nox`, `multipart.nox`)**:
  - `Headers.clone()` copies pre-validated internal dicts directly without re-running RFC 7230 byte checks or lowercasing; `validate_header_entry()` uses `nox.strings.byte_len()`.
  - `normalize_path()` fast-paths clean paths, uses `stack.pop()`, and joins segments with `nox.strings.join()`.
  - `MultipartEncoder.build()` accumulates parts in a list and joins once cleanly.

## [0.9.0] - 2026-12-06

### Added & Upgraded — Nox v2.2.194 Parity (Builtin `bytes`, Portable `nox.zlib` & Facade `__all__`)
- **Builtin `bytes` Binary APIs (`response.nox`, `stream.nox`, `client.nox`, `nova.nox`)**:
  - Added immutable `Response.content() -> bytes` (preserving embedded `\x00` and non-UTF-8 bytes alongside `Response.bytes() -> Buffer`).
  - Added `StreamResponse.read_chunk_raw() -> bytes`, lazy binary generator `StreamResponse.chunks_bytes() -> Iterator[bytes]`, and `UploadStream.write_raw(data: bytes)`.
  - Added `Client.post_bytes()`, `Client.put_bytes()`, and top-level `nova.post_bytes()`, `nova.put_bytes()`.
- **Portable Compression, Checksums & Codec Upgrade (`codec.nox`, `nova.nox`)**:
  - Upgraded `FallbackContentDecoder` (`WASM`, `mobile`, and `Desktop`) to natively decode `gzip` and both RFC 1950 / RFC 1951 `deflate` via `nox.gzip` and `nox.zlib` (`BrotliDecoder` remains opt-in desktop for `br`).
  - Exported `bytes_to_wire_str`, `wire_str_to_bytes`, `compress_gzip`, `decompress_gzip`, `compress_deflate`, `decompress_deflate`, `crc32_bytes`, and `adler32_bytes`.
- **Facade `__all__` & Error Cause Hardening (`nova.nox`, `codec.nox`, `response.nox`)**:
  - Enforced compile-time `__all__` export lists (`v2.2.63`) on `nova.nox` facade and `codec.nox`.
  - Chained underlying `JsonError` cause (`from e`) in `Response.json()`, surfacing `v2.2.152` explicit `"nesting depth exceeds 32"` failures in `DecodeError.cause`.
- **Tests, Supply Chain & CI**:
  - Added `bytes_zlib_codec_test.nox` (using `nox.test.assert_false` and verified on `wasm32-wasi`) and deterministic local server test `binary_bytes_transfer_test.nox` (`48 passed, 0 failed`).
  - Updated `.github/workflows/ci.yml` to `NOX_VERSION: v2.2.194`, added `bytes_zlib_codec_test.nox` WASM check and `NO_PROXY: 127.0.0.1,localhost` for loopback test safety, bumped `User-Agent` to `Nova/0.9.0` and `nox.json` to `0.9.0`, and regenerated `sbom.cdx.json`.

## [0.8.0] - 2026-11-19

### Added & Hardened — Nox v2.2.38 Parity (Pure-Nox WASM/Mobile Compatible)
- **SSRF DNS Pinning & Custom CA TLS (`ssrf.nox`, `request.nox`, `transport.nox`, `client.nox`, `nova.nox`)**:
  - Added `NoxDnsResolver(timeout_ms=3000, doh_url="")` backed by `nox.dns.resolve` (system DNS on desktop/mobile; explicit DoH on WASM).
  - Added `SSRFPolicy.set_pin_resolved_ip()` and `validate_and_pin()`, plus `Request.connect_ip` and `Request.ca_file` propagation across initial requests and every redirect hop (`nox.http.request(..., connect_ip=..., ca_file=...)`).
  - Added `Client.set_ca_file(ca_path)` for strict PEM CA verification on buffered HTTP/HTTPS requests (no insecure TLS opt-out), and explicit `UnsupportedFeatureError` guards when `ca_file` or `pin_resolved_ip` is used with `stream()` or `stream_upload()`.
  - Updated `create_safe_client()` / `nova.safe_client()` to enable `NoxDnsResolver`, `pin_resolved_ip=True`, and `allow_https_downgrade=False` (blocking `https -> http` redirect downgrades with `SSRFSecurityError`) by default.
- **Per-Client Isolated Connection Pools (`transport.nox`, `client.nox`)**:
  - Added `Client.enable_private_pool(max_idle=32, idle_timeout_ms=90000)` backed by `nox.http.Pool` (`new_pool`), per-client `connection_pool_scope() -> "client"`, `Client.close()`, and `with Client(...) as cli:` context manager cleanup.
- **Lazy `Iterator[str]` Stream Generators (`stream.nox`)**:
  - Added genuine lazy `StreamResponse.lines() -> Iterator[str]` and `StreamResponse.chunks(chunk_size=4096) -> Iterator[str]` generator methods using `yield` while preserving `max_line_bytes` enforcement and `wasm32-wasi` compatibility.
- **Zero-Alloc JSON Cursors & Error Cause Preservation (`json_adapter.nox`, `errors.nox`, `brotli_codec.nox`, `yyjson_adapter.nox`, `stream.nox`, `transport.nox`)**:
  - Upgraded `NoxJsonDocument` to traverse documents using `nox.json.pos_*` cursor primitives when backed by parsed payloads.
  - Fixed `NovaError` hierarchy in `errors.nox` to invoke `super().__init__(message)` without shadowing `Exception.message`, and chained root causes via `raise ... from e` (`Exception.cause`) across transport, DNS, JSON, Brotli, and stream errors.
- **Compile-Time `__all__` API Hygiene**: Added explicit `__all__` export lists to `ssrf.nox`, `url.nox`, `headers.nox`, `cookies.nox`, and `psl.nox` hiding internal `_` helpers.
- **Tests, Supply Chain & CI**:
  - Added 5 new test suites (`ssrf_pinning_downgrade_test.nox`, `stream_generators_and_causes_test.nox`, `multi_set_cookie_test.nox`, `private_pool_test.nox`, `tls_custom_ca_connect_ip_test.nox` with deterministic local TLS fixture) bringing total tests to `46 passed, 0 failed`.
  - Updated `.github/workflows/ci.yml` to `NOX_VERSION: v2.2.38`, bumped `User-Agent` to `Nova/0.8.0` and `nox.json` to `0.8.0`, and regenerated `sbom.cdx.json` with `noxc 2.2.38`.

## [0.7.1] - 2026-11-16

### Security & Correctness Hardening (external audit of v0.7.0)
- **Full Mozilla PSL Prevailing-Rule Engine (P0 — `psl.nox`, `cookies.nox`, `scripts/update_psl.py`)**:
  - Updated `scripts/update_psl.py` to stop skipping `*` and `!` entries and emit exact (`8,692`), wildcard (`314` `*.X`), and exception (`8` `!Y`) rule tables into `psl.nox`.
  - Implemented Mozilla PSL prevailing-rule evaluation (`!` exception > exact / `*.` wildcard > implicit `*` single-label fallback), `psl.public_suffix()` (eTLD lookup), and runtime wildcard/exception support in `CookieJar.add_public_suffix()`.
- **SSRF DNS Fail-Closed Boundary Option (P0 — `ssrf.nox`, `client.nox`, `nova.nox`)**:
  - Added `SSRFPolicy.set_require_dns_or_allowlist()` and `create_safe_client(..., require_dns_or_allowlist=False)` / `nova.safe_client(...)` so resolver-free deployments can fail closed on unverified public hostnames while runtime IP-pinning remains tracked in `NOX_LIMITATIONS.md` §14.
- **Streaming Lifecycle Cleanup & `CookieJar`/`ContentDecoder` Sync (P1 — `stream.nox`, `client.nox`, `mock_transport.nox`)**:
  - `Client.stream()` now closes opened `StreamResponse` instances deterministically if `raise_for_status()` throws or if cookie/redirect handling fails.
  - `UploadStream.finish()` / `finish_stream()` now synchronize `Set-Cookie` headers into `Client.cookies`, decode responses via `Client.content_decoder`, and guarantee stream closure on every error path.
- **Unified Stream Pipeline & Idempotent `PUT`/`DELETE` Retries (P2 — `client.nox`, `retry.nox`)**:
  - Unified `Client.stream()` with `Client.send()`'s redirect-following, cross-origin credential/Cookie stripping, SSRF redirect checks, and `RetryPolicy` loops (closing intermediate streams cleanly before each hop/retry).
  - Updated `RetryPolicy` to include RFC 9110 idempotent `PUT` and `DELETE` methods by default (`retry_put_delete: bool = True`).
- **Honest HTTP/3 Documentation (`NOX_LIMITATIONS.md` §22, `docs/transport-capabilities.md`)**: Clarified that protocol-level QUIC loopback tests wait on custom-CA trust support in `nox.http` (`v0.8.0`), while toggle and TCP fallback behavior are verified.
- **Tests**: Added `psl_prevailing_test.nox`, `stream_lifecycle_pipeline_test.nox`, and `ssrf_dns_boundary_test.nox` (`41` total tests). Default `User-Agent` updated to `Nova/0.7.1`.

## [0.7.0] - 2026-11-15

### Added — Nox v2.1.186 Integrations, Protected WASM/Mobile Fallback & Cross-Platform CI
- **Streaming Request Uploads (`stream.nox`, `transport.nox`, `mock_transport.nox`, `client.nox`, `nova.nox`)**:
  - Added `UploadStream` context manager wrapping `nox.http.stream_upload` (`write`, `write_bytes`, `finish -> Response`, `finish_stream -> StreamResponse`, `close`).
  - Supports both chunked Transfer-Encoding (`content_length=-1`) and fixed-length uploads with strict overflow/underflow `EncodeError` checks and SSRF/method validation (`POST`/`PUT`/`PATCH` only).
  - Added `MockTransport.stream_upload()` and `last_upload()` recording for offline deterministic tests.
- **HTTP/3 (QUIC / Alt-Svc) Support (`transport.nox`, `client.nox`, `nova.nox`)**:
  - Added `Client.set_http3(enabled: bool)`, `Client.http3_scope() -> "process"`, and top-level `nova.set_http3(enabled)`. Delegates to `nox.http.set_http3` with transparent fallback to HTTP/2 / HTTP/1.1.
- **Protected Cross-Platform Content Codecs (`codec.nox` + Desktop `brotli_codec.nox`)**:
  - Added pure-Nox `ContentDecoder` interface and `FallbackContentDecoder` (compiles cleanly on `wasm32-wasi`, `wasm32-freestanding`, `ios-arm64`, `android-arm64`), failing explicitly with `UnsupportedFeatureError` on `br` when desktop Brotli is absent.
  - Added opt-in desktop module `brotli_codec.nox` (`BrotliDecoder`, `decompress_brotli`, `decompress_response`, `is_brotli_supported`) backed by `nox.brotli` with configurable decompression-bomb limit (`64 MiB` default), kept separate from `nova.nox` so WASM/mobile targets remain dependency-free.
  - Wired `Client.set_content_decoder(decoder, advertise_accept_encoding=False)` into `Client.send()` and `Client.request()`.
- **Unified Fast JSON Adapter (`json_adapter.nox` + Desktop `yyjson_adapter.nox`)**:
  - Added pure-Nox `JsonDocument` / `JsonReader` interfaces with `NoxJsonDocument` / `NoxJsonReader` (`nox.json` fallback guaranteed for WASM/mobile).
  - Added opt-in desktop module `yyjson_adapter.nox` (`YyJsonDocument`, `YyJsonReader`, `parse_yyjson`, `parse_yyjson_response`) backed by `nox.yyjson` (including `relaxed` and `json5` modes).
- **O(1) Public Suffix Lookup (`psl.nox`)**:
  - Built frozen hash-map lookup table `_PSL_MAP` at module initialization from `_PSL_DATA` (8,650+ Mozilla PSL entries), keeping `scripts/update_psl.py --apply` compatibility and reducing lookups to O(1) (~0.033 µs/check).
- **Supply Chain Security & Cross-Platform CI (`nox.json`, `sbom.cdx.json`, `.github/workflows/ci.yml`)**:
  - Added `"source": "nox"` declaration in `nox.json` and generated deterministic CycloneDX 1.5 `sbom.cdx.json` via `noxc sbom`.
  - Upgraded CI to `noxc v2.1.186`, added `windows-latest` matrix runner (with `install.ps1` and OpenSSL runtime DLL path resolution), and added cross-target type-checking for `wasm32-wasi`, `wasm32-freestanding`, `ios-arm64`, and `android-arm64`.
- **Tests & Benchmarks**:
  - Added 6 new test suites: `codec_fallback_test.nox`, `brotli_desktop_test.nox`, `json_adapters_test.nox`, `stream_upload_http3_test.nox`, `stream_upload_integration_test.nox` (local server, zero internet dependency), and `mn_worker_stress_test.nox` (`38` total tests).
  - Expanded `benchmarks/bench_nova.nox` with O(1) PSL and `nox.json` vs `nox.yyjson` benchmarks.
- **User-Agent**: Default `User-Agent` header updated to `Nova/0.7.0`.

## [0.6.2] - 2026-11-12

### Robustness & Real-World Concurrency (external audit of v0.6.1)
- **Streaming Byte-Length Precision (P1)**: In `stream.nox`, `read_line()` now measures line memory bounds with `nox.strings.byte_len()` instead of `len()` (character count). This ensures multi-byte UTF-8 sequences (Turkish characters, emojis) strictly adhere to `max_line_bytes`. Added exact boundary tests (9, 10, 11, 4096 bytes, and 12-byte emoji sequence) in `stream_lazy_test.nox`.
- **Safe Client DNS Resolver Integration (P1)**: `create_safe_client()` and `nova.safe_client()` now accept an optional `resolver: HostResolver | None = None` parameter, automatically wiring it to the pre-configured `SSRFPolicy`. Documented the DNS resolution security boundary for untrusted hostnames.
- **Real Network Concurrency & Pool Stress (P1)**: Expanded `concurrency_stress_test.nox` to test 5 concurrent fiber tasks making requests over live TCP/TLS connections to `httpbin.org` via a shared connection pool, proving thread-safety and socket re-use without races.
- **Full Mozilla Public Suffix List & Maintenance Tool (P2)**: Embedded the complete official Mozilla Public Suffix List (8,650+ suffixes) into `psl.nox`. Added `scripts/update_psl.py` with `--apply` support for automated future synchronizations.
- **Upstream Nox Limitations Documented**: Recorded detailed analysis of Nox `len` vs `byte_len` semantical distinctions (§19) and updated upstream requirements for connection IP pinning (§14) and client multi-valued `Set-Cookie` headers (§16).

## [0.6.1] - 2026-11-12

### Security & Stream Hardening (external audit of v0.6.0)
- **Streaming Line-Length Ordering Bug Fixed (P1)**: `StreamResponse.read_line()` now enforces `max_line_bytes` immediately upon finding a newline (`nl >= 0`) and also on EOF tails without newline. Previously, a single chunk containing a newline on an over-long line could return without raising `DecodeError`.
- **SSRF Allowlist DNS Rebinding Prevention (P1)**: In `ssrf.nox`, `validate_target()` now validates resolved IPs against private/loopback/link-local ranges even for explicitly allowlisted hostnames when a `HostResolver` is configured (`skip_dns_for_allowlist: bool = False`). Added `set_skip_dns_for_allowlist(bool)` for intentional private internal hosts.
- **Pre-hardened Safe Client Factory (P2)**: Added `create_safe_client()` and `nova.safe_client()` with default `SSRFPolicy` active, `raise_for_status=True`, default 15s timeout, and strict 3-redirect limit.
- **Public Suffix List (PSL) Expansion (P2)**: Expanded curated subset in `psl.nox` with additional national ccTLD/SLDs (`.gov.uk`, `.ac.uk`, `.org.uk`, `.com.tr`, `.edu.tr`, `.gov.tr`, `.co.jp`, `.ne.jp`, `.com.br`, `.bel.tr`, `.k12.tr`, etc.) and common cloud platforms (`deno.dev`, `supabase.co`, `render.com`, `modal.run`, `koyeb.app`, `pages.dev`).
- **Concurrency & Stress Testing (P2)**: Added `tests/integration/concurrency_stress_test.nox` testing concurrent fiber tasks with `MockTransport` and streaming lines across independent tasks.
- **Test Suite**: 32 tests passing with 0 failures (`32 passed, 0 failed`).

## [0.6.0] - 2026-11-11

### Security & Standards Hardening (external audit of v0.5.0)
- **CI fixed (P0)**: `tests/fixtures/` was an empty directory not tracked by git → `file_transfer_integration_test` failed with `FsError` on Linux CI. Added `tests/fixtures/.gitkeep`.
- **SSRF (P0/P1)** — `ssrf.nox` rewritten:
  - Real IPv4/IPv6 parser (`parse_ip`, `classify_ip`): inet_aton forms (`2130706433`, `0x7f000001`, `0177.0.0.1`, `127.1`), compressed/expanded IPv6, zone IDs, mapped/compatible/translated/NAT64/6to4 embedded IPv4, ULA, site-local, multicast, documentation, Teredo. String-prefix checks removed (no more `fc.example.com` false positives).
  - **DNS-resolution validation**: `HostResolver` / `StaticResolver`, `SSRFPolicy.set_resolver()`, `validate_resolved()` — every resolved IP is validated, fail-closed on empty/invalid answers.
  - `SSRFPolicy.set_strict_hostnames()`: only IP literals and allow-listed hostnames pass.
  - Trailing-dot `localhost.` bypass closed.
  - Remaining DNS-rebinding TOCTOU window documented (needs Nox runtime support, `NOX_LIMITATIONS.md` §14).
- **Redirect (P1)**: `Cookie` header (including manually configured) is now stripped on every cross-origin hop; jar cookies are re-applied for the new URL only. Verified by a real `Client.send()` flow and by a mutation check.
- **CookieJar (P1)**: `Expires` + `Max-Age` (precedence, deletion, expired never sent, `purge_expired`), embedded curated Public Suffix subset + `add_public_suffix()`, RFC 6265 default-path, `SameSite` recorded, multiple `Set-Cookie` values (`\n`-joined) processed independently.
- **Headers**: `set_multi()`, `get_all()`, `response_headers_from_dict()` (request-side CRLF defense unchanged).
- **Streaming (P1)**: lazy `read_line()`, `for_each_line(LineHandler)`, `for_each_chunk(ChunkHandler)` with `max_line_bytes`; `iter_lines`/`iter_bytes` documented as buffering.
- **Retry (P2)**: opt-in `full`/`equal` jitter (deterministic sample for tests), `Retry-After` HTTP-date (new `httpdate.nox`), overflow-safe backoff, one-year Retry-After ceiling.
- **Architecture (P2)**: `Transport` interface, `Client.set_transport()`, in-memory `MockTransport` → network-free end-to-end tests.
- **Pool (P2)**: process-wide scope documented and exposed (`Client.connection_pool_scope()`).
- New Nox limitations recorded: §14 DNS API / IP pinning, §15 lazy iterators, §16 duplicate response headers, §17 per-client pool, §18 notes.
- **Tests**: 10 new test files (httpdate, ssrf_advanced, cookies_advanced, retry_advanced, redirect_security, stream_lazy, transport_injection …).

## [0.5.0] - 2026-11-11

### Added — Phase 5 Native Socket Streaming, Connection Pooling & File Transfer
- **Native Zero-Copy Socket Streaming (`stream.nox`)**:
  - Direct integration with Nox standard library `nox.http.stream()` and `HttpStream`.
  - True chunked streaming over live socket connections without buffering entire responses into memory.
  - Implemented Pythonic context manager support: `with client.stream("GET", url) as s:` (`__enter__` and `__exit__`).
  - `StreamResponse.read_chunk()` and `read_all()` directly consume live socket chunks with fallback to in-memory buffers when testing.
  - Added socket lifecycle control via `StreamResponse.close()`.
  - Verified live in `tests/integration/stream_integration_test.nox`.
- **HTTP Connection Pooling & Keep-Alive (`client.nox`, `nova.nox`)**:
  - Leverages Nox v2.0.126 / v2.0.128 connection pooling primitives (`nox.http.client_pool`, `nox.http.client_idle_connections`).
  - Added `Client.set_connection_pool(max_idle, idle_timeout_ms)` and `Client.get_idle_connections()`.
  - Added top-level convenience functions `nova.set_connection_pool()` and `nova.idle_connections()`.
  - Dramatically reduces latency across consecutive requests by reusing open TCP/TLS connections.
  - Verified in `tests/integration/pool_integration_test.nox`.
- **Large File Streaming Transfer (`transfer.nox`, `nova/transfer.nox`)**:
  - Added dedicated streaming file transfer module backed by `nox.transfer.download_to_file` and `nox.transfer.upload_file`.
  - Efficiently downloads directly from socket to filesystem and streams file uploads directly to socket without RAM blowup.
  - Exposes `download_file(cli, url, target_path, ...)` and `upload_file(cli, url, source_path, method, ...)`.
  - Top-level shortcuts in `nova.nox`: `nova.download_to_file(...)` and `nova.upload_file(...)`.
  - Verified in `tests/integration/file_transfer_integration_test.nox`.
- **Transparent Proxy Support**:
  - Automatic detection and support for standard proxy environment variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`) with secure `CONNECT` tunneling provided by Nox v2.0.129.
- **Resolved Upstream Limitations**:
  - Verified `HEAD` request keep-alive hang resolution (`http_client.zig:909` in Nox v2.1.2) with live `HEAD 200` integration test.
  - Verified `spawn` class method thunk synthesis (`checker.zig:2912` in Nox v2.1.5) and imported `async def` recognition.
  - Documented compiler ARC codegen heap temporary workaround in `NOX_LIMITATIONS.md`.
- **Test Suite Expansion**:
  - 24 tests passing (`24 passed, 0 failed (24 total)` in `noxc test`).

## [0.4.0] - 2026-10-29

### Added — Phase 4 SSRF Protection Shield & Streaming Reader
- **SSRF Protection Shield (`ssrf.nox`)**:
  - `SSRFPolicy` defense-in-depth shield enforcing strict origin restrictions.
  - Blocks RFC 1918 private IPv4 networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
  - Blocks loopback (`127.0.0.0/8`, `0.0.0.0/8`, `localhost`, `*.localhost`).
  - Blocks cloud provider metadata endpoints (`169.254.169.254`, `169.254.0.0/16`, `metadata.google.internal`, `instance-data`).
  - Blocks restricted IPv6 addresses (loopback `[::1]`, link-local `fe80::/10`, unique-local `fc00::/7`).
  - Blocks IPv4-mapped IPv6 evasion attempts (`::ffff:127.0.0.1`, `::ffff:169.254.169.254`).
  - Integrated into initial requests and redirect hops (`Client.send()`), raising `SSRFSecurityError`.
  - Comprehensive unit test suite in `tests/unit/ssrf_test.nox`.
- **Streaming Response Reader (`stream.nox`)**:
  - `StreamResponse` model supporting incremental consumption of HTTP payloads.
  - `read_chunk(chunk_size)` and `read_chunk_bytes(chunk_size) -> Buffer` for partial reads.
  - `iter_bytes(chunk_size) -> list[Buffer]` for block-by-block processing.
  - `iter_lines() -> list[str]` with CRLF newline splitting.
  - Added `Client.stream()` and top-level `nova.stream()`.
  - Unit tests in `tests/unit/stream_test.nox` and live stream integration test against `httpbin.org/stream/5` in `tests/integration/stream_integration_test.nox`.
- **Async Concurrency Integration**:
  - Verified non-blocking concurrent request execution using Nox's native fiber scheduler (`spawn` and `Task[T]`).
  - Added `tests/integration/async_concurrency_test.nox`.
- **Compiler Limitations & Insights Documented**:
  - Documented `spawn` class method limitation and cross-module import symbol behavior in `NOX_LIMITATIONS.md`.
  - Documented `HEAD` keep-alive socket hang root cause.
- **Test Suite Expansion**:
  - 22 tests passing (`22 passed, 0 failed (22 total)` in `noxc test`).

## [0.3.0] - 2026-10-29

### Added — Phase 3 Transport Expansion
- **Full HTTP Method Suite**:
  - Live native support for `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` via Nox stdlib `nox.http.request()`.
  - Added `Client.put()`, `Client.patch()`, `Client.delete()`, `Client.head()`, `Client.options()`.
  - Added top-level convenience functions: `nova.put()`, `nova.patch()`, `nova.delete()`, `nova.head()`, `nova.options()`, `nova.request()`.
  - Live verified against httpbin in `tests/integration/methods_integration_test.nox`.
- **True Socket Request Timeout**:
  - `Client(timeout_ms=...)` and request-level `timeout_ms` parameter.
  - Native runtime socket shutdown via `nox.http.HttpTimeoutError` mapped to `nova.TimeoutError` (subclass of `TransportError`).
  - No fake post-return timing wrapper; verified against live `/delay/5` endpoint in `tests/integration/timeout_test.nox`.
- **Binary Body Access (`Buffer`)**:
  - Embedded NUL byte preservation and raw bytes access.
  - Added `Response.bytes() -> Buffer` utilizing stdlib `nox.bytes.from_str()`.
  - Verified in `tests/unit/binary_response_test.nox`.
- **Test Suite Expansion**:
  - 18 unit and integration tests passing (`18 passed, 0 failed`).

## [0.2.2] - 2026-10-26

### Security & Protocol Hardening (Reviewer Audit v0.2.2 Fixes)
- **Cookie Acceptance Validation (RFC 6265 §5.3 Step 5)**:
  - Validates that the responding request-host domain-matches the cookie's `Domain` attribute during extraction.
  - Rejects attempts by unrelated domains (e.g. `evil.example.net` setting `Domain=example.com`) or parent origins setting subdomains.
  - Rejects public suffix / top-level domains without dots (e.g., `Domain=com`, `Domain=org`).
- **Host-Only Cookie Isolation (RFC 6265 §5.3 Step 6)**:
  - Added `host_only: bool` to `Cookie` model.
  - Cookies set without an explicit `Domain` attribute are marked host-only and are strictly restricted to the exact originating host (never sent to subdomains).
- **RFC 3986 §5.2 Relative Reference Resolution**:
  - Rewrote URL reference resolution to strictly follow RFC 3986 §5.2.
  - Origin-relative paths (`/get`) replace the path component of the base URL, resolving `https://httpbin.org/redirect/1` with `/get` to `https://httpbin.org/get`.
  - Directory-relative paths (`users`) correctly append to base path directories (`https://api.example.com/v1/users`).
- **End-to-End Real Redirect Integration Test**:
  - Added `tests/integration/redirect_integration_test.nox` verifying live 302 -> 200 resolution, `max_redirects = 0` raw 302 preservation, and `max_redirects = 1` redirect loop defense.
- **Retry-After Upper Bound Protection**:
  - Capped `Retry-After` delay in `Client.send()` to `policy.max_backoff_ms` (default 30,000 ms) to prevent sleep DoS from malicious servers.
- **Header Value RFC 7230 §3.2 Validation**:
  - Rejects all ASCII control characters (`0x00 - 0x1F` except HTAB `0x09`) and DEL (`0x7F`) in header values.
- **Multipart Memory Documentation**:
  - Clarified in `multipart.nox` and documentation that current multipart file uploading operates with in-memory string buffering, pending upstream runtime binary buffer support.

## [0.2.1] - 2026-10-26

### Security & Protocol Hardening (Reviewer Audit Fixes)
- **RFC 6265 Cookie Isolation & Management (`cookies.nox`)**:
  - `Cookie` class with `name`, `value`, `domain`, `path`, `secure`, `http_only`.
  - Composite key `(name, domain, path)` allowing distinct cookies with the same name across domains or paths.
  - Subdomain dot-matching per RFC 6265 §5.1.3 (rejecting suffixes like `notexample.com` matching `example.com`).
  - Path-matching verification per RFC 6265 §5.1.4.
  - HTTPS-only transmission gating for `secure` cookies.
- **RFC 7230 §3.2.6 Header Token Validation (`headers.nox`)**:
  - Strict validation of header names: only allowed US-ASCII visible characters and RFC 7230 delimiters.
  - Rejection of delimiters `()<>@,;:\"/[]?={}` and whitespace in header names.
  - CRLF and NUL character injection prevention in both names and values.
- **RFC 3986 URL Normalization & IPv6 Support (`url.nox`)**:
  - Dot-segment path normalization (`normalize_path`) resolving `.` and `..` relative segments cleanly.
  - Full preservation of IPv6 bracketed literal hosts (e.g., `http://[::1]:8080/api`).
- **Client-Side Redirect Security (`client.nox`)**:
  - Redirect loop detection and configurable `max_redirects` limit (`Client(max_redirects=5)`).
  - Cross-origin credential defense: automatically strips `Authorization` and `Cookie` headers when following redirects across origins (`not is_same_origin(req.url, next_url)`).
- **Retry Backoff Calculation Fix (`retry.nox`)**:
  - Fixed initial retry delay calculation so `attempt <= 1` returns the exact `backoff_factor_ms` rather than double.

## [0.2.0] - 2026-10-26

### Added
- **Multipart Form-Data & File Uploads (`multipart.nox`)**:
  - `MultipartEncoder`: RFC 7578 compliant boundary generator and payload builder.
  - `MultipartFile`: In-memory file container with custom MIME types.
  - `file_from_path()`: Automatic disk file loader using `nox.fs.read_to_string`.
  - `Client.post_multipart()` and `nova.post_multipart()` convenience APIs.
- **Retry-After Header Support**:
  - Respects HTTP 429 / 503 `Retry-After` header in seconds per AGENTS.md §13.
- **Multipart Test Suite**:
  - `tests/unit/multipart_test.nox`: Unit verification for boundary framing and file loaders.
  - `tests/integration/multipart_integration_test.nox`: Live multipart upload against httpbin.
- **New Example**:
  - `examples/multipart_upload.nox`.

## [0.1.0] - 2026-10-26

### Added
- **Core HTTP Client (`Client`)**: Ergonomic, session-style HTTP client with `base_url`, default headers, cookie handling, and retry policy.
- **Top-Level Convenience Functions**: `nova.get()`, `nova.post()`, `nova.post_json()`, `nova.post_form()`, `nova.put()`, `nova.patch()`, `nova.delete()`.
- **Response Wrapper (`Response`)**:
  - Semantic status checks: `is_success()`, `is_redirect()`, `is_client_error()`, `is_server_error()`, `is_error()`.
  - Opt-in error raising: `raise_for_status()`.
  - JSON decoding: `resp.json()` into stdlib `JsonValue` with explicit `DecodeError` on failure.
  - Elapsed request time tracking (`elapsed_ms`).
- **Safe Headers (`Headers`)**:
  - RFC 7230 case-insensitive lookup.
  - Strict CRLF injection prevention in header names and values.
  - Clean header merge precedence (request overrides client defaults).
- **URL Handling & Query String**:
  - Clean `base_url` and relative path joining.
  - Automatic query parameter merging and encoding via `nox.url`.
  - Strict fragment stripping (RFC 7230 §5.1).
  - Embedded credentials rejection and `sanitize_url()` redaction for logs/errors.
- **Authentication**:
  - `BasicAuth` with Base64 encoding and safe password redaction.
  - `BearerAuth` with token masking.
  - Precedence protection ensuring explicit caller `Authorization` header is not overridden.
- **Cookie Jar (`CookieJar`)**:
  - Per-client session cookie management.
  - Automatic extraction from `Set-Cookie` headers.
  - Domain isolation preventing cross-origin cookie leakage.
- **Retry Policy (`RetryPolicy`)**:
  - Exponential backoff with bounded delays (`calculate_delay_ms`).
  - Transient HTTP status code classification (408, 429, 500, 502, 503, 504).
  - Idempotency safety: GET/HEAD safe by default; POST retries require explicit opt-in.
- **Structured Error Hierarchy**:
  - `NovaError` (base), `TransportError`, `ConnectionError`, `HttpStatusError`, `InvalidUrlError`, `InvalidHeaderError`, `DecodeError`, `EncodeError`, `RetryExhaustedError`, `UnsupportedFeatureError`.
- **Comprehensive Test Suite**:
  - 11 unit and integration tests passing end-to-end under `noxc test`.
- **Complete Documentation & Examples**:
  - Architecture, Compatibility, API Reference, Security, Transport Capabilities, Roadmap.
