---
title: "Announcing Gin 1.13.0: HTTP QUERY Support, Safer Defaults, Bug Fixes & More"
linkTitle: "Gin 1.13.0 Release Announcement"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 Has Arrived

We're happy to announce the release of Gin v1.13.0. This release adds support for the new HTTP `QUERY` method, applies a safer server timeout by default, and fixes a long list of bugs, including several panics in routing and binding.

### ⚠️ Before You Upgrade

Most applications can upgrade without code changes, but please check these four points first:

- **Go 1.26 Minimum:** Gin now requires Go **1.26** or above.
- **Default Read Header Timeout:** Servers started with `Run`, `RunTLS`, `RunUnix`, `RunFd`, or `RunListener` now allow 10 seconds to read request headers. Set `Engine.ReadHeaderTimeout` to change the limit. Setting it to zero keeps the default, so use your own `http.Server` if you need to disable it.
- **`Any` Includes `QUERY`:** `RouterGroup.Any` now also registers the `QUERY` method. If you already register `QUERY` separately on the same path, Gin panics at startup because of the duplicate route.
- **Recovered Panics in `c.Errors`:** The default recovery handler now adds the recovered panic to `c.Errors`. Middleware that logs or reports `c.Errors` will start to see these entries.

### 🌟 Key Features

- **HTTP QUERY Method:** Gin now supports the `QUERY` method defined in RFC 10008, which lets clients send query parameters in the request body ([#4806](https://github.com/gin-gonic/gin/pull/4806), [#4830](https://github.com/gin-gonic/gin/pull/4830), [#4878](https://github.com/gin-gonic/gin/pull/4878)). Form binding and `PostForm` read urlencoded `QUERY` bodies just as they do for `POST` ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

  ```go
  router.QUERY("/search", func(c *gin.Context) {
    var filter struct {
      Term string `form:"term" binding:"required"`
    }
    if err := c.ShouldBind(&filter); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"term": filter.Term})
  })
  ```

- **Request Scheme Helper:** `c.Scheme()` returns `http` or `https`, including when Gin runs behind a reverse proxy ([#4655](https://github.com/gin-gonic/gin/pull/4655)). Forwarded headers are used only when the request comes from a trusted proxy or a Unix socket ([#5024](https://github.com/gin-gonic/gin/pull/5024)). Gin trusts all proxies by default, so configure `SetTrustedProxies` before relying on the result.

- **PDF Rendering:** `c.PDF()` writes PDF data with the correct content type ([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### 🚀 Performance & Enhancements

- **Lighter Logger:** The default logger builds each line without `fmt.Sprintf` ([#4925](https://github.com/gin-gonic/gin/pull/4925)) and writes it with `io.WriteString` ([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **Modern Go Idioms:** The codebase now uses Go 1.26 language and library features ([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### 🐛 Bug Fixes

**Server and routing**

- **Slow Header Protection:** The default `ReadHeaderTimeout` helps protect against Slowloris-style attacks ([#4800](https://github.com/gin-gonic/gin/pull/4800), [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **Router Panics:** Fixed panics caused by an overflow of the router's skipped-nodes stack ([#4819](https://github.com/gin-gonic/gin/pull/4819), [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **Trusted Proxies:** An IPv4-mapped address such as `::ffff:192.0.2.1` now trusts only that host ([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**Binding**

- **Self-Referencing Structs:** Binding a struct that refers to itself no longer overflows the stack ([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **Collection Defaults:** Semicolon-separated default values now work on pointers to slices and arrays ([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **BSON Validation:** BSON binding now runs struct tag validation ([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **Missing Values and Bodies:** Fixed problems with empty value slices in map binding ([#4984](https://github.com/gin-gonic/gin/pull/4984)) and nil request bodies in `ShouldBindBodyWith` ([#4841](https://github.com/gin-gonic/gin/pull/4841)).

**Context and rendering**

- **More Complete Context Copies:** `Copy()` now includes `Errors`, `Accepted`, and the SameSite mode ([#4695](https://github.com/gin-gonic/gin/pull/4695), [#4961](https://github.com/gin-gonic/gin/pull/4961)), and reads `Keys` under the lock ([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **File Uploads:** `SaveUploadedFile` no longer changes the permissions of existing directories ([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **File Downloads:** Spaces in non-ASCII `FileAttachment` names are now encoded as `%20` ([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **Emoji in AsciiJSON:** `AsciiJSON` now escapes emoji and other characters above U+FFFF correctly ([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **Unsupported Response Writers:** `Hijack` and `CloseNotify` no longer panic when the underlying writer does not support them ([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### 🔧 Build, Dependency & CI Updates

- **Security Updates:** Updated `golang.org/x/crypto` to patch known vulnerabilities ([#4832](https://github.com/gin-gonic/gin/pull/4832)) and `golang.org/x/net` to v0.64.0 ([#4980](https://github.com/gin-gonic/gin/pull/4980)).
- **Other Dependencies:** Updated `quic-go` to v0.60.0 ([#4713](https://github.com/gin-gonic/gin/pull/4713)) and `validator` to v10.30.3 ([#4707](https://github.com/gin-gonic/gin/pull/4707)).

For every notable change, see the [changelog](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md).

---

Thank you to everyone who reported issues, reviewed changes, and contributed code to this release.

Ready to try Gin 1.13.0? Run `go get github.com/gin-gonic/gin@v1.13.0`, or see the [release on GitHub](https://github.com/gin-gonic/gin/releases/tag/v1.13.0), and let us know what you think!
