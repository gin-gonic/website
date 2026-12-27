---
title: "ساخت بدون قانون validateFn"
sidebar:
  order: 3
---

Gin درخواست‌ها را با [validator](https://github.com/go-playground/validator) اعتبارسنجی می‌کند. قانون `validateFn` متدی را با نامی فراخوانی می‌کند که فقط در زمان اجرا مشخص می‌شود، بنابراین لینکر Go باید همه متدهای export شده را در فایل باینری نگه دارد، حتی آن‌هایی که هیچ‌جا استفاده نمی‌شوند.

اگر از این قانون استفاده نمی‌کنید، می‌توانید با تگ ساخت `validator_novalidatefn` (v1.13+) آن را کنار بگذارید و باینری کوچک‌تری داشته باشید.

## نحوه ساخت بدون validateFn

تگ `validator_novalidatefn` را به `go build` بدهید:

```sh
go build -tags=validator_novalidatefn .
```

برای کاهش بیشتر حجم می‌توانید آن را با `nomsgpack` ترکیب کنید:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

طبق مستندات Gin، دستور اول حجم یک برنامه کوچک را که `ShouldBindJSON` را فراخوانی می‌کند بیش از یک‌چهارم کاهش می‌دهد و ترکیب هر دو تگ آن را به کمتر از نصف حجم اولیه می‌رساند. میزان صرفه‌جویی در برنامه شما به سایر وابستگی‌های آن بستگی دارد.

## چه چیزی تغییر می‌کند

همه قوانین اعتبارسنجی دیگر مانند قبل کار می‌کنند. فقط قانون `validateFn` تحت تأثیر قرار می‌گیرد. کد زیر در ساخت استاندارد کار می‌کند، اما اگر با `validator_novalidatefn` ساخته شود، هنگام اعتبارسنجی panic می‌کند:

```go
package main

import (
  "errors"
  "net/http"

  "github.com/gin-gonic/gin"
)

type Status string

func (s Status) Validate() error {
  if s != "open" && s != "closed" {
    return errors.New("unknown status")
  }
  return nil
}

type Ticket struct {
  // Calls Status.Validate
  Status Status `json:"status" binding:"validateFn"`
}

func main() {
  router := gin.Default()

  router.POST("/tickets", func(c *gin.Context) {
    var ticket Ticket
    if err := c.ShouldBindJSON(&ticket); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"status": ticket.Status})
  })

  router.Run(":8080")
}
```

:::caution
حتی اگر کد شما از `validateFn` استفاده کند، ساخت موفق می‌شود. panic فقط هنگام اجرای قانون رخ می‌دهد و میان‌افزار Recovery در Gin آن را به پاسخ `500` تبدیل می‌کند. پیش از استفاده از این تگ، `validateFn` را در کد و وابستگی‌های خود جستجو کنید.
:::

## بررسی نتیجه

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

برای اطلاعات بیشتر، [pull request مربوط به validator](https://github.com/go-playground/validator/pull/1542) را ببینید.

## همچنین ببینید

- [ساخت بدون MsgPack](/fa/docs/build-tags/nomsgpack/)
- [اتصال و اعتبارسنجی مدل](/fa/docs/binding/binding-and-validation/)
