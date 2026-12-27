---
title: "自定义 HTTP 配置"
sidebar:
  order: 1
---

默认情况下，`router.Run()` 启动一个基本的 HTTP 服务器。在生产环境中，你可能需要自定义超时、请求头限制或 TLS 设置。你可以通过创建自己的 `http.Server` 并将 Gin 路由器作为 `Handler` 传入来实现。

## 基本用法

将 Gin 路由器直接传递给 `http.ListenAndServe`：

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

## 使用自定义服务器设置

创建 `http.Server` 结构体来配置读写超时和其他选项：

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

## 请求头读取超时（v1.13+）

如果只需要限制服务器等待请求头的时间，不必自行创建 `http.Server`。设置 `Engine.ReadHeaderTimeout` 即可，它适用于通过 `Run`、`RunTLS`、`RunUnix`、`RunFd` 和 `RunListener` 启动的服务器：

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

默认值为 10 秒，可防范 Slowloris 攻击。零或负值也会使用默认值，因此无法用这种方式禁用超时。Gin 不会将此设置应用到你自行创建的 `http.Server`：请像上面的示例那样设置它的 `ReadHeaderTimeout` 字段。

## 测试

```sh
curl http://localhost:8080/ping
# Output: pong
```

## 另请参阅

- [优雅重启或停止](/zh-cn/docs/server-config/graceful-restart-or-stop/)
- [运行多个服务](/zh-cn/docs/server-config/run-multiple-service/)
