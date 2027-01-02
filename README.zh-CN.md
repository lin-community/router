# router

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言 `std.http` 的轻量级、零依赖 HTTP 路由器与中间件链。

## 功能特性

- **优先级路由匹配**：与注册顺序无关的确定性路径段优先级（`static` > `:param` > `*wildcard`），内置 `@NoGC` ASCII 辅助函数、HTTP 方法快路径、自动路径规范化（`CleanPath`）与单遍 `?query` 拆分（`SplitPathAndQuery`）。
- **丰富的请求 `Context`**：在 `http.Request` 之上提供便捷的 `Param` / `ParamOr`、已解码的 `QueryParam` / `QueryParamOr` / `QueryAll` 以及 ASCII 大小写不敏感的 `Header` / `HeaderOr` 查找。
- **完整的 HTTP 方法支持**：支持 `Get`、`Post`、`Put`、`Delete`、`Patch`、`Head`、`Options`、`Any` 与 `Handle`，支持 `HEAD` 自动回退至匹配的 `GET` 路由、符合 RFC 规范的 `405 Method Not Allowed` 响应（含排序后的 `Allow` 请求头）以及可自定义的 `SetNotFound`。
- **可组合中间件与路由分组**：全局 `Use`、带作用域的 `WithPrefix` 与 `WithMiddleware` 视图、独立子路由 `Mount`，以及内置的 `CorsMiddleware`、`ApplyCorsHeaders`、`CorsResponse`、`StaticHeaders` 与 `RecoverMiddleware`。
- **内存与网络分发**：零套接字 `Dispatch(req)` 用于快速单元测试，同时提供封装 `std.http` `Server` API（`http.ServerConfig`）的 `Bind(addr, opts)` / `Serve(host, port)` / `ServeOne(addr, opts)`。

## 安装

请通过 `lin add lin-community/router` 添加至 `lin.toml`：

```toml
[dependencies]
"lin-community/router" = "0.2.2"
```

要求 Lin `>=0.22.0`。

```bash
lin fetch
```

## 性能基准

使用 Lin `0.22.0`（`lin bench --opt speed --time 100ms --samples 3`，`aarch64-macos`）实测：

| 基准项 | 中位数 | B/op | allocs/op |
|---|---:|---:|---:|
| `BenchRouterDispatchStaticRoute` | `479.0 ns` | `112 B` | `1` |
| `BenchRouterDispatchLowercaseHeaders` | `470.1 ns` | `112 B` | `1` |
| `BenchRouterDispatchParamRoute` | `931.1 ns` | `642 B` | `4` |
| `BenchRouterDispatchMiddlewareChain` | `1.1 us` | `641 B` | `4` |
| `BenchRouterDispatchStaticIndexed` | `1.5 us` | `1.2 KB` | `8` |
| `BenchRouterDispatchNamedParam` | `1.7 us` | `1.3 KB` | `9` |
| `BenchRouterDispatchLargeTable300UniquePaths` | `215.0 us` | `110.7 KB` | `754` |

### 并发压力与故障注入验证（`0.2.2`）

通过独立 `62.02 s` 并发压测与故障注入工具实测（`lin 0.22.0 --opt speed`，`aarch64-macos`，`6` 协程共享单个 `Router`，覆盖静态、参数、通配、3 参数、49 段深层路径与 panic 恢复路由）：

- **吞吐量**：`3,609,311` 次分发（`58,195 ops/s`，路径字节吞吐 `1.44 MiB/s`）
- **延迟（`1/16` 采样，共 `223,616` 样本）**：`p50 5.01 us`，`p95 30.10 us`，`p99 770.00 us`
- **内存峰值**：`28.86 MiB` 峰值 RSS（`27.48 MiB` peak memory footprint）
- **故障注入**：`3,495` 轮 / `31,455` 次注入（`%2e%2e` 穿越、`..%2f`、原始 NUL、反斜杠、非法 `%ZZ`、49 段超深路径、非法方法 `405`、4 KiB 超长参数、handler panic 恢复 `500`）——`0` 次未预期错误或崩溃（注：未在 macOS 宿主机运行 24 小时 `x86_64-linux` 浸泡测试）

## 使用示例

```lin
import router
import std.http
import std.net

pub fun Main() -> I64 {
	var r = router.Router.New()

	// 全局中间件
	r.Use(router.RecoverMiddleware())
	r.Use(router.CorsMiddleware("*"))
	r.Use(router.StaticHeaders(["X-Powered-By": "Lin"]))

	// 静态、命名 :param 与通配 *wildcard 路由
	r.Get("/health", (_ctx: router.Context) => http.Response.Ok("ok"))
	r.Get("/files/*filepath", (ctx: router.Context) => {
		http.Response.Ok("file=" + ctx.Param("filepath"))
	})

	// 带组级中间件的作用域路由组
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

	// 在 127.0.0.1:8080 绑定 std.http 服务器（或通过 r.Dispatch(req) 进行内存测试）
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

## 许可证

Apache-2.0
