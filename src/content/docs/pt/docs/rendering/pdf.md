---
title: "Renderização de PDF"
sidebar:
  order: 12
---

`c.PDF()` (v1.13+) escreve dados PDF na resposta e define o `Content-Type` como `application/pdf`. Ele recebe o documento completo como `[]byte`, por exemplo, de uma biblioteca de PDF ou de um arquivo. O Gin não gera o PDF por conta própria.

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

Os navegadores geralmente exibem uma resposta PDF diretamente. Para que façam o download, defina o cabeçalho `Content-Disposition` como `attachment` antes de chamar `c.PDF()`.

## Teste

Coloque um arquivo PDF chamado `report.pdf` no diretório em que você executa o programa e verifique os cabeçalhos da resposta:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()` precisa do documento inteiro em memória. Para arquivos grandes, use `c.File()`, `c.FileAttachment()` ou `c.DataFromReader()`.
:::

## Veja também

- [Servindo dados de arquivo](/pt/docs/rendering/serving-data-from-file/)
- [Servindo dados de reader](/pt/docs/rendering/serving-data-from-reader/)
