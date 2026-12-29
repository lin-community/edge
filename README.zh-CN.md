[English](README.md) | 简体中文

# lin-edge

**纯 Lin 一体化边缘代理（`v0.3.0`），深度集成 `smart-http` 高性能 L7 接入与压缩基数树路由核心、`quic` HTTP/3 与 `Alt-Svc`、原生 TLS 1.3（含双向 mTLS）与已实测验证的国密 GM/T 0024 SM2 双证书 TLCP 1.1、WebSocket/gRPC/流式反向代理、Nacos / etcd 动态上游发现、OpenTelemetry W3C 链路追踪、二级 CDN 与并发 Singleflight、`gzip` / `brotli` / `zstd` 内容协商、`lin-fn` 边缘函数、零 CDN `svg` / `icons` / `chart` / `loom-ui` 运维大盘与 Prometheus 指标。**

- **100% 纯 Lin**：零 `unsafe`、零 FFI（`std.ffi` / `@Extern` / `@Link`）、零 JVM / Node / CGO 运行时依赖。
- **可内嵌库 + 独立单二进制**：既可嵌入 `EdgeEngine` / `SmartEdgeServer` / `EdgeH3Server` / `EdgeTlsServer` / `EdgeTlcpServer` / `EdgeServer`，也可直接编译为独立单二进制 CLI（集成完整 `smart-http` + `quic` + `tlcp` + `svg`/`icons`/`chart` 栈 `--strip` 后 `6.1 MiB`）。

## 安装

要求 **Lin `>=0.22.0`**。

```toml
[dependencies]
lin_edge = { pkg = "lin-community/lin-edge", version = "0.3.0" }
```

## 架构与分层目录结构（`src/` 无环 DAG）

```text
lin-edge/
├── cmd/lin-edge/main.lin        # 独立 CLI（默认 smart-http 引擎，支持 TLS 1.3/mTLS 与 H3/Alt-Svc）
└── src/
    ├── lin_edge.lin             # 根门面（目标无关核心 API）
    ├── lin_edge_net.lin         # 网络门面（HAS_NET && HAS_THREADS）
    ├── core/                    # config.lin, security.lin, types.lin
    ├── cache/                   # cdn_cache.lin, compress.lin
    ├── tls/                     # acme_tls.lin, tls_listener.lin, h3_listener.lin
    ├── proxy/                   # grpc_proxy.lin, stream_proxy.lin, ws_proxy.lin
    ├── routing/                 # discovery.lin, lin_fn.lin, router.lin, upstream.lin
    ├── ops/                     # dashboard.lin, tracing.lin
    └── server/                  # server.lin, smart_ingress.lin
```

| 模块 | 文件 | 核心能力 |
| :--- | :--- | :--- |
| `smart-http` L7 接入与路由核心 | `src/server/smart_ingress.lin` | `SmartEdgeServer`（`Bind` / `BindTls` / `BindTlcp` / `BindStreaming` / `BindWithUpgradedProtocol`）与 `SmartEdgeHandler`（实现 `smart_http.HttpHandler` + `RadixRouter`）：RFC 9112 防走私守卫、`maxKeepAliveRequests = 0` 无限长连接、零泄漏 `RequestCtxPool` 显式敏感字节清零、O(chunk) 有界流式体、`SwitchableProtocol` 粘包零丢帧协议热升级与 `Session.Hijack()` 上游 WebSocket 隧道 |
| `quic` HTTP/3 与 `Alt-Svc` | `src/tls/h3_listener.lin` | 纯 Sans-IO RFC 9114 `H3RequestToEdgeRequest` / `EdgeResponseToH3Response`（剥离禁止的 hop-by-hop 头、小写 QPACK 头名）、RFC 7838 `BuildAltSvcHeader`（`Alt-Svc: h3=":443"; ma=86400`）以及基于 `quic.H3Server` 的实机 UDP `H3Listener` / `EdgeH3Server`（含 OTel `"h3"` 链路追踪） |
| 零信任 HTTP/1.1 与安全防线 | `src/core/security.lin` | 防走私 HTTP/1.1 解析器（`CL.CL` / `CL.TE` / `TE.CL` / 混淆 TE / obs-fold / CTL 与 NUL）、路径穿越规范化拦截（`..` / `%2e%2e` / `%252e%252e` / `\` / NUL）、SSRF 上游主机校验（RFC1918、回环、`169.254.169.254`、十/八/十六进制 IPv4、`::1`、`::ffff:127.0.0.1`、`fc00::/7`、`fe80::/10`） |
| 动态 TOML 配置 | `src/core/config.lin` | 基于 `lin-community/toml` 的 `ParseEdgeConfigToml`（支持 `server.max_keepalive_requests`、`http3.listen`、`http3.alt_svc`）与线程安全原子热重载 `ConfigStore.ReloadToml` |
| L7 路由表 | `src/routing/router.lin` | 零分配精确 / 最长前缀 / 通配符 `*` 路由分发至静态目录、上游集群或 `lin-fn` 函数 |
| 二级 CDN 与 Singleflight | `src/cache/cdn_cache.lin` | 有界 L1 LRU（`ETag`/`304`、`Range` `206`/`416`、`Cache-Control`）、基于 `storage-kit` 4KB `PageCache` 与 CRC32C 篡改检测的 L2 缓存、并发 `SingleflightGroup` 回源合并 |
| 内容压缩协商 | `src/cache/compress.lin` | 遵循 `Accept-Encoding` q 权重的 `zstd`（`zstd-pure`）/ `br`（`brotli`）/ `gzip` 编解码与 `Vary: Accept-Encoding` |
| ACME 与 TLS 1.3 / 国密 TLCP | `src/tls/acme_tls.lin`, `src/tls/tls_listener.lin` | HTTP-01 挑战存储 + 原生 TLS 1.3（含可选 mTLS）与已实测验证的国密 GM/T 0024-2014 SM2 双证书 TLCP 1.1（`ECC_SM4_GCM_SM3` / `ECC_SM4_CBC_SM3` + 双证书 KeyUsage 隔离校验 + 双向 mTLS CN 透传）及零停机原子热切 |
| WebSocket / gRPC / 流式代理 | `src/proxy/*.lin` | RFC 6455 WebSocket 反向代理、`application/grpc` 5 字节帧与分块 trailer 透传、16 KiB 恒定内存流式转发 |
| 动态上游服务发现 | `src/routing/upstream.lin`, `src/routing/discovery.lin` | `UpstreamWatcher` DIP 契约、原生 `NacosUpstreamWatcher`（`nacos`）与 `EtcdUpstreamWatcher`（`etcd`）、原子快照热替换与优雅摘流 |
| OpenTelemetry 链路追踪 | `src/ops/tracing.lin` | 基于 `otel` 的 W3C `traceparent`/`tracestate` 透传、低基数 Span 属性（`http/1.1`、`https`、`tlcp`、`h3`、`grpc`、`websocket`）、有界内存留存、零敏感头泄露 |
| 边缘函数 (`lin-fn`) | `src/routing/lin_fn.lin` | 带 `WasmSandboxBudget` 硬配额（fuel、输入/输出体积、超时）的 `FnRuntime`，支持版本化 `Deploy` 与原子 `Rollback` |
| 零 CDN 运维大盘与指标 | `src/ops/dashboard.lin` | 基于 `loom-ui` + 内联 `chart` 矢量 SVG 图表 + 经 `svg.SanitizeSvg` 净化的 `icons` 几何图标渲染 `/_edge/dashboard`，配备每次请求 CSPRNG 随机 CSP Nonce（`default-src 'none'; style-src 'nonce-...'`）、零外部 CDN，及 `prometheus` 标准 `/metrics` |
| 独立单二进制 CLI | `cmd/lin-edge/main.lin` | 命令行入口（支持 `--engine smart-http\|legacy`、`--h3-listen`、`--h3-alt-svc`、`--tls-listen`、`--tls-cert`、`--tls-key`、`--tls-client-ca`、`--tls-require-client-cert`） |

## 快速开始

### 1. 编译并运行单二进制 CLI

```bash
# 编译单二进制
lin build cmd/lin-edge --opt speed --strip -o lin-edge

# 启动 smart-http L7 接入 + HTTP/3 监听 + Alt-Svc + TLS 1.3/mTLS + 零 CDN 大盘 + 指标服务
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

内置路由：
- `GET /static/*` — 静态文件服务（`ETag`/`304`、`Range` `206`/`416`、`gzip`/`br`/`zstd` 压缩协商）
- `GET /api/*` — L7 反向代理（二级 CDN 缓存 + Singleflight 合并 + 熔断保护）
- `GET /fn/hello` — 内置 `lin-fn` 边缘函数示例
- `GET /.well-known/acme-challenge/<token>` — ACME HTTP-01 自动校验响应
- `GET /_edge/dashboard` — 零 CDN `loom-ui` + `svg`/`icons`/`chart` 实时运维大盘（严格 CSP Nonce）
- `GET /metrics` — Prometheus 文本格式指标

### 2. 作为嵌入式库集成（`SmartEdgeServer` + `EdgeH3Server`）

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

## 安全边界与诚实定界

- **零信任默认防线**：
  - `smart-http` 与 `lin-edge` 严拒歧义 HTTP/1.1 帧头（`CL.CL`、`CL.TE`、`TE.CL`、混淆 `Transfer-Encoding`）、obs-fold、NUL/控制字符以及超限头/体（`400` / `413` / `431`），并在 `RequestCtxPool` 复用间隙显式清零 `Authorization`、`Cookie` 与请求/响应体缓冲。
  - 静态路径规范化器拦截原始及双重编码穿越（`..`、`%2e%2e`、`%252e%252e`、`\`、NUL），返回 `403`。
  - SSRF 上游校验默认拒绝回环、RFC1918 私网、链路本地与云元数据（`169.254.169.254`）、非标准十/八/十六进制 IPv4、IPv6 回环/ULA/链路本地与 IPv4 映射 IPv6（本地联调需显式开启 `allowLoopbackUpstreams`）。
  - TLS 1.3 与国密 SM2 双证书 TLCP 监听器在无效/互换用途证书（严格执行 `digitalSignature` 与 `keyEncipherment` 分离）或启用 `requireClientAuth` 缺少 CA 时均 fail-closed，并剥离客户端伪造的 `x-tls-client-cn` 头。
  - `/_edge/dashboard` 零外部 CDN、全量 HTML/SVG XSS 转义、经 `svg.SanitizeSvg` 净化所有内联几何图标，并下发每次请求 CSPRNG 随机 `Content-Security-Policy` Nonce（`default-src 'none'; style-src 'nonce-...'`）。
- **诚实能力定界**：
  - `EdgeH3Server` / `H3Listener` 已使用纯 Lin `quic.H3Server` + `quic.H3Client` 完成离线回环 UDP 端到端验证（含防放大 Retry、CDN 缓存 MISS/HIT 与 OTel `"h3"` 追踪）；外部 `curl --http3-only` 线格式互通明确归属 Gate 7。
  - `SmartEdgeServer.BindTlcp` 与 `EdgeTlcpServer` 已使用真实 SM2 双证书 PKI 完成回环实测（覆盖 `ECC_SM4_GCM_SM3`、`ECC_SM4_CBC_SM3` 与双向 mTLS）；外部 Nacos/etcd 服务离线时通过单元与适配器测试验证。
  - gRPC 代理当前采用 HTTP/1.1 + 5 字节长度前缀帧 + 分块 trailer（非 HTTP/2 多路复用）。
  - `lin-fn` 当前在进程内按确定性 `WasmSandboxBudget` 配额执行原生 Lin 边缘函数，并预留了对接外部 `wasm32-wasi` 或 `.lbc` 热更新执行器的清晰边界。

## 基准测试与验证结果

实测环境：`lin 0.22.0-dev` · `aarch64-macos`。

### v0.3.0 验证矩阵与体积

- **测试矩阵**：**`18/18` 全绿 ×4**（`--opt none` `4.14s` / `--opt size` `6.48s` / `--opt speed` `8.57s` / `--race` `9.47s`）
- **静态检查**：`lin fmt --check .` 全绿；`lin check --deny-warnings` 在本机（含测试）、`x86_64-linux` 与 `cmd/lin-edge` 均为 `0w`
- **单二进制体积**：**`6.1 MiB`**（`cmd/lin-edge --opt speed --strip`，集成完整 `smart-http` + `quic` + `tlcp` + `svg`/`icons`/`chart` 栈）
- **实机回环端到端验证**：`smart-http` L7 接入（`maxKeepAliveRequests = 0`、RFC 9112 防走私、`RequestCtxPool` 显式清零、256 KiB 流式有界与 413 拒止、`SwitchableProtocol` 粘包热升级、`Hijack` WS 代理）、UDP `quic` HTTP/3 + `Alt-Svc`、国密 SM2 `tlcp` 双证书 GCM/CBC + mTLS 与零 CDN CSP Nonce 运维大盘

### 微基准测试（`lin bench --samples 3 --time 150ms`，v0.3.0）

| 基准项 | 中位数 | 均值 | 吞吐 | 单次分配 |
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

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
