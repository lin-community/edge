English | [简体中文](README.zh-CN.md)

# edge

**Pure-Lin all-in-one edge proxy (`v0.3.4`) powered by `smart-http 0.1.3` L7 ingress & compressed radix router, `quic` HTTP/3 + `Alt-Svc`, native TLS 1.3 (`tls 0.5.2`, + optional mTLS) & verified GM/T 0024 SM2 dual-certificate TLCP 1.1 termination, lock-free COW `ConfigStore`/`RouteStore` snapshots, pooled HTTP/1.1 Keep-Alive + zero-copy `WriteAllVectored` / `SpliceTo` L4/L7 proxy, WebSocket/gRPC/streaming proxy, Nacos/etcd discovery, OpenTelemetry tracing, 2-tier CDN with Singleflight, `gzip` / `brotli` / `zstd` negotiation, `lin-fn` serverless runtime, zero-CDN `svg` / `icons` / `chart` / `loom-ui` ops dashboard, and Prometheus metrics.**

- **100% Pure Lin**: Zero `unsafe`, zero FFI (`std.ffi` / `@Extern` / `@Link`), zero JVM/Node/CGO runtime dependencies.
- **Embeddable Library + Standalone Single Binary**: Embed `edge.EdgeEngine` / `SmartEdgeServer` / `EdgeH3Server` / `EdgeTlsServer` / `EdgeTlcpServer` / `EdgeServer` in any Lin application, or run the `edge` CLI binary directly (`6.1 MiB` stripped with full `smart-http` + `quic` + `tlcp` + `svg`/`icons`/`chart` stack).

## Installation

Requires **Lin `>=0.22.0`**.

```toml
[dependencies]
edge = { pkg = "lin-community/edge", version = "0.3.4" }
```

## Architecture & Directory Layout (`src/` Acyclic DAG)

```text
edge/
├── cmd/edge/main.lin        # Standalone CLI (smart-http default, TLS 1.3/mTLS, H3/Alt-Svc)
└── src/
    ├── edge.lin             # Root facade (target-independent core APIs)
    ├── edge_net.lin         # Network facade (HAS_NET && HAS_THREADS)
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
| 2-Tier CDN & Singleflight | `src/cache/cdn_cache.lin` | Bounded L1 LRU (`ETag`/`304`, `Range` `206`/`416`, `Cache-Control`), L2 `storage` 4KB `PageCache` with CRC32C tamper detection, and concurrent `SingleflightGroup` origin-fetch coalescing |
| Content Compression | `src/cache/compress.lin` | RFC `Accept-Encoding` q-weight negotiation across `zstd` (`zstd-pure`), `br` (`brotli`), and `gzip`, with `Vary: Accept-Encoding` |
| ACME & TLS 1.3 / SM2 TLCP | `src/tls/acme_tls.lin`, `src/tls/tls_listener.lin` | Strict HTTP-01 challenge store + native TLS 1.3 (+ optional mTLS) & verified GM/T 0024-2014 SM2 dual-certificate TLCP 1.1 (`ECC_SM4_GCM_SM3` / `ECC_SM4_CBC_SM3` + KeyUsage separation + mTLS CN stamping) with zero-downtime certificate hot-swap |
| WebSocket / gRPC / Streaming Proxy | `src/proxy/*.lin` | RFC 6455 WebSocket reverse proxy, `application/grpc` 5-byte frame & chunked trailer passthrough, and 16 KiB constant-memory streaming proxy |
| Dynamic Upstreams | `src/routing/upstream.lin`, `src/routing/discovery.lin` | `UpstreamWatcher` DIP trait, real `NacosUpstreamWatcher` (`nacos`) & `EtcdUpstreamWatcher` (`etcd`), `DynamicUpstreamSyncer`, atomic snapshot hot-swap with graceful draining |
| OpenTelemetry Tracing | `src/ops/tracing.lin` | W3C `traceparent`/`tracestate` propagation via `otel`, low-cardinality Server spans (`http/1.1`, `https`, `tlcp`, `h3`, `grpc`, `websocket`), bounded span retention, zero sensitive header leaks |
| Serverless Runtime (`lin-fn`) | `src/routing/lin_fn.lin` | Sandboxed `FnRuntime` with hard `WasmSandboxBudget` quotas (fuel, input/output bytes, timeout), versioned `Deploy` + atomic `Rollback`, cold/warm telemetry |
| Zero-CDN Ops Console & Metrics | `src/ops/dashboard.lin` | `/_edge/dashboard` rendered with `loom-ui` + inline `chart` SVG telemetry charts + `icons` geometric icons sanitized by `svg.SanitizeSvg`, strict CSPRNG CSP nonce (`default-src 'none'; style-src 'nonce-...'`), zero external CDNs, and `/metrics` via `prometheus` |
| Standalone CLI | `cmd/edge/main.lin` | Single-binary edge server (`--engine smart-http\|legacy`, `--h3-listen`, `--h3-alt-svc`, `--tls-listen`, `--tls-cert`, `--tls-key`, `--tls-client-ca`, `--tls-require-client-cert`) |

## Quick Start

### 1. Run Standalone CLI

```bash
# Build single binary
lin build cmd/edge --opt speed --strip -o edge

# Launch smart-http L7 ingress + HTTP/3 listener + Alt-Svc + TLS 1.3/mTLS + dashboard + metrics
./edge \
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
import edge

pub fun Main() -> I64 {
	var cfg = edge.EdgeConfig.Default()
	cfg.listenAddr = "127.0.0.1:8080"
	cfg.maxKeepAliveRequests = 0
	cfg.h3AltSvc = edge.BuildAltSvcHeader(443, 86400)
	cfg.staticDir = "./public"
	cfg.routes.Push(edge.RouteRule{
		matchKind: .Prefix
		pattern: "/static/"
		target: .Static
		cacheTtlSec: 60
	})

	let engine = match edge.EdgeEngine.New(cfg) {
		.Ok(e) => e
		.Err(_) => return 1
	}

	_ = engine.fns.Deploy("ping", edge.WasmSandboxBudget.Default(), (ctx: edge.FnContext) => {
		try ctx.ConsumeFuel(5)
		.Ok(edge.EdgeResponse.Json(200, #"{"ok":true}"#))
	})

	let srv = match edge.SmartEdgeServer.Bind(engine, cfg.listenAddr) {
		.Ok(s) => s
		.Err(_) => return 1
	}
	srv.ServeLoop()
	0
}
```

## Security & Honest Scope Boundaries

- **Zero-Trust Defaults**:
  - `smart-http` and `edge` strictly reject ambiguous HTTP/1.1 framing (`CL.CL`, `CL.TE`, `TE.CL`, obfuscated `Transfer-Encoding`), obs-fold headers, NUL/CTL bytes, and oversized headers/bodies (`400` / `413` / `431`), and explicitly zeroize pooled `RequestCtx` sensitive buffers (`Authorization`, `Cookie`, body) between requests.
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

Measured with official `Lin 0.22.0-rc.1 --opt speed` on Apple M6 (`aarch64-macos`).

### Live HTTP Throughput (`bench_http`, Before `0.3.3` vs After `0.3.4` vs Go `httputil.ReverseProxy`)

| Workload (`bench_http`, 3s) | Before (`0.3.3`) | After (`0.3.4`) | Speedup / Reference |
|---|---:|---:|---|
| `/healthz` L7 Dispatch (`4t × 64c`) | 121,280 RPS (p99 2,291 µs) | **161,181 RPS (p99 948 µs, 0 err)** | **+32.9% RPS / 2.4× tighter p99** |
| `/api/cached` CDN Cache HIT (`4t × 64c`) | 74,124 RPS (p50 597 µs) | **95,071 RPS (p50 492 µs, 0 err)** | **+28.3% RPS** (zero-alloc ctx HIT path) |
| `/api/live` Uncached Reverse Proxy (`4t × 32c`) | 15,235 RPS (p50 1,966 µs) | **55,437 RPS (p50 456 µs, 0 err)** | **3.64×** vs `0.3.3` / **2.20× faster than Go `httputil.ReverseProxy`** (`25,195 RPS`, 30 err) |

### Microbenchmarks (`lin bench --samples 3 --time 150ms`, `0.3.3` -> `0.3.4`)

| Benchmark | Before (`0.3.3`) | After (`0.3.4`) | Alloc / Op (`0.3.4`) |
| :--- | :---: | :---: | :---: |
| `BenchSmartHttpRadixDispatch` | `13.1 us` (`59 allocs`) | **`681.2 ns`** (**19.2× faster**) | **`0 B` / `0 allocs`** |
| `BenchCdnCacheHit4KB` | `274.2 ns` (`13.91 GB/s`) | **`273.1 ns`** (`13.97 GB/s`) | `0 B` / `0 allocs` |
| `BenchCompressGzip4KB` | `56.4 us` (`69.3 MB/s`) | **`33.0 us`** (`118.4 MB/s`, **1.71×**) | `38.6 KB` / `26 allocs` |
| `BenchCompressBrotli4KB` | `252.9 us` (`15.4 MB/s`) | **`83.5 us`** (`46.8 MB/s`, **3.03×**) | `143.4 KB` / `118 allocs` |
| `BenchCompressZstd4KB` | `43.3 us` (`90.1 MB/s`) | **`45.1 us`** (`86.6 MB/s`) | `545.4 KB` / `62 allocs` |
| `BenchParseHttp1AntiSmuggling` | `3.3 us` (`43.5 MB/s`) | **`3.2 us`** (`44.3 MB/s`) | `819 B` / `12 allocs` |
| `BenchRouteMatch` | `59.8 ns` | **`74.9 ns`** (ByteTree bucketed) | `0 B` / `0 allocs` |
| `BenchLinFnInvoke` | `1.7 us` | **`1.6 us`** | `721 B` / `7 allocs` |
| `BenchH3EdgeTranslation` | `12.9 us` | **`11.7 us`** | `5.9 KB` / `72 allocs` |
| `BenchRenderZeroCdnDashboard` | `350.5 us` | **`328.0 us`** | `148.8 KB` / `1409 allocs` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
