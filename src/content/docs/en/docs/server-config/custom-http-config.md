---
title: "Custom HTTP configuration"
sidebar:
  order: 1
---

By default, `router.Run()` starts a basic HTTP server. For production use, you may need to customize timeouts, header limits, or TLS settings. You can do this by creating your own `http.Server` and passing the Gin router as the `Handler`.

## Basic usage

Pass the Gin router directly to `http.ListenAndServe`:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  http.ListenAndServe(":8080", router)
}
```

## With custom server settings

Create an `http.Server` struct to configure read/write timeouts and other options:

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  s := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      10 * time.Second,
    MaxHeaderBytes:    1 << 20,
  }
  s.ListenAndServe()
}
```

## Header read timeout (v1.13+)

If you only need to limit how long the server waits for request headers, you do not need your own `http.Server`. Set `Engine.ReadHeaderTimeout`, which applies to servers started with `Run`, `RunTLS`, `RunUnix`, `RunFd`, and `RunListener`:

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

The default is 10 seconds, which protects against Slowloris attacks. Zero or a negative value also uses the default, so you cannot disable the timeout this way. Gin does not apply this setting to an `http.Server` you create yourself: set its `ReadHeaderTimeout` field, as in the example above.

## Test it

```sh
curl http://localhost:8080/ping
# Output: pong
```

## See also

- [Graceful restart or stop](/en/docs/server-config/graceful-restart-or-stop/)
- [Run multiple services](/en/docs/server-config/run-multiple-service/)
