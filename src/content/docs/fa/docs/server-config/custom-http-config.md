---
title: "پیکربندی HTTP سفارشی"
sidebar:
  order: 1
---

به‌طور پیش‌فرض، `router.Run()` یک سرور HTTP ساده راه‌اندازی می‌کند. برای استفاده در محیط production، ممکن است نیاز به سفارشی‌سازی timeout‌ها، محدودیت‌های هدر، یا تنظیمات TLS داشته باشید. می‌توانید این کار را با ایجاد `http.Server` خودتان و ارسال روتر Gin به‌عنوان `Handler` انجام دهید.

## استفاده پایه

روتر Gin را مستقیماً به `http.ListenAndServe` ارسال کنید:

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

## با تنظیمات سفارشی سرور

یک struct `http.Server` ایجاد کنید تا timeout‌های خواندن/نوشتن و گزینه‌های دیگر را پیکربندی کنید:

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

## مهلت خواندن هدرها (v1.13+)

اگر فقط می‌خواهید مدت انتظار سرور برای هدرهای درخواست را محدود کنید، به `http.Server` اختصاصی نیازی ندارید. `Engine.ReadHeaderTimeout` را تنظیم کنید که برای سرورهای راه‌اندازی‌شده با `Run`، `RunTLS`، `RunUnix`، `RunFd` و `RunListener` اعمال می‌شود:

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

مقدار پیش‌فرض 10 ثانیه است که در برابر حملات Slowloris محافظت می‌کند. صفر یا مقدار منفی نیز از پیش‌فرض استفاده می‌کند، بنابراین نمی‌توانید مهلت را به این روش غیرفعال کنید. Gin این تنظیم را روی `http.Server` که خودتان می‌سازید اعمال نمی‌کند: مانند مثال بالا، فیلد `ReadHeaderTimeout` آن را تنظیم کنید.

## تست

```sh
curl http://localhost:8080/ping
# Output: pong
```

## همچنین ببینید

- [راه‌اندازی مجدد یا توقف مهربانانه](/fa/docs/server-config/graceful-restart-or-stop/)
- [اجرای سرویس‌های متعدد](/fa/docs/server-config/run-multiple-service/)
