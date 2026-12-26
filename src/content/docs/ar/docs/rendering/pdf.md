---
title: "عرض PDF"
sidebar:
  order: 12
---

تكتب `c.PDF()` (v1.13+) بيانات PDF في الاستجابة وتضبط `Content-Type` على `application/pdf`. تستقبل المستند كاملاً كـ `[]byte`، مثلاً من مكتبة PDF أو من ملف. لا ينشئ Gin ملف PDF بنفسه.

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

تعرض المتصفحات عادةً استجابة PDF مباشرة. لجعلها تنزّل الملف، اضبط ترويسة `Content-Disposition` على `attachment` قبل استدعاء `c.PDF()`.

## اختبره

ضع ملف PDF باسم `report.pdf` في المجلد الذي تشغّل منه البرنامج، ثم افحص ترويسات الاستجابة:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
تحتاج `c.PDF()` إلى وجود المستند كاملاً في الذاكرة. للملفات الكبيرة، استخدم `c.File()` أو `c.FileAttachment()` أو `c.DataFromReader()` بدلاً منها.
:::

## انظر أيضاً

- [تقديم البيانات من ملف](/ar/docs/rendering/serving-data-from-file/)
- [تقديم البيانات من قارئ](/ar/docs/rendering/serving-data-from-reader/)
