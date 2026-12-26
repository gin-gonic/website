---
title: "Рендеринг PDF"
sidebar:
  order: 12
---

`c.PDF()` (v1.13+) записывает данные PDF в ответ и устанавливает `Content-Type` в `application/pdf`. Метод принимает документ целиком в виде `[]byte`, например из библиотеки для работы с PDF или из файла. Сам Gin не создаёт PDF.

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

Браузеры обычно сразу отображают ответ в формате PDF. Чтобы они скачивали файл, установите заголовок `Content-Disposition` в `attachment` перед вызовом `c.PDF()`.

## Тестирование

Поместите PDF-файл с именем `report.pdf` в каталог, из которого запускаете программу, и проверьте заголовки ответа:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
Для `c.PDF()` весь документ должен находиться в памяти. Для больших файлов используйте `c.File()`, `c.FileAttachment()` или `c.DataFromReader()`.
:::

## Смотрите также

- [Раздача данных из файла](/ru/docs/rendering/serving-data-from-file/)
- [Раздача данных из reader](/ru/docs/rendering/serving-data-from-reader/)
