---
title: "Renderizado de PDF"
sidebar:
  order: 12
---

`c.PDF()` (v1.13+) escribe datos PDF en la respuesta y establece el `Content-Type` en `application/pdf`. Recibe el documento completo como `[]byte`, por ejemplo, desde una biblioteca de PDF o un archivo. Gin no genera el PDF por sí mismo.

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

Los navegadores suelen mostrar directamente una respuesta PDF. Para que la descarguen, establece la cabecera `Content-Disposition` en `attachment` antes de llamar a `c.PDF()`.

## Pruébalo

Coloca un archivo PDF llamado `report.pdf` en el directorio donde ejecutas el programa y revisa las cabeceras de respuesta:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()` necesita todo el documento en memoria. Para archivos grandes, usa `c.File()`, `c.FileAttachment()` o `c.DataFromReader()`.
:::

## Ver también

- [Servir datos desde archivo](/es/docs/rendering/serving-data-from-file/)
- [Servir datos desde reader](/es/docs/rendering/serving-data-from-reader/)
