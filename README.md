# router

English | [简体中文](README.zh-CN.md)

Lightweight, zero-dependency HTTP router and middleware chain for `std.http` in the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Priority Route Matching**: Deterministic segment precedence (`static` > `:param` > `*wildcard`) independent of route registration order, `@NoGC` ASCII helpers, method fast path, automatic path normalization (`CleanPath`), and single-pass `?query` splitting (`SplitPathAndQuery`).
- **Rich Request `Context`**: Convenient `Param` / `ParamOr`, decoded `QueryParam` / `QueryParamOr` / `QueryAll`, and ASCII case-insensitive `Header` / `HeaderOr` lookups over `http.Request`.
- **Full HTTP Method Support**: `Get`, `Post`, `Put`, `Delete`, `Patch`, `Head`, `Options`, `Any`, and `Handle`, with automatic `HEAD` fallback to matching `GET` routes, RFC-compliant `405 Method Not Allowed` responses with sorted `Allow` headers, and customizable `SetNotFound`.
- **Composable Middlewares & Route Grouping**: Global `Use`, scoped `WithPrefix` and `WithMiddleware` views, standalone sub-router `Mount`, and built-in `CorsMiddleware`, `ApplyCorsHeaders`, `CorsResponse`, `StaticHeaders`, and `RecoverMiddleware`.
- **In-Memory & Network Dispatch**: Zero-socket `Dispatch(req)` for fast unit testing alongside `Bind(addr, opts)` / `Serve(host, port)` / `ServeOne(addr, opts)` wrappers around the `std.http` `Server` API (`http.ServerConfig`), plus an opt-in `SmartHttpRouterAdapter` (`smart-http ^0.1.0`) bridging `Router` onto `smart_http.HttpHandler` / `SmartHttpServer` (`maxKeepAliveRequests = 0`, RFC 9112 smuggling defense, zero-leak `RequestCtxPool`).

## Installation

```toml
[dependencies]
"lin-community/router" = "0.1.11"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch
```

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

	// Or opt in to the smart-http ^0.1.0 server adapter (unlimited keep-alive, RFC 9112 guards, pooled RequestCtx zeroization):
	// var smartSrv = r.SmartHttpAdapter().ListenAndStart("127.0.0.1", 8080u16)
	// defer { smartSrv.Shutdown() }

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
