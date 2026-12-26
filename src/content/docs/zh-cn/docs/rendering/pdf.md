---
title: "PDF 渲染"
sidebar:
  order: 12
---

`c.PDF()`（v1.13+）会将 PDF 数据写入响应，并将 `Content-Type` 设为 `application/pdf`。它接收以 `[]byte` 表示的完整文档，例如来自 PDF 库或文件的内容。Gin 本身不会生成 PDF。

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

浏览器通常会直接显示 PDF 响应。若要让浏览器下载文件，请在调用 `c.PDF()` 之前，将 `Content-Disposition` 响应头设为 `attachment`。

## 测试

在运行程序的目录中放一个名为 `report.pdf` 的 PDF 文件，然后检查响应头：

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()` 需要将整个文档加载到内存。对于大文件，请改用 `c.File()`、`c.FileAttachment()` 或 `c.DataFromReader()`。
:::

## 另请参阅

- [从文件提供数据](/zh-cn/docs/rendering/serving-data-from-file/)
- [从 Reader 提供数据](/zh-cn/docs/rendering/serving-data-from-reader/)
