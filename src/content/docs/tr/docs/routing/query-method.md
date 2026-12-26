---
title: "QUERY metodu kullanımı"
sidebar:
  order: 11
---

`QUERY`, [RFC 10008](https://www.rfc-editor.org/info/rfc10008/) tarafından tanımlanan güvenli ve idempotent HTTP metodudur. `GET`'ten farklı olarak sorguyu istek gövdesinde taşır. Gin bunu `router.QUERY` ile destekler (v1.13+).

Sorgu bir URL için çok uzun veya çok yapılandırılmış olduğunda, ancak istek yalnızca veri okuduğu için `POST` yanıltıcı olacaksa bunu kullanın. `ShouldBind`, bağlamayı `Content-Type` başlığına göre seçer; böylece aynı handler hem JSON hem de URL kodlu gövdeleri kabul eder.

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

## Test et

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

## `gin.MethodQuery` sabiti

Standart kütüphane bu metot için henüz bir sabit tanımlamadığından Gin `gin.MethodQuery` sabitini sağlar. Metot adı beklenen her yerde, örneğin bir testte istek oluştururken kullanın:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any`, QUERY'yi de içerir

`router.Any`, standart HTTP metotlarıyla birlikte `QUERY`'yi de kaydeder. `QUERY` güvenli ve idempotent olduğundan, `Any` ile kaydedilen bir handler `QUERY` isteğini işlerken hiçbir durumu değiştirmemelidir.

:::caution
Aynı yola hem `router.Any` hem de `router.QUERY` kaydetmek, `QUERY` rotası zaten var olduğu için başlangıçta panic oluşturur. `Any` kullanan bir yola `QUERY` ekliyorsanız, ihtiyacınız olan metotları tek tek kaydedin.
:::

## QUERY'yi bir arayüz üzerinden kullanma

`*gin.Engine` ve `*gin.RouterGroup` türlerinde `QUERY` metodu vardır, ancak `gin.IRoutes` arayüzü bunu içermez. Elinizde yalnızca bir `gin.IRoutes` değeri varsa, önce `gin.IQueryRoutes` için tür doğrulaması yapın:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## Ayrıca bakınız

- [HTTP metodu kullanımı](/tr/docs/routing/http-method/)
- [Sorgu dizesi veya post verisi bağlama](/tr/docs/binding/bind-query-or-post/)
- [Güvenlik En İyi Uygulamaları](/tr/docs/middleware/security-guide/)
