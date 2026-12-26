---
title: "Menggunakan metode QUERY"
sidebar:
  order: 11
---

`QUERY` adalah metode HTTP yang aman dan idempoten yang didefinisikan oleh [RFC 10008](https://www.rfc-editor.org/info/rfc10008/). Berbeda dengan `GET`, metode ini membawa query di dalam body permintaan. Gin mendukungnya dengan `router.QUERY` (v1.13+).

Gunakan metode ini ketika query terlalu panjang atau terlalu terstruktur untuk URL, tetapi permintaan hanya membaca data sehingga `POST` akan menyesatkan. `ShouldBind` memilih binding berdasarkan header `Content-Type`, sehingga handler yang sama dapat menerima body JSON dan URL-encoded.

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

## Uji coba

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

## Konstanta `gin.MethodQuery`

Pustaka standar belum mendefinisikan konstanta untuk metode ini, sehingga Gin menyediakan `gin.MethodQuery`. Gunakan di mana pun nama metode dibutuhkan, misalnya saat membuat permintaan dalam pengujian:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` mencakup QUERY

`router.Any` juga mendaftarkan `QUERY`, bersama metode HTTP standar. Karena `QUERY` aman dan idempoten, handler yang didaftarkan dengan `Any` tidak boleh mengubah state apa pun saat memproses permintaan `QUERY`.

:::caution
Mendaftarkan `router.Any` dan `router.QUERY` pada path yang sama menyebabkan panic saat startup, karena rute `QUERY` sudah ada. Jika Anda menambahkan `QUERY` ke path yang menggunakan `Any`, daftarkan metode yang Anda butuhkan satu per satu.
:::

## Menggunakan QUERY melalui interface

`*gin.Engine` dan `*gin.RouterGroup` memiliki metode `QUERY`, tetapi interface `gin.IRoutes` tidak menyertakannya. Jika Anda hanya memiliki nilai `gin.IRoutes`, lakukan type assertion ke `gin.IQueryRoutes` terlebih dahulu:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## Lihat juga

- [Menggunakan metode HTTP](/id/docs/routing/http-method/)
- [Bind query string atau post data](/id/docs/binding/bind-query-or-post/)
- [Praktik Terbaik Keamanan](/id/docs/middleware/security-guide/)
