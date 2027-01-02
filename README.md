# router

English | [简体中文](README.zh-CN.md)

Lightweight, zero-dependency HTTP router and middleware chain for `std.http` in the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Priority Route Matching**: Deterministic segment precedence (`static` > `:param` > `*wildcard`) independent of route registration order, `@NoGC` ASCII helpers, method fast path, automatic path normalization (`CleanPath`), and single-pass `?query` splitting (`SplitPathAndQuery`).
- **Rich Request `Context`**: Convenient `Param` / `ParamOr`, decoded `QueryParam` / `QueryParamOr` / `QueryAll`, and ASCII case-insensitive `Header` / `HeaderOr` lookups over `http.Request`.
- **Full HTTP Method Support**: `Get`, `Post`, `Put`, `Delete`, `Patch`, `Head`, `Options`, `Any`, and `Handle`, with automatic `HEAD` fallback to matching `GET` routes, RFC-compliant `405 Method Not Allowed` responses with sorted `Allow` headers, and customizable `SetNotFound`.
- **Composable Middlewares & Route Grouping**: Global `Use`, scoped `WithPrefix` and `WithMiddleware` views, standalone sub-router `Mount`, and built-in `CorsMiddleware`, `ApplyCorsHeaders`, `CorsResponse`, `StaticHeaders`, and `RecoverMiddleware`.
- **In-Memory & Network Dispatch**: Zero-socket `Dispatch(req)` for fast unit testing alongside `Bind(addr, opts)` / `Serve(host, port)` / `ServeOne(addr, opts)` wrappers around the `std.http` `Server` API (`http.ServerConfig`).

## Installation

```toml
[dependencies]
"lin-community/router" = "0.2.2"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch
```

## Benchmarks

Measured with Lin `0.22.0` (`lin bench --opt speed --time 100ms --samples 3`, `aarch64-macos`):

| Benchmark | Median | B/op | allocs/op |
|---|---:|---:|---:|
| `BenchRouterDispatchStaticRoute` | `479.0 ns` | `112 B` | `1` |
| `BenchRouterDispatchLowercaseHeaders` | `470.1 ns` | `112 B` | `1` |
| `BenchRouterDispatchParamRoute` | `931.1 ns` | `642 B` | `4` |
| `BenchRouterDispatchMiddlewareChain` | `1.1 us` | `641 B` | `4` |
| `BenchRouterDispatchStaticIndexed` | `1.5 us` | `1.2 KB` | `8` |
| `BenchRouterDispatchNamedParam` | `1.7 us` | `1.3 KB` | `9` |
| `BenchRouterDispatchLargeTable300UniquePaths` | `215.0 us` | `110.7 KB` | `754` |

### Stress & Fault-Injection Verification (`0.2.2`)

Verified with a standalone `62.02 s` concurrent stress & fault-injection run (`lin 0.22.0 --opt speed`, `aarch64-macos`, `6` concurrent worker coroutines sharing one `Router` across static, parameterized, wildcard, 3-param, 49-segment deep, and panic-recovery routes):

- **Throughput**: `3,609,311` requests (`58,195 ops/s`, `1.44 MiB/s` path bytes matched)
- **Latency (`1/16` sampled, `223,616` samples)**: `p50 5.01 us`, `p95 30.10 us`, `p99 770.00 us`
- **Memory**: `28.86 MiB` peak RSS (`27.48 MiB` peak footprint)
- **Fault Injection**: `3,495` waves / `31,455` probes (`%2e%2e` traversal, `..%2f`, raw NUL, backslash, malformed `%ZZ`, 49-segment overflow, invalid verb `405`, 4 KiB param fuzz, panic recovery `500`) — `0` unexpected errors or panics (note: 24h `x86_64-linux` soak was not run on macOS)

## Usage

```lin
import router
import std.http
import std.net

pub fun Main() -> I64 {
	var r = router.Router.New()

	// Global middlewares
	r.Use(router.RecoverMiddleware())
	r.Use(router.CorsMiddleware("*"))
	r.Use(router.StaticHeaders(["X-Powered-By": "Lin"]))

	// Static, named :param, and catch-all *wildcard routes
	r.Get("/health", (_ctx: router.Context) => http.Response.Ok("ok"))
	r.Get("/files/*filepath", (ctx: router.Context) => {
		http.Response.Ok("file=" + ctx.Param("filepath"))
	})

	// Scoped route group with group-specific middleware
	var api = r.WithPrefix("/api/v1")
	api.Use((ctx: router.Context, next: router.Handler) => {
		if ctx.Header("X-Api-Key") == "" {
			return http.Response.New(401, "Unauthorized", "{\"error\":\"missing api key\"}")
		}
		next(ctx)
	})
	api.Get("/users/:id", (ctx: router.Context) => {
		let id = ctx.Param("id")
		let page = ctx.QueryParamOr("page", "1")
		http.Response.Json("{\"id\":\"" + id + "\",\"page\":\"" + page + "\"}")
	})

	// Bind a std.http server on 127.0.0.1:8080 (or test in-memory via r.Dispatch(req))
	let addr = net.SocketAddr.New(net.IpAddr.LocalhostV4(), 8080u16)
	var srv = match r.Bind(addr, http.ServerConfig{}) {
		.Ok(s) => s
		.Err(err) => {
			Println("bind error: " + err.ToString())
			return 1
		}
	}
	defer { srv.Close() }
	match srv.Serve() {
		.Ok(_) => 0
		.Err(err) => {
			Println("server error: " + err.ToString())
			1
		}
	}
}
```

## License

Apache-2.0
