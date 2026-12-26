---
title: "使用 QUERY 方法"
sidebar:
  order: 11
---

`QUERY` 是 [RFC 10008](https://www.rfc-editor.org/info/rfc10008/) 定义的安全且幂等的 HTTP 方法。与 `GET` 不同，它把查询内容放在请求体中。Gin 通过 `router.QUERY` 支持此方法（v1.13+）。

当查询内容太长或结构太复杂，不适合放进 URL，但请求只读取数据、使用 `POST` 会造成误解时，就适合使用它。`ShouldBind` 会根据 `Content-Type` 请求头选择绑定方式，因此同一个处理函数可以接受 JSON 和 URL 编码的请求体。

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type SearchQuery struct {
  Term  string `json:"term" form:"term" binding:"required"`
  Limit int    `json:"limit" form:"limit"`
}

func main() {
  router := gin.Default()

  router.QUERY("/search", func(c *gin.Context) {
    var query SearchQuery
    // Uses the json or form tags, depending on Content-Type
    if err := c.ShouldBind(&query); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }

    c.JSON(http.StatusOK, gin.H{"term": query.Term, "limit": query.Limit})
  })

  router.Run(":8080")
}
```

## 测试

```sh
# JSON body
curl -X QUERY http://localhost:8080/search \
  -H "Content-Type: application/json" \
  -d '{"term":"gin","limit":10}'
# Output: {"limit":10,"term":"gin"}

# URL-encoded body
curl -X QUERY http://localhost:8080/search \
  -d "term=gin&limit=10"
# Output: {"limit":10,"term":"gin"}
```

## `gin.MethodQuery` 常量

标准库目前还没有定义此方法的常量，因此 Gin 提供了 `gin.MethodQuery`。任何需要方法名的地方都可以使用它，例如在测试中构建请求：

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` 包含 QUERY

`router.Any` 除了标准 HTTP 方法外，也会注册 `QUERY`。由于 `QUERY` 是安全且幂等的方法，用 `Any` 注册的处理函数在处理 `QUERY` 请求时不应更改任何状态。

:::caution
在同一路径上同时注册 `router.Any` 和 `router.QUERY`，会因为 `QUERY` 路由已存在而在启动时 panic。如果要在使用 `Any` 的路径上另外添加 `QUERY`，请改为逐一注册所需的方法。
:::

## 通过接口使用 QUERY

`*gin.Engine` 和 `*gin.RouterGroup` 都有 `QUERY` 方法，但 `gin.IRoutes` 接口不包含它。如果你只有 `gin.IRoutes` 值，请先将其断言为 `gin.IQueryRoutes`：

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## 另请参阅

- [使用 HTTP 方法](/zh-cn/docs/routing/http-method/)
- [绑定查询字符串或 POST 数据](/zh-cn/docs/binding/bind-query-or-post/)
- [安全最佳实践](/zh-cn/docs/middleware/security-guide/)
