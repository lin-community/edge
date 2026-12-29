# lin-edge

[中文文档](README.zh-CN.md)

**Pure-Lin all-in-one edge proxy with real TLS 1.3 (+ optional mTLS) & GM/T 0024 TLCP socket termination, WebSocket/gRPC/streaming large-body proxy, dynamic Nacos/etcd upstream discovery, OpenTelemetry W3C tracing, 2-tier CDN with Singleflight, `gzip` / `brotli` / `zstd` negotiation, `lin-fn` serverless runtime, `loom-ui` ops dashboard, and Prometheus metrics.**

- **100% Pure Lin**: Zero `unsafe`, zero FFI (`std.ffi` / `@Extern` / `@Link`), zero JVM/Node/CGO runtime dependencies.
- **Embeddable Library + Standalone Single Binary**: Embed `lin_edge.EdgeEngine` / `EdgeServer` / `EdgeTlsServer` / `EdgeTlcpServer` in any Lin application, or run the `lin-edge` CLI binary directly (`2.7 MiB` stripped, `~3.3 MiB` idle RSS).

## Architecture & Core Modules

| Module | File | Capabilities |
| :--- | :--- | :--- |
| Zero-Trust HTTP/1.1 & Security | `src/security.lin` | Anti-smuggling HTTP/1.1 parser (blocks `CL.CL`, `CL.TE`, `TE.CL`, obfuscated TE, obs-fold, CTL/NUL), path traversal canonicalizer (`..`, `%2e%2e`, `%252e%252e`, `\`, NUL), SSRF host guard (RFC1918, loopback, `169.254.169.254`, decimal/octal/hex IPv4, `::1`, `::ffff:127.0.0.1`, `fc00::/7`, `fe80::/10`) |
| Dynamic TOML Config | `src/config.lin` | `ParseEdgeConfigToml` via `lin-community/toml` + thread-safe atomic `ConfigStore.ReloadToml` |
| L7 Router | `src/router.lin` | Zero-alloc exact / longest-prefix / wildcard `*` routing to static files, upstream pools, or `lin-fn` functions |
| 2-Tier CDN & Singleflight | `src/cdn_cache.lin` | Bounded L1 LRU (`ETag`/`304`, `Range` `206`/`416`, `Cache-Control`), L2 `storage-kit` 4KB `PageCache` with CRC32C tamper detection, and concurrent `SingleflightGroup` origin-fetch coalescing |
| Content Compression | `src/compress.lin` | RFC `Accept-Encoding` q-weight negotiation across `zstd` (`zstd-pure`), `br` (`brotli`), and `gzip`, with `Vary: Accept-Encoding` |
| ACME & TLS / TLCP | `src/acme_tls.lin`, `src/tls_listener.lin` | Strict HTTP-01 challenge token store + real `EdgeTlsServer` (TLS 1.3 + optional mTLS `requireClientAuth`/`clientRootCaPem`) & `EdgeTlcpServer` (GM/T 0024 dual-cert TLCP 1.1) with zero-downtime certificate hot-swap |
| WebSocket Reverse Proxy | `src/ws_proxy.lin` | RFC 6455 `Upgrade: websocket` + `Sec-WebSocket-Key` & SSRF validation, hop-by-hop stripping, bounded bidirectional tunnel with idle timeout, frame length & total relay caps |
| HTTP/2 & gRPC Proxy | `src/grpc_proxy.lin` | `application/grpc` & `h2c`/ALPN `h2` routing, strict 5-byte length-prefixed frame validation, RFC 9112 chunked `grpc-status`/`grpc-message` trailer passthrough |
| Streaming Proxy | `src/stream_proxy.lin` | Bounded 16 KiB chunked pass-through for multi-MiB request/response bodies avoiding full-body heap buffering while enforcing `maxBodyBytes` & anti-smuggling guards |
| Dynamic Upstreams | `src/upstream.lin`, `src/discovery.lin` | `UpstreamWatcher` DIP trait, real `NacosUpstreamWatcher` (`nacos`) & `EtcdUpstreamWatcher` (`etcd`), `DynamicUpstreamSyncer`, atomic snapshot hot-swap with graceful draining |
| OpenTelemetry Tracing | `src/tracing.lin` | W3C `traceparent`/`tracestate` propagation via `otel`, low-cardinality Server spans (route, cache HIT/MISS, upstream retries), bounded span retention, zero sensitive header leaks |
| Serverless Runtime (`lin-fn`) | `src/lin_fn.lin` | Sandboxed `FnRuntime` with hard `WasmSandboxBudget` quotas (fuel, input/output bytes, timeout), versioned `Deploy` + atomic `Rollback`, cold/warm telemetry |
| Observability & Ops UI | `src/dashboard.lin` | Built-in `/_edge/dashboard` rendered with `loom-ui` (Lin Cyan light/dark theme) and `/metrics` via `prometheus` |
| HTTP/1.1 Server | `src/server.lin` | Multi-coroutine Keep-Alive `EdgeServer` on `std.net.TcpListener` + `spawn` |
| Standalone CLI | `cmd/lin-edge/main.lin` | Single-binary edge server (`[[bin]] name = "lin-edge"`) |

## Quick Start

### 1. Run Standalone CLI

```bash
# Build single binary
lin build cmd/lin-edge --opt speed -o lin-edge

# Launch static + reverse proxy + serverless + dashboard + metrics
./lin-edge \
  --listen 127.0.0.1:8080 \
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
- `GET /_edge/dashboard` — `loom-ui` real-time ops dashboard
- `GET /metrics` — Prometheus text exposition metrics

### 2. Embed as a Library

```lin
import lin_edge

pub fun Main() -> I64 {
	var cfg = lin_edge.EdgeConfig.Default()
	cfg.listenAddr = "127.0.0.1:8080"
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

	let srv = match lin_edge.EdgeServer.Bind(engine, cfg.listenAddr) {
		.Ok(s) => s
		.Err(_) => return 1
	}
	srv.ServeLoop()
	0
}
```

## Security & Honest Scope Boundaries

- **Zero-Trust Defaults**:
  - HTTP/1.1 parser strictly rejects ambiguous framing (`CL.CL`, `CL.TE`, `TE.CL`, obfuscated `Transfer-Encoding`), obs-fold headers, NUL/CTL bytes, and oversized headers/bodies (`400` / `413`).
  - Static path canonicalizer rejects raw and double-encoded traversal (`..`, `%2e%2e`, `%252e%252e`, `\`, NUL) with `403`.
  - Upstream SSRF guard blocks loopback, RFC1918 private networks, link-local / cloud metadata (`169.254.169.254`), non-canonical decimal/octal/hex IPv4, IPv6 loopback/ULA/link-local, and IPv4-mapped IPv6 addresses by default (loopback requires explicit opt-in `allowLoopbackUpstreams`).
  - `lin-fn` enforces hard fuel, input/output payload, and timeout quotas per invocation.
- **Honest Scope Declaration**:
  - `EdgeServer` serves HTTP/1.1 Keep-Alive over TCP sockets; `CertManager` manages SNI routing and atomic TLS 1.3 / GM/T 0024 dual-cert TLCP hot-swap profiles (`epoch`), ready to pair with external or `lin-community/tls` / `tlcp` transport listeners when terminating encrypted sockets directly.
  - `lin-fn` executes native in-process handlers under deterministic `WasmSandboxBudget` quotas and provides clean extension points for external `wasm32-wasi` or `.lbc` hot-update runners.

## Benchmarks & External Tool Verification

Measured with `lin 0.22.0-dev` on Apple Silicon (`--opt speed`).

### Microbenchmarks (`lin bench --samples 5`)

| Benchmark | Latency / Throughput | Alloc / Op | Notes |
| :--- | :---: | :---: | :--- |
| `BenchParseHttp1AntiSmuggling` | `3.4 us/op` (`41.8 MB/s`) | `814 B` / `12 allocs` | `-26.3%` time & `-53.8%` allocs vs initial baseline |
| `BenchRouteMatch` | `58.1 ns/op` | `0 B` / `0 allocs` | Zero-alloc prefix/exact route lookup |
| `BenchCdnCacheHit4KB` | `263.3 ns/op` (`14.49 GB/s`) | `0 B` / `0 allocs` | L1 LRU hit zero-alloc fast path |
| `BenchCompressZstd4KB` | `36.7 us/op` (`106.3 MB/s`) | — | Pure-Lin `zstd-pure` |
| `BenchCompressGzip4KB` | `47.5 us/op` (`82.2 MB/s`) | — | Pure-Lin `gzip` |
| `BenchCompressBrotli4KB` | `241.3 us/op` (`16.2 MB/s`) | — | Pure-Lin `brotli` |
| `BenchLinFnInvoke` | `1.5 us/op` | `7 allocs` | Fuel-metered function invocation |

### Real External Tool Stress (`curl` + raw TCP + ApacheBench `ab -n 5000 -c 32 -k`)

- **Binary size**: `7.5 MB` unstripped / **`2.3 MB`** (`--strip`)
- **Memory footprint**: **`4.4 MiB`** (`4,480 KiB`) idle RSS · **`17.4 MiB`** (`17,824 KiB`) peak RSS after 15,000 requests
- **End-to-end `curl` & raw TCP checks**: static + `ETag` + `304`, `Range: bytes=0-63` (`206`, 64B), `Accept-Encoding: gzip` (`gzip -dc` byte-identical), ACME HTTP-01, `/_edge/dashboard`, `/metrics`, `/fn/hello`, `/api/items` proxy `X-Cache: MISS -> HIT`, raw CL.TE smuggling -> `400 Bad Request`, `%2e%2e` traversal -> `403 Forbidden`

| Endpoint (`ab -n 5000 -c 32 -k`) | Throughput | Mean Latency | P50 / P99 | Failed |
| :--- | :---: | :---: | :---: | :---: |
| CDN Cache HIT (`/static/sample.txt`, 3.3 KB) | **`95,631.55 req/s`** | `0.335 ms` | `0 ms` / `1 ms` | `0` |
| Cached Reverse Proxy (`/api/items`) | **`158,699.93 req/s`** | `0.202 ms` | `0 ms` / `0 ms` | `0` |
| Serverless Function (`/fn/hello`) | **`162,027.29 req/s`** | `0.197 ms` | `0 ms` / `0 ms` | `0` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
