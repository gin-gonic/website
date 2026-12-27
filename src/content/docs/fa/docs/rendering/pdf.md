---
title: "رندر PDF"
sidebar:
  order: 12
---

`c.PDF()` (v1.13+) داده PDF را در پاسخ می‌نویسد و `Content-Type` را روی `application/pdf` تنظیم می‌کند. این متد کل سند را به صورت `[]byte` دریافت می‌کند، مثلاً از یک کتابخانه PDF یا یک فایل. Gin خودش PDF تولید نمی‌کند.

```go
package main

import (
  "net/http"
  "os"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // Display the PDF in the browser
  router.GET("/report", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.PDF(http.StatusOK, data)
  })

  // Download the PDF as a file
  router.GET("/report/download", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.Header("Content-Disposition", `attachment; filename="report.pdf"`)
    c.PDF(http.StatusOK, data)
  })

  router.Run(":8080")
}
```

مرورگرها معمولاً پاسخ PDF را مستقیماً نمایش می‌دهند. برای اینکه آن را دانلود کنند، پیش از فراخوانی `c.PDF()` هدر `Content-Disposition` را روی `attachment` تنظیم کنید.

## تست

یک فایل PDF با نام `report.pdf` در پوشه‌ای که برنامه را از آن اجرا می‌کنید قرار دهید، سپس هدرهای پاسخ را بررسی کنید:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()` نیاز دارد که کل سند در حافظه باشد. برای فایل‌های بزرگ به جای آن از `c.File()`، `c.FileAttachment()` یا `c.DataFromReader()` استفاده کنید.
:::

## همچنین ببینید

- [ارائه داده از فایل](/fa/docs/rendering/serving-data-from-file/)
- [ارائه داده از reader](/fa/docs/rendering/serving-data-from-reader/)
