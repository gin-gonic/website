---
title: "使用 QUERY 方法"
sidebar:
  order: 11
---

`QUERY` 是 [RFC 10008](https://www.rfc-editor.org/info/rfc10008/) 定義的安全且冪等的 HTTP 方法。與 `GET` 不同，它把查詢內容放在請求主體中。Gin 以 `router.QUERY` 支援此方法（v1.13+）。

當查詢內容太長或結構太複雜，不適合放進 URL，但請求只讀取資料、使用 `POST` 會造成誤解時，就適合使用它。`ShouldBind` 會依 `Content-Type` 標頭選擇綁定方式，因此同一個處理器可以接受 JSON 與 URL 編碼的主體。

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

## 測試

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

## `gin.MethodQuery` 常數

標準函式庫目前還沒有定義此方法的常數，因此 Gin 提供 `gin.MethodQuery`。任何需要方法名稱的地方都可以使用它，例如在測試中建立請求：

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` 包含 QUERY

`router.Any` 除了標準 HTTP 方法外，也會註冊 `QUERY`。由於 `QUERY` 是安全且冪等的方法，以 `Any` 註冊的處理器在處理 `QUERY` 請求時不應變更任何狀態。

:::caution
在同一路徑上同時註冊 `router.Any` 和 `router.QUERY`，會因為 `QUERY` 路由已存在而在啟動時 panic。如果要在使用 `Any` 的路徑上另外加入 `QUERY`，請改為逐一註冊需要的方法。
:::

## 透過介面使用 QUERY

`*gin.Engine` 和 `*gin.RouterGroup` 都有 `QUERY` 方法，但 `gin.IRoutes` 介面不包含它。如果你只有 `gin.IRoutes` 值，請先將它斷言為 `gin.IQueryRoutes`：

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## 另請參閱

- [使用 HTTP 方法](/zh-tw/docs/routing/http-method/)
- [綁定查詢字串或 POST 資料](/zh-tw/docs/binding/bind-query-or-post/)
- [安全最佳實務](/zh-tw/docs/middleware/security-guide/)
