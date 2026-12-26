---
title: "Using the QUERY method"
sidebar:
  order: 11
---

`QUERY` is the safe and idempotent HTTP method defined by [RFC 10008](https://www.rfc-editor.org/info/rfc10008/). Unlike `GET`, it carries its query in the request body. Gin supports it with `router.QUERY` (v1.13+).

Use it when a query is too large or too structured for a URL, but the request only reads data and `POST` would be misleading. `ShouldBind` picks the binding from the `Content-Type` header, so the same handler accepts JSON and URL-encoded bodies.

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

## Test it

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

## The `gin.MethodQuery` constant

The standard library does not define a constant for this method yet, so Gin provides `gin.MethodQuery`. Use it wherever a method name is expected, for example when you build a request in a test:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` includes QUERY

`router.Any` also registers `QUERY`, along with the standard HTTP methods. Because `QUERY` is safe and idempotent, a handler registered with `Any` should not change any state when it processes a `QUERY` request.

:::caution
Registering both `router.Any` and `router.QUERY` on the same path panics at startup, because the `QUERY` route already exists. If you add `QUERY` to a path that uses `Any`, register the methods you need one by one instead.
:::

## Using QUERY through an interface

`*gin.Engine` and `*gin.RouterGroup` have the `QUERY` method, but the `gin.IRoutes` interface does not include it. If you only hold a `gin.IRoutes` value, assert it to `gin.IQueryRoutes` first:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## See also

- [Using HTTP method](/en/docs/routing/http-method/)
- [Bind query string or post data](/en/docs/binding/bind-query-or-post/)
- [Security best practices](/en/docs/middleware/security-guide/)
