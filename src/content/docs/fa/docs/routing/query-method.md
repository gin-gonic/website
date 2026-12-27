---
title: "استفاده از متد QUERY"
sidebar:
  order: 11
---

`QUERY` متد HTTP امن و خودتوان (idempotent) است که در [RFC 10008](https://www.rfc-editor.org/info/rfc10008/) تعریف شده است. برخلاف `GET`، پرس‌وجو را در بدنه درخواست حمل می‌کند. Gin با `router.QUERY` از آن پشتیبانی می‌کند (v1.13+).

زمانی از آن استفاده کنید که پرس‌وجو برای URL بیش از حد طولانی یا پیچیده باشد، اما درخواست فقط داده می‌خواند و `POST` گمراه‌کننده است. `ShouldBind` نوع اتصال را بر اساس هدر `Content-Type` انتخاب می‌کند، بنابراین یک handler می‌تواند هم بدنه JSON و هم بدنه URL-encoded را بپذیرد.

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

## تست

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

## ثابت `gin.MethodQuery`

کتابخانه استاندارد هنوز ثابتی برای این متد تعریف نکرده است، بنابراین Gin ثابت `gin.MethodQuery` را ارائه می‌دهد. هر جا که نام متد لازم است از آن استفاده کنید، مثلاً هنگام ساخت درخواست در تست:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` شامل QUERY است

`router.Any` علاوه بر متدهای استاندارد HTTP، متد `QUERY` را نیز ثبت می‌کند. از آنجا که `QUERY` امن و خودتوان است، handler ثبت‌شده با `Any` نباید هنگام پردازش درخواست `QUERY` هیچ وضعیتی را تغییر دهد.

:::caution
ثبت هم‌زمان `router.Any` و `router.QUERY` روی یک مسیر هنگام راه‌اندازی باعث panic می‌شود، زیرا مسیر `QUERY` از قبل وجود دارد. اگر می‌خواهید `QUERY` را به مسیری که از `Any` استفاده می‌کند اضافه کنید، متدهای مورد نیاز را یکی‌یکی ثبت کنید.
:::

## استفاده از QUERY از طریق اینترفیس

`*gin.Engine` و `*gin.RouterGroup` متد `QUERY` را دارند، اما اینترفیس `gin.IRoutes` شامل آن نیست. اگر فقط یک مقدار `gin.IRoutes` در اختیار دارید، ابتدا آن را به `gin.IQueryRoutes` تبدیل (type assertion) کنید:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## همچنین ببینید

- [استفاده از متد HTTP](/fa/docs/routing/http-method/)
- [اتصال رشته پرس‌وجو یا داده ارسالی](/fa/docs/binding/bind-query-or-post/)
- [بهترین روش‌های امنیتی](/fa/docs/middleware/security-guide/)
