---
title: "PDF işleme"
sidebar:
  order: 12
---

`c.PDF()` (v1.13+), PDF verisini yanıta yazar ve `Content-Type` değerini `application/pdf` olarak ayarlar. Belgenin tamamını `[]byte` olarak alır; örneğin bir PDF kütüphanesinden veya dosyadan. Gin, PDF'yi kendisi oluşturmaz.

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

Tarayıcılar genellikle PDF yanıtını doğrudan görüntüler. İndirmelerini sağlamak için `c.PDF()` çağrısından önce `Content-Disposition` başlığını `attachment` olarak ayarlayın.

## Test et

Programı çalıştırdığınız dizine `report.pdf` adlı bir PDF dosyası koyun, ardından yanıt başlıklarını kontrol edin:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()`, belgenin tamamının bellekte olmasını gerektirir. Büyük dosyalar için bunun yerine `c.File()`, `c.FileAttachment()` veya `c.DataFromReader()` kullanın.
:::

## Ayrıca bakınız

- [Dosyadan veri sunma](/tr/docs/rendering/serving-data-from-file/)
- [Reader'dan veri sunma](/tr/docs/rendering/serving-data-from-reader/)
