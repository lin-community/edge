[English](README.md) | 简体中文

# lin-edge

**纯 Lin 一体化边缘代理（`v0.2.0`），支持原生 TLS 1.3（含双向 mTLS）与国密 GM/T 0024 TLCP 套接字终结与热切、WebSocket 反向代理、HTTP/2 & gRPC 代理、大包体流式直通转发、Nacos / etcd 动态上游发现、OpenTelemetry W3C 链路追踪、二级 CDN 与并发 Singleflight、`gzip` / `brotli` / `zstd` 内容协商、`lin-fn` 边缘函数、`loom-ui` 运维大盘与 Prometheus 指标。**

- **100% 纯 Lin**：零 `unsafe`、零 FFI（`std.ffi` / `@Extern` / `@Link`）、零 JVM / Node / CGO 运行时依赖。
- **可内嵌库 + 独立单二进制**：既可嵌入 `EdgeEngine` / `EdgeServer` / `EdgeTlsServer` / `EdgeTlcpServer`，也可直接编译为独立单二进制 CLI（含 CLI TLS 选项 `--strip` 后 `3.8 MiB`，空载 RSS `3.98 MiB`）。

## 安装

要求 **Lin `>=0.22.0`**。

```toml
[dependencies]
lin_edge = { pkg = "lin-community/lin-edge", version = "0.2.0" }
```

## 架构与分层目录结构（`src/` 无环 DAG）

```text
lin-edge/
├── cmd/lin-edge/main.lin        # 独立 CLI（支持 TLS 1.3/mTLS 参数与环境变量）
└── src/
    ├── lin_edge.lin             # 根门面（目标无关核心 API）
    ├── lin_edge_net.lin         # 网络门面（HAS_NET && HAS_THREADS）
    ├── core/                    # config.lin, security.lin, types.lin
    ├── cache/                   # cdn_cache.lin, compress.lin
    ├── tls/                     # acme_tls.lin, tls_listener.lin
    ├── proxy/                   # grpc_proxy.lin, stream_proxy.lin, ws_proxy.lin
    ├── routing/                 # discovery.lin, lin_fn.lin, router.lin, upstream.lin
    ├── ops/                     # dashboard.lin, tracing.lin
    └── server/server.lin        # 多协程 Keep-Alive EdgeServer
```

| 模块 | 文件 | 核心能力 |
| :--- | :--- | :--- |
| 零信任 HTTP/1.1 与安全防线 | `src/core/security.lin` | 防走私 HTTP/1.1 解析器（严拒 `CL.CL` / `CL.TE` / `TE.CL` / 混淆 `Transfer-Encoding` / obs-fold / CTL 与 NUL）、路径穿越规范化拦截（`..` / `%2e%2e` / `%252e%252e` / `\` / NUL）、SSRF 上游主机校验（拦截 RFC1918、回环、`169.254.169.254` 云元数据、十/八/十六进制 IPv4、`::1`、`::ffff:127.0.0.1`、`fc00::/7`、`fe80::/10`） |
| 动态 TOML 配置 | `src/core/config.lin` | 基于 `lin-community/toml` 的 `ParseEdgeConfigToml` 与线程安全原子热重载 `ConfigStore.ReloadToml` |
| L7 路由表 | `src/routing/router.lin` | 零分配精确 / 最长前缀 / 通配符 `*` 路由分发至静态目录、上游集群或 `lin-fn` 函数 |
| 二级 CDN 与 Singleflight | `src/cache/cdn_cache.lin` | 有界 L1 LRU（支持 `ETag`/`304`、`Range` `206`/`416`、`Cache-Control`）、基于 `storage-kit` 4KB `PageCache` 与 CRC32C 1B 篡改检测的 L2 缓存、并发 `SingleflightGroup` 回源合并 |
| 内容压缩协商 | `src/cache/compress.lin` | 遵循 `Accept-Encoding` q 权重的 `zstd`（`zstd-pure`）/ `br`（`brotli`）/ `gzip` 真实编解码与 `Vary: Accept-Encoding` |
| ACME 与 TLS / TLCP 终结 | `src/tls/acme_tls.lin`, `src/tls/tls_listener.lin` | HTTP-01 挑战存储 + 原生 `EdgeTlsServer`（TLS 1.3 + 可选 mTLS）与 `EdgeTlcpServer`（国密 GM/T 0024 双证书 TLCP 1.1），支持证书零停机原子热切 |
| WebSocket 反向代理 | `src/proxy/ws_proxy.lin` | RFC 6455 `Upgrade: websocket` / `Sec-WebSocket-Key` / SSRF 校验、hop-by-hop 剥离、有界双向字节转发隧道、空闲超时与帧/总字节上限 |
| HTTP/2 & gRPC 代理 | `src/proxy/grpc_proxy.lin` | `application/grpc` 与 `h2c`/ALPN `h2` 路由、5 字节长度前缀帧严格校验、RFC 9112 分块 `grpc-status`/`grpc-message` trailer 透传 |
| 大包体流式转发 | `src/proxy/stream_proxy.lin` | 16 KiB 有界分块直通转发多 MiB 请求/响应体，避免全量堆缓冲并严格执行 `maxBodyBytes` 与防走私校验 |
| 动态上游服务发现 | `src/routing/upstream.lin`, `src/routing/discovery.lin` | `UpstreamWatcher` DIP 契约、原生 `NacosUpstreamWatcher`（`nacos`）与 `EtcdUpstreamWatcher`（`etcd`）、原子快照热替换与优雅摘流 |
| OpenTelemetry 链路追踪 | `src/ops/tracing.lin` | 基于 `otel` 的 W3C `traceparent`/`tracestate` 透传、低基数 Span 属性（路由/缓存命中/上游重试）、有界内存留存、零敏感头泄露 |
| 边缘函数 (`lin-fn`) | `src/routing/lin_fn.lin` | 带 `WasmSandboxBudget` 硬配额（fuel 步数、输入/输出体积、超时）的 `FnRuntime`，支持版本化 `Deploy` 与原子 `Rollback`、冷/热启动计数 |
| 可观测与运维大盘 | `src/ops/dashboard.lin` | 基于 `loom-ui` 渲染的 `/_edge/dashboard`（Lin Cyan 明/暗双主题）与 `prometheus` 标准 `/metrics` |
| HTTP/1.1 并发服务 | `src/server/server.lin` | 基于 `std.net.TcpListener` + `spawn` 的多协程 Keep-Alive `EdgeServer` |
| 独立单二进制 CLI | `cmd/lin-edge/main.lin` | 命令行入口（支持 `--tls-listen`、`--tls-cert`、`--tls-key`、`--tls-client-ca`、`--tls-require-client-cert`） |

## 快速开始

### 1. 编译并运行单二进制 CLI

```bash
# 编译单二进制
lin build cmd/lin-edge --opt speed --strip -o lin-edge

# 启动静态文件 + 反向代理 + 边缘函数 + 运维大盘 + 指标服务（可选 TLS 1.3/mTLS）
./lin-edge \
  --listen 127.0.0.1:8080 \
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

内置路由：
- `GET /static/*` — 静态文件服务（`ETag`/`304`、`Range` `206`/`416`、`gzip`/`br`/`zstd` 压缩协商）
- `GET /api/*` — L7 反向代理（二级 CDN 缓存 + Singleflight 合并 + 熔断保护）
- `GET /fn/hello` — 内置 `lin-fn` 边缘函数示例
- `GET /.well-known/acme-challenge/<token>` — ACME HTTP-01 自动校验响应
- `GET /_edge/dashboard` — `loom-ui` 实时运维大盘
- `GET /metrics` — Prometheus 文本格式指标

### 2. 作为嵌入式库集成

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

## 安全边界与诚实定界

- **零信任默认防线**：
  - HTTP/1.1 解析器严拒歧义帧头（`CL.CL`、`CL.TE`、`TE.CL`、混淆 `Transfer-Encoding`）、obs-fold、NUL/控制字符以及超限头/体（直接返回 `400` / `413`）。
  - 静态路径规范化器拦截原始及双重编码穿越（`..`、`%2e%2e`、`%252e%252e`、`\`、NUL），返回 `403`。
  - SSRF 上游校验默认拒绝回环、RFC1918 私网、链路本地与云元数据（`169.254.169.254`）、非标准十/八/十六进制 IPv4、IPv6 回环/ULA/链路本地与 IPv4 映射 IPv6（本地联调需显式开启 `allowLoopbackUpstreams`）。
  - CLI TLS 选项在凭据不全、无效 PEM 或启用 `requireClientAuth` 缺少 CA 时均 fail-closed，并剥离客户端伪造的 `x-tls-client-cn` 头。
  - `lin-fn` 对每次执行强制实施 fuel、输入/输出体积与超时硬配额。
- **诚实能力定界**：
  - `EdgeTlsServer` 提供原生 RFC 8446 TLS 1.3（含可选 mTLS）终结与零停机热切；`EdgeTlcpServer` 及外部 Nacos/etcd 服务离线时通过单元与适配器测试验证。
  - gRPC 代理当前采用 HTTP/1.1 + 5 字节长度前缀帧 + 分块 trailer（非 HTTP/2 多路复用）。
  - `lin-fn` 当前在进程内按确定性 `WasmSandboxBudget` 配额执行原生 Lin 边缘函数，并预留了对接外部 `wasm32-wasi` 或 `.lbc` 热更新执行器的清晰边界。

## 基准测试与真实外部工具实测

实测环境：`lin 0.22.0-dev` · `aarch64-macos` · `--opt speed`。

### v0.2.0 实测指标与体积

- **单二进制体积**：**`3.8 MiB`**（`4,002,836 B`，`cmd/lin-edge --opt speed --strip`，含 CLI TLS 选项）
- **内存占用**：空载 RSS **`3.98 MiB`** · 压测后 RSS **`18.19 MiB`**
- **测试矩阵**：`13/13` ×4（`none` `3.21s` / `size` `4.49s` / `speed` `6.13s` / `--race` `5.83s`）；本机、`cmd/lin-edge` 与 `x86_64-linux` 均 `0w`
- **HTTP 压测（`ab -n 3000 -c 16 -k`，`0` 错误）**：`/healthz` **`50,283.26 req/s`**（P99 `2 ms`）· `/fn/hello` **`44,924.98 req/s`**（P99 `4 ms`）
- **实时 TLS 1.3 + mTLS / 代理端到端**：证书热切、防伪造 `x-tls-client-cn`、WS/gRPC 5B/流式 2 MiB 代理及 OTel W3C `traceparent` 均已验证

### 微基准测试（`lin bench --samples 5`，v0.1 基线）

| 基准项 | 耗时 / 吞吐 | 单次分配 | 说明 |
| :--- | :---: | :---: | :--- |
| `BenchParseHttp1AntiSmuggling` | `3.4 us/op`（`41.8 MB/s`） | `814 B` / `12 allocs` | 较初版耗时 `-26.3%`、分配 `-53.8%` |
| `BenchRouteMatch` | `58.1 ns/op` | `0 B` / `0 allocs` | 零分配精确/最长前缀匹配 |
| `BenchCdnCacheHit4KB` | `263.3 ns/op`（`14.49 GB/s`） | `0 B` / `0 allocs` | L1 LRU 命中零分配热路径 |
| `BenchCompressZstd4KB` | `36.7 us/op`（`106.3 MB/s`） | — | 纯 Lin `zstd-pure` 压缩 |
| `BenchCompressGzip4KB` | `47.5 us/op`（`82.2 MB/s`） | — | 纯 Lin `gzip` 压缩 |
| `BenchCompressBrotli4KB` | `241.3 us/op`（`16.2 MB/s`） | — | 纯 Lin `brotli` 压缩 |
| `BenchLinFnInvoke` | `1.5 us/op` | `7 allocs` | 带 fuel 计量函数调用 |

### v0.1 明文压测基线（`ab -n 5000 -c 32 -k`，`2.3 MiB` stripped）

| 压测接口（`ab -n 5000 -c 32 -k`） | 吞吐（QPS） | 平均延迟 | P50 / P99 | 失败数 |
| :--- | :---: | :---: | :---: | :---: |
| CDN 缓存命中（`/static/sample.txt`，3.3 KB） | **`95,631.55 req/s`** | `0.335 ms` | `0 ms` / `1 ms` | `0` |
| 缓存反向代理（`/api/items`） | **`158,699.93 req/s`** | `0.202 ms` | `0 ms` / `0 ms` | `0` |
| 边缘函数（`/fn/hello`） | **`162,027.29 req/s`** | `0.197 ms` | `0 ms` / `0 ms` | `0` |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
