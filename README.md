English | [简体中文](README.zh-CN.md)

# lin-edge

**Pure-Lin all-in-one edge proxy (`v0.3.0`) powered by `smart-http` L7 ingress & compressed radix router, `quic` HTTP/3 + `Alt-Svc`, native TLS 1.3 (+ optional mTLS) & verified GM/T 0024 SM2 dual-certificate TLCP 1.1 termination, WebSocket/gRPC/streaming proxy, dynamic Nacos/etcd upstream discovery, OpenTelemetry W3C tracing, 2-tier CDN with Singleflight, `gzip` / `brotli` / `zstd` negotiation, `lin-fn` serverless runtime, zero-CDN `svg` / `icons` / `chart` / `loom-ui` ops dashboard, and Prometheus metrics.**

- **100% Pure Lin**: Zero `unsafe`, zero FFI (`std.ffi` / `@Extern` / `@Link`), zero JVM/Node/CGO runtime dependencies.
- **Embeddable Library + Standalone Single Binary**: Embed `lin_edge.EdgeEngine` / `SmartEdgeServer` / `EdgeH3Server` / `EdgeTlsServer` / `EdgeTlcpServer` / `EdgeServer` in any Lin application, or run the `lin-edge` CLI binary directly (`6.1 MiB` stripped with full `smart-http` + `quic` + `tlcp` + `svg`/`icons`/`chart` stack).

## Installation

Requires **Lin `>=0.22.0`**.

```toml
[dependencies]
lin_edge = { pkg = "lin-community/lin-edge", version = "0.3.0" }
```

## Architecture & Directory Layout (`src/` Acyclic DAG)

```text
lin-edge/
├── cmd/lin-edge/main.lin        # Standalone CLI (smart-http default, TLS 1.3/mTLS, H3/Alt-Svc)
└── src/
    ├── lin_edge.lin             # Root facade (target-independent core APIs)
    ├── lin_edge_net.lin         # Network facade (HAS_NET && HAS_THREADS)
    ├── core/                    # config.lin, security.lin, types.lin
    ├── cache/                   # cdn_cache.lin, compress.lin
    ├── tls/                     # acme_tls.lin, tls_listener.lin, h3_listener.lin
    ├── proxy/                   # grpc_proxy.lin, stream_proxy.lin, ws_proxy.lin
    ├── routing/                 # discovery.lin, lin_fn.lin, router.lin, upstream.lin
    ├── ops/                     # dashboard.lin, tracing.lin
    └── server/                  # server.lin, smart_ingress.lin
```

| Module | File | Capabilities |
| :--- | :--- | :--- |
| `smart-http` L7 Ingress & Radix Core | `src/server/smart_ingress.lin` | `SmartEdgeServer` (`Bind`, `BindTls`, `BindTlcp`, `BindStreaming`, `BindWithUpgradedProtocol`) & `SmartEdgeHandler` (`smart_http.HttpHandler` + `RadixRouter`): RFC 9112 anti-smuggling guards, `maxKeepAliveRequests = 0` unlimited keep-alive, zero-leak `RequestCtxPool` explicit sensitive-byte zeroization, O(chunk) streaming body bounds, `SwitchableProtocol` sticky-frame hot upgrade, and `Session.Hijack()` upstream WebSocket tunnel |
| `quic` HTTP/3 & `Alt-Svc` | `src/tls/h3_listener.lin` | Sans-IO RFC 9114 `H3RequestToEdgeRequest` / `EdgeResponseToH3Response` (hop-by-hop stripping, lowercase QPACK headers), RFC 7838 `BuildAltSvcHeader` (`Alt-Svc: h3=":443"; ma=86400`), and live UDP `H3Listener` / `EdgeH3Server` backed by `quic.H3Server` with OTel `"h3"` tracing |
| Zero-Trust HTTP/1.1 & Security | `src/core/security.lin` | Anti-smuggling HTTP/1.1 parser (`CL.CL`, `CL.TE`, `TE.CL`, obfuscated TE, obs-fold, CTL/NUL), path traversal canonicalizer (`..`, `%2e%2e`, `%252e%252e`, `\`, NUL), SSRF host guard (RFC1918, loopback, `169.254.169.254`, decimal/octal/hex IPv4, `::1`, `::ffff:127.0.0.1`, `fc00::/7`, `fe80::/10`) |
| Dynamic TOML Config | `src/core/config.lin` | `ParseEdgeConfigToml` via `lin-community/toml` (`server.max_keepalive_requests`, `http3.listen`, `http3.alt_svc`) + thread-safe atomic `ConfigStore.ReloadToml` |
| L7 Router | `src/routing/router.lin` | Zero-alloc exact / longest-prefix / wildcard `*` routing to static files, upstream pools, or `lin-fn` functions |
| 2-Tier CDN & Singleflight | `src/cache/cdn_cache.lin` | Bounded L1 LRU (`ETag`/`304`, `Range` `206`/`416`, `Cache-Control`), L2 `storage-kit` 4KB `PageCache` with CRC32C tamper detection, and concurrent `SingleflightGroup` origin-fetch coalescing |
| Content Compression | `src/cache/compress.lin` | RFC `Accept-Encoding` q-weight negotiation across `zstd` (`zstd-pure`), `br` (`brotli`), and `gzip`, with `Vary: Accept-Encoding` |
| ACME & TLS 1.3 / SM2 TLCP | `src/tls/acme_tls.lin`, `src/tls/tls_listener.lin` | Strict HTTP-01 challenge store + native TLS 1.3 (+ optional mTLS) & verified GM/T 0024-2014 SM2 dual-certificate TLCP 1.1 (`ECC_SM4_GCM_SM3` / `ECC_SM4_CBC_SM3` + KeyUsage separation + mTLS CN stamping) with zero-downtime certificate hot-swap |
| WebSocket / gRPC / Streaming Proxy | `src/proxy/*.lin` | RFC 6455 WebSocket reverse proxy, `application/grpc` 5-byte frame & chunked trailer passthrough, and 16 KiB constant-memory streaming proxy |
| Dynamic Upstreams | `src/routing/upstream.lin`, `src/routing/discovery.lin` | `UpstreamWatcher` DIP trait, real `NacosUpstreamWatcher` (`nacos`) & `EtcdUpstreamWatcher` (`etcd`), `DynamicUpstreamSyncer`, atomic snapshot hot-swap with graceful draining |
| OpenTelemetry Tracing | `src/ops/tracing.lin` | W3C `traceparent`/`tracestate` propagation via `otel`, low-cardinality Server spans (`http/1.1`, `https`, `tlcp`, `h3`, `grpc`, `websocket`), bounded span retention, zero sensitive header leaks |
| Serverless Runtime (`lin-fn`) | `src/routing/lin_fn.lin` | Sandboxed `FnRuntime` with hard `WasmSandboxBudget` quotas (fuel, input/output bytes, timeout), versioned `Deploy` + atomic `Rollback`, cold/warm telemetry |
| Zero-CDN Ops Console & Metrics | `src/ops/dashboard.lin` | `/_edge/dashboard` rendered with `loom-ui` + inline `chart` SVG telemetry charts + `icons` geometric icons sanitized by `svg.SanitizeSvg`, strict CSPRNG CSP nonce (`default-src 'none'; style-src 'nonce-...'`), zero external CDNs, and `/metrics` via `prometheus` |
| Standalone CLI | `cmd/lin-edge/main.lin` | Single-binary edge server (`--engine smart-http\|legacy`, `--h3-listen`, `--h3-alt-svc`, `--tls-listen`, `--tls-cert`, `--tls-key`, `--tls-client-ca`, `--tls-require-client-cert`) |

## Quick Start

### 1. Run Standalone CLI

```bash
# Build single binary
lin build cmd/lin-edge --opt speed --strip -o lin-edge

# Launch smart-http L7 ingress + HTTP/3 listener + Alt-Svc + TLS 1.3/mTLS + dashboard + metrics
./lin-edge \
  --listen 127.0.0.1:8080 \
  --h3-listen 127.0.0.1:8443 \
  --h3-alt-svc 'h3=":8443"; ma=86400' \
  --tls-listen 127.0.0.1:8443 \
  --tls-cert ./certs/server.pem \
  --tls-key ./certs/server-key.pem \
  --tls-client-ca ./certs/client-ca.pem \
  --tls-require-client-cert \
  --static-dir ./public \
  --upstream 127.0.0.1:9001 \
  --allow-loopback \
  --acme-token token_demo=token_demo.thumbprint
```

Built-in endpoints:
- `GET /static/*` — Static files with `ETag`/`304`, `Range` (`206`/`416`), and `gzip`/`br`/`zstd` negotiation
- `GET /api/*` — L7 reverse proxy with 2-tier CDN cache, Singleflight coalescing, and circuit breaking
- `GET /fn/hello` — Built-in `lin-fn` serverless handler
- `GET /.well-known/acme-challenge/<token>` — ACME HTTP-01 responder
- `GET /_edge/dashboard` — Zero-CDN `loom-ui` + `svg`/`icons`/`chart` real-time ops dashboard (strict CSP nonce)
- `GET /metrics` — Prometheus text exposition metrics

### 2. Embed as a Library (`SmartEdgeServer` + `EdgeH3Server`)

```lin
import lin_edge

pub fun Main() -> I64 {
	var cfg = lin_edge.EdgeConfig.Default()
	cfg.listenAddr = "127.0.0.1:8080"
	cfg.maxKeepAliveRequests = 0
	cfg.h3AltSvc = lin_edge.BuildAltSvcHeader(443, 86400)
	cfg.staticDir = "./public"
	cfg.routes.Push(lin_edge.RouteRule{
		matchKind: .Prefix
		pattern: "/static/"
		target: .Static
		cacheTtlSec: 60
	})

	let engine = match lin_edge.EdgeEngine.New(cfg) {
		.Ok(e) => e
		.Err(_) => return 1
	}

	_ = engine.fns.Deploy("ping", lin_edge.WasmSandboxBudget.Default(), (ctx: lin_edge.FnContext) => {
		try ctx.ConsumeFuel(5)
		.Ok(lin_edge.EdgeResponse.Json(200, #"{"ok":true}"#))
	})

	let srv = match lin_edge.SmartEdgeServer.Bind(engine, cfg.listenAddr) {
		.Ok(s) => s
		.Err(_) => return 1
	}
	srv.ServeLoop()
	0
}
```

## Security & Honest Scope Boundaries

- **Zero-Trust Defaults**:
  - `smart-http` and `lin-edge` strictly reject ambiguous HTTP/1.1 framing (`CL.CL`, `CL.TE`, `TE.CL`, obfuscated `Transfer-Encoding`), obs-fold headers, NUL/CTL bytes, and oversized headers/bodies (`400` / `413` / `431`), and explicitly zeroize pooled `RequestCtx` sensitive buffers (`Authorization`, `Cookie`, body) between requests.
  - Static path canonicalizer rejects raw and double-encoded traversal (`..`, `%2e%2e`, `%252e%252e`, `\`, NUL) with `403`.
  - Upstream SSRF guard blocks loopback, RFC1918 private networks, link-local / cloud metadata (`169.254.169.254`), non-canonical decimal/octal/hex IPv4, IPv6 loopback/ULA/link-local, and IPv4-mapped IPv6 addresses by default (loopback requires explicit opt-in `allowLoopbackUpstreams`).
  - TLS 1.3 and SM2 dual-cert TLCP listeners fail closed on invalid/swapped certs (`digitalSignature` vs `keyEncipherment` KeyUsage separation enforced) or `requireClientAuth` without CA roots, and strip client-spoofed `x-tls-client-cn` headers.
  - `/_edge/dashboard` serves zero external CDNs, escapes all dynamic HTML/SVG inputs, sanitizes inline geometric SVGs via `svg.SanitizeSvg`, and enforces a per-request CSPRNG `Content-Security-Policy` nonce (`default-src 'none'; style-src 'nonce-...'`).
- **Honest Scope Declaration**:
  - `EdgeH3Server` / `H3Listener` is verified end-to-end offline over UDP loopback using pure-Lin `quic.H3Server` + `quic.H3Client` (including anti-amplification Retry, CDN cache HIT/MISS, and OTel `"h3"` tracing); external `curl --http3-only` wire interoperability is explicitly tracked as Gate 7.
  - `SmartEdgeServer.BindTlcp` & `EdgeTlcpServer` are verified live over loopback with real SM2 dual-cert PKI across `ECC_SM4_GCM_SM3`, `ECC_SM4_CBC_SM3`, and TLCP mTLS; external Nacos/etcd daemons are tested via unit/adapter checks offline.
  - gRPC proxy uses HTTP/1.1 + 5-byte length-prefixed framing + chunked trailers (not full HTTP/2 stream multiplexing).
  - `lin-fn` executes native in-process handlers under deterministic `WasmSandboxBudget` quotas and provides clean extension points for external `wasm32-wasi` or `.lbc` hot-update runners.

## Benchmarks & Verification

Measured with `lin 0.22.0-dev` on `aarch64-macos`.

### v0.3.0 Verification & Footprint

- **Tests**: **`18/18` passed ×4** (`--opt none` `4.14s` / `--opt size` `6.48s` / `--opt speed` `8.57s` / `--race` `9.47s`)
- **Static Checks**: `lin fmt --check .` clean; `lin check --deny-warnings` `0w` across native (`--include-tests`), `x86_64-linux`, and `cmd/lin-edge`
- **Binary Size**: **`6.1 MiB`** (`cmd/lin-edge --opt speed --strip`, full `smart-http` + `quic` + `tlcp` + `svg`/`icons`/`chart` stack)
- **Live Loopback E2E Verified**: `smart-http` L7 ingress (`maxKeepAliveRequests = 0`, RFC 9112 smuggling rejection, `RequestCtxPool` zeroization, streaming 256 KiB O(chunk) + 413 cap, `SwitchableProtocol` sticky-frame upgrade, `Hijack` WS proxy), UDP `quic` HTTP/3 + `Alt-Svc`, SM2 `tlcp` dual-cert GCM/CBC + mTLS, and zero-CDN CSP-nonced dashboard

### Microbenchmarks (`lin bench --samples 3 --time 150ms`, v0.3.0)

| Benchmark | Median | Mean | Throughput | Alloc / Op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchParseHttp1AntiSmuggling` | `4.4 us` | `4.6 us` | `32.9 MB/s` | `811 B` / `12 allocs` |
| `BenchRouteMatch` | `70.4 ns` | `71.8 ns` | — | `0 B` / `0 allocs` |
| `BenchCdnCacheHit4KB` | `513.0 ns` | `523.4 ns` | `7.44 GB/s` | `0 B` / `0 allocs` |
| `BenchCompressGzip4KB` | `70.5 us` | `76.1 us` | `55.4 MB/s` | `110.2 KB` / `30 allocs` |
| `BenchCompressBrotli4KB` | `307.2 us` | `314.2 us` | `12.7 MB/s` | `200.6 KB` / `117 allocs` |
| `BenchCompressZstd4KB` | `60.5 us` | `64.9 us` | `64.6 MB/s` | `120.0 KB` / `54 allocs` |
| `BenchLinFnInvoke` | `2.3 us` | `2.4 us` | — | `721 B` / `7 allocs` |
| `BenchSmartHttpRadixDispatch` | `13.8 us` | `13.9 us` | — | `4.9 KB` / `59 allocs` |
| `BenchH3EdgeTranslation` | `12.2 us` | `12.2 us` | — | `5.4 KB` / `64 allocs` |
| `BenchRenderZeroCdnDashboard` | `346.8 us` | `349.0 us` | — | `148.8 KB` / `1409 allocs` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
